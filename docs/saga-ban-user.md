# Saga: ban af en bruger midt i en samtale (Bizcord)

> **Status:** Dokumentet er scenariet og analysen fra Task 01, hvor ban var designet som **choreography**. I Task 02 blev forløbet bygget om til en **orchestrated saga med Rebus**, og det er den, koden bruger nu. Trin, events og fejlhåndtering nedenfor er opdateret til den nuværende kode, hvor de beskriver implementeringen. Se [saga-task02.md](saga-task02.md) for design, kørsel, testresultater og begrænsninger.

Task 01: Saga Workflow Scenarios. Valgt scenarie: **"A user gets banned mid-conversation"**.

## 1. Afgrænsning

Bizcord er en Discord-lignende platform. Vores bounded context er **Profiles**. Scenariet går på tværs af contexts i [analysis-and-design.md](analysis-and-design.md). Opgaveteksten nævner tre ansvarsområder:

| Ansvar i scenariet | Context | Ejer | I dette repo |
|---|---|---|---|
| User Management: markér som bannet og ugyldiggør sessions | Profiles | Vores team | `apps/Profile-Microservice` (rigtig) og `SessionsBanHandler` (stub) |
| Channel: fjern fra kanaler og skriv systembesked | Servers (memberships), Messaging | Andre teams | `SuspendMembershipHandler`, `PostSystemMessageHandler` (stubs) |
| Streaming/VOIP: afslut kald | Voice (del af Servers) | Andet team | `TerminateCallHandler` (stub) |

Alle stubs ligger i `apps/Servers-Stub`. Handlers i `Handlers/` tager ban-forløbet (Rebus), og fire background workers tager unban-forløbet (EasyNetQ). Deres tilstand ligger i hukommelsen.

**Forenklinger (se afsnit 9):** den rigtige Auth-Service modtager ingen ban-events, så tilbagekaldelse af sessions simuleres kun med en loglinje. Membership og voice-adgang simuleres også: der er ingen rigtige kanaler eller kald.

## 2. Sagaen

```mermaid
flowchart LR
    API["POST /api/profiles/id/ban"] --> S1["Trin 1 Profile<br/>IsBanned = true"]
    S1 -->|UserBannedEvent| SAGA["BanSaga"]
    S1 -->|UserBannedEvent| SE["Sessions<br/>tilbagekald sessions"]
    SAGA -->|SuspendMembership| S2["Trin 2 Servers<br/>suspendér membership"]
    S2 -->|MembershipSuspendedEvent| PV{{"Pivot"}}
    S2 -->|MembershipSuspendedEvent| MSG["Messaging<br/>systembesked"]
    PV -->|TerminateCall| S3["Trin 3 Voice<br/>afslut kald med retry"]
    S3 -->|CallTerminatedEvent| DONE["Completed"]
    S2 -.->|MembershipSuspensionFailedEvent| C1["Compensation<br/>BanSaga kalder Unban"]
    S2 -.->|MembershipSuspensionFailedEvent| C2["Sessions<br/>tillad login igen"]
    S3 -.->|CallTerminationFailedEvent| AL["NeedsIntervention<br/>banen bliver stående"]
```

| Trin | Service | Handling | Compensation | Kan det fortrydes? | Type |
|---|---|---|---|---|---|
| 1 | Profile | Markér profilen som bannet (`IsBanned`, `BannedAt`) | `Unban` | Ja | Compensable |
| 1b | Sessions (stub) | Tilbagekald sessions og afvis nye logins | Tillad login igen. Gamle sessions forbliver tilbagekaldt. | Næsten: gamle sessions kan ikke genoplives | Compensable |
| 2 | Servers (stub) | Suspendér membership (i designet bevares rækkerne) | Genaktivér membership | Ja, fordi ingen data slettes | Compensable (sidste før pivot) |
| 2b | Messaging (stub) | Systembesked "user was removed" | Slet beskeden. Nogle deltagere kan have set den. | Delvist | Compensable |
| 3 | Voice (stub) | Afslut det aktive kald (retry). Blokering af voice-adgang er en del af designet, men stubben har intet trin for det. | Giv adgang igen og informér deltagerne | **Nej**: kaldet er væk | Retryable |

## 3. Events

Alle events ligger i `Shared/Bizcord.Shared/Events`. Navnene står i datid, fordi et event er noget, der er sket. Hvert event har et correlation id (`BanId` eller `UnbanId`), så et forløb kan følges på tværs af services. De to commands, `SuspendMembership` og `TerminateCall`, er beskrevet i [saga-task02.md](saga-task02.md#2-beskeder).

| Event | Publiceres af | Modtages af | Betydning | Transport |
|---|---|---|---|---|
| `UserBannedEvent` | Profile (ban-endpoint) | `BanSaga`, Sessions | Trin 1 lykkedes | Rebus |
| `MembershipSuspendedEvent` | Servers | `BanSaga`, Messaging | Trin 2 lykkedes | Rebus |
| `MembershipSuspensionFailedEvent` | Servers | `BanSaga`, Sessions | Trin 2 fejlede på en forretningsregel, kompensér trin 1 | Rebus |
| `CallTerminatedEvent` | Voice | `BanSaga` | Trin 3 lykkedes, sagaen er færdig | Rebus |
| `CallTerminationFailedEvent` | Voice | `BanSaga` | Trin 3 gav op efter alle forsøg, et menneske skal kigge på det | Rebus |
| `UserUnbannedEvent` | Profile (unban-endpoint) | Servers, Sessions | En moderator har ophævet banen | EasyNetQ |
| `MembershipReactivatedEvent` | Servers | Voice, Messaging | Membership er aktivt igen | EasyNetQ |

Når trin 2 fejler, kalder `BanSaga` selv `Unban` og publicerer **ikke** `UserUnbannedEvent`. Servers har aldrig suspenderet noget, så der er intet at genaktivere. Sessions reagerer selv på `MembershipSuspensionFailedEvent`.

## 4. De fire analysespørgsmål

### 4.1 Konsistens og kobling

- Sagaen giver **eventual consistency**, ikke atomicity (Newman s. 183). Hvert trin er en lokal handling i sin egen service.
- Der er **ingen isolation** mellem trinnene. Mens sagaen kører, kan en bruger være bannet i Profile og stadig være medlem i Servers. `IsBanned` i Profile er den autoritative værdi, som de andre følger.
- Services deler kun message-kontrakter i `Shared`. I Task 01 kendte Profile intet til Servers. Med orchestration kender Profile nu de to commands og queue-navnet `servers-stub`.

### 4.2 Orchestration eller choreography?

**Task 01 brugte choreography.** I Task 02 blev samme scenarie bygget som orchestrated saga med Rebus. Analysen her handler om choreography-versionen og er bevaret som begrundelse for sammenligningen.

- Newman (s. 195): ejer ét team hele sagaen, fungerer orchestration fint. Med **flere teams** foretrækker han choreography. Her er Profile vores, mens Servers og Messaging tilhører andre teams.
- Services reagerer på events og kender ikke hinanden. Ingen central komponent bliver et single point of failure eller samler domænelogik.
- **Prisen:** processen er implicit i event-flowet. Det blev afhjulpet med correlation id på alle events og en tilstandsvisning i Profile.
- Alternativet var en orchestrator, som samler tilstand og beslutningen om fremad eller tilbage ét sted, mod domain coupling til Servers. Det er det valg, Task 02 traf ([begrundelse](saga-task02.md#4-designvalg)).

### 4.3 Kan det fortrydes?

- Trin 1, 1b og 2: ja (`Unban`, tillad login, genaktivér). Gamle sessions kan ikke genoplives.
- Messaging: systembeskeden kan slettes, men nogle kan have set den.
- Trin 3: **nej**. Et afsluttet kald kan ikke genskabes. Compensation er *semantisk* (Newman s. 187): giv adgang igen og fortæl det til deltagerne (`VoiceWorker` logger `Notify participants` ved genaktivering).
- Konsekvens for rækkefølgen: det irreversible trin ligger **sidst** (Newman s. 188).

### 4.4 Hvordan fejler det?

| Fejl | Type | Håndtering |
|---|---|---|
| Brugeren findes ikke | Forretning | `404`, sagaen starter ikke |
| Brugeren er allerede bannet | Forretning | `409`, sagaen starter ikke |
| Saga-bussen er ikke klar | Teknisk | `503`, profilen ændres ikke |
| Servers vil ikke suspendere | Forretning | `MembershipSuspensionFailedEvent`: sagaen unbanner, Sessions tillader login (**backward recovery**) |
| Voice får timeout | Teknisk | Retry med exponential backoff: 1 s, 2 s, 4 s (**forward recovery**) |
| Alle 4 forsøg fejler | Teknisk | `ALERT` i loggen og `CallTerminationFailedEvent`. Tilstand `NeedsIntervention`. Banen **bliver stående**. |
| RabbitMQ forsvinder ved publish | Teknisk | `ban` svarede 500, og profilen stod som bannet uden saga ([målt](reliability.md#målt-30-11-2026)) |
| Queue `servers-stub` findes ikke | Teknisk | Sagaen kommer ikke videre ([beskrivelse](saga-task02.md#kendte-begrænsninger--ikke-verificeret)) |

En saga håndterer *forretningsfejl*. Tekniske fejl håndteres med timeouts og retries (Newman s. 185).

## 5. Pivot, recovery og saga state

- **Pivot:** når trin 2 er lykkedes. Derefter går sagaen kun fremad.
- **Backward recovery** (compensation): bruges, når trin 2 fejler på en forretningsregel.
- **Forward recovery** (retry): bruges til voice-trinnet. Designet forudsætter, at afslutning af et kald er **idempotent**: det er ikke en fejl at afslutte et kald, der allerede er væk. Stubben har intet rigtigt kald, så egenskaben er ikke efterprøvet.
- **Det svære spørgsmål: er brugeren bannet, hvis ban lykkes, men voice-afslutningen fejler?** Ja. Banen er en moderators beslutning og er allerede gennemført. En teknisk fejl i Voice må ikke ophæve den. Systemet står så som "bannet, membership suspenderet, kaldet er muligvis stadig aktivt". Voice publicerer `CallTerminationFailedEvent`, tilstanden bliver `NeedsIntervention`, og der logges en fejl.
- **Hvad får de andre deltagere at vide?** Når voice-adgangen genoprettes, logger `VoiceWorker`, at det tidligere kald er afsluttet og ikke genoptages.

### 5.1 Visning af saga state

Profile har en tilstand pr. `BanId` (en projection, Newman s. 193-194), som læses med `GET /api/bans/{banId}`. I Task 01 byggede tracking handlers den ud fra events. Nu skriver `BanSaga` den.

| Tilstand | Sættes ved |
|---|---|
| `Started` | `UserBannedEvent` |
| `Suspended` | `MembershipSuspendedEvent` |
| `Completed` | `CallTerminatedEvent` |
| `Compensated` | `MembershipSuspensionFailedEvent` (efter `Unban`) |
| `NeedsIntervention` | `CallTerminationFailedEvent` |

`BanSagaTracker` flytter kun en tilstand fremad (`Started`, `Suspended`, sluttilstand) og overskriver aldrig en sluttilstand. En forsinket besked eller en dublet kan derfor ikke rulle tilstanden tilbage. Tilstanden ligger i hukommelsen.

## 6. Idempotency

Man må regne med, at beskeder kan leveres mere end én gang.

- `ban` på en bannet profil returnerer `AlreadyBanned` (409) og ændrer intet.
- `Unban` kan køre flere gange med samme resultat.
- Stubbens flag for voice-blokering og login-blokering kan sættes flere gange.
- `PostSystemMessageHandler` ignorerer en ny `MembershipSuspendedEvent` for samme bruger.
- `BanSaga` ignorerer en dublet af `MembershipSuspendedEvent`, men har ikke et tilsvarende tjek for `UserBannedEvent` ([detaljer](saga-task02.md#6-idempotency-og-fejl)).

## 7. Testkonfiguration (stub switches)

| Indstilling | Virkning |
|---|---|
| `Stub__FailSuspension=true` | Servers afviser suspendering (simuleret forretningsfejl) |
| `Stub__VoiceFailures=N` | De første N forsøg på at afslutte kaldet kaster en simuleret `TimeoutException` |

## Sådan kører og verificerer du det

Brug trinnene i [saga-task02.md](saga-task02.md#sådan-kører-du-det) og [testing-guide.md, afsnit 5.6](testing-guide.md#56-saga-ban-af-en-bruger-uge-46). De gælder den nuværende Rebus-version. Choreography-versionen kan kun køres fra git-historikken.

## 8. Testresultater fra Task 01 (historiske)

Det var **manuelle end-to-end-kørsler** mod RabbitMQ med `Servers-Stub`, udført på **choreography-versionen**. Resultater for den nuværende kode står i [saga-task02.md](saga-task02.md#testresultater).

| Test | Opsætning | Resultat |
|---|---|---|
| A | Servers lykkes | `isBanned = true`, Servers modtog `UserBannedEvent` |
| B | `FailSuspension=true` | `isBanned = false` efter compensation |
| C1 | Ban to gange | `409 Conflict` |
| C2 | Ban af ukendt id | `404 NotFound` |
| D | `VoiceFailures=2` | Forsøg 1 og 2 fejlede (1 s og 2 s pause), forsøg 3 lykkedes, `isBanned = true` |
| E | `VoiceFailures=4` | `ALERT ... Manual intervention required`, ingen `CallTerminatedEvent`, `isBanned = true` |
| F | Ban og derefter unban | `isBanned = false`. Servers genaktiverede, Voice gav adgang og informerede deltagerne. |
| G | Unban af ukendt id | `404 NotFound` |

## 9. Kendte begrænsninger / ikke verificeret

- **Sessions** simuleres af stubben. Auth-Service modtager ingen ban-events, så udstedte tokens tilbagekaldes ikke. De gælder, til de udløber.
- **Messaging, Servers, Voice og Sessions er stubs** med tilstand i hukommelsen.
- **Profiler og saga state ligger i hukommelsen** (F3 og F9 i [FAILURE-POINTS.md](../apps/Profile-Microservice/FAILURE-POINTS.md)).
- **Ikke atomisk:** ban gemmes, før eventet publiceres. Fejler publish, bliver banen stående uden saga. Det kræver durable storage og outbox (F10).
- Read modellen gemmer én værdi pr. saga uden tidsstempler pr. trin.
- `unban` tjekker ikke, om brugeren var bannet, så et gentaget unban publicerer `UserUnbannedEvent` igen. Stubbens unban-handlers tåler gentagelsen.
- Sidehenvisningerne til Newman er ikke kontrolleret mod bogen i forbindelse med oversættelsen.
- Der er ingen automatiske tests af sagaen.
