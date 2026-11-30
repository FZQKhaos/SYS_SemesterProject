# Task 02: saga med Rebus (ban af en bruger)

Scenarie: **en bruger bliver bannet midt i en samtale** (samme forløb som i Task 01, se [saga-ban-user.md](saga-ban-user.md)). Her er sagaen implementeret med **Rebus** som en **orchestrated saga** i Profile (`apps/Profile-Microservice/src/Sagas/BanSaga.cs`).

**Om opgaveteksten.** Titlen på Task 02 beder om saga-mønstret "using Rebus". Brødteksten beskriver en hjemmelavet message client med `SagaId`, `PurchaseSagaState` og `ISagaStateRepository`. Vi har implementeret Rebus-versionen og oversat opgavens begreber til den (afsnit 3). Den tidligere choreography fra Task 01 findes i git-historikken. Dens tracking handlers ligger stadig i `apps/Profile-Microservice/src/Handlers`, men er **ikke registreret**.

## Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| Saga med Rebus | `Sagas/BanSaga.cs`, `Messaging/RebusServiceCollectionExtensions.cs` |
| Saga state | `Sagas/BanSagaData.cs`, Rebus saga storage (in-memory) |
| Correlation | `BanSaga.CorrelateMessages` på `BanId` |
| Compensation | `BanSaga.Handle(MembershipSuspensionFailedEvent)` kalder `Unban` |
| Fejlhåndtering | Retry i `apps/Servers-Stub/src/Handlers/TerminateCallHandler.cs`, tilstanden `NeedsIntervention` |

## 1. Design

```mermaid
sequenceDiagram
    participant API as Profile API
    participant Saga as BanSaga (Profile)
    participant Servers
    participant Voice
    participant Sessions
    participant Messaging

    API->>API: IsBanned = true (trin 1)
    API-->>Saga: UserBannedEvent (Publish)
    API-->>Sessions: UserBannedEvent (Publish)
    Saga->>Servers: SuspendMembership (Send)
    alt Servers lykkes
        Servers-->>Saga: MembershipSuspendedEvent (Publish)
        Servers-->>Messaging: MembershipSuspendedEvent (Publish)
        Saga->>Voice: TerminateCall (Send)
        alt Voice lykkes (højst 4 forsøg)
            Voice-->>Saga: CallTerminatedEvent
            Note over Saga: Tilstand Completed
        else Voice giver op
            Voice-->>Saga: CallTerminationFailedEvent
            Note over Saga: Tilstand NeedsIntervention, banen bliver stående
        end
    else Servers afviser
        Servers-->>Saga: MembershipSuspensionFailedEvent (Publish)
        Servers-->>Sessions: MembershipSuspensionFailedEvent (Publish)
        Note over Saga: Unban profilen, tilstand Compensated
    end
```

Servers, Voice, Sessions og Messaging er handlers i **samme** stub-proces med **én** queue (`servers-stub`). Sagaen træffer beslutningerne: send næste command, kompensér eller afslut. Deltagerne gør kun deres eget arbejde og melder resultatet.

| Trin | Hvem | Handling | Compensation |
|---|---|---|---|
| 1 | Profile | `IsBanned = true`, publish `UserBannedEvent` (starter sagaen) | `Unban`, udført af sagaen |
| 2 | Servers (stub) | Håndterer `SuspendMembership` | Ikke nødvendig. Fejler trinnet, er intet suspenderet. |
| 3 | Voice (stub) | Håndterer `TerminateCall` med 4 forsøg og backoff 1 s, 2 s, 4 s | Kun semantisk. Et afsluttet kald kan ikke genskabes. Det irreversible trin ligger derfor sidst. |
| side | Sessions (stub) | Logger, at sessions tilbagekaldes ved `UserBannedEvent`, og at login tillades igen ved `MembershipSuspensionFailedEvent` | samme event |
| side | Messaging (stub) | Registrerer en systembesked ved `MembershipSuspendedEvent` | Slettes ved unban (EasyNetQ-forløbet) |

Stubben simulerer arbejdet. Der tilbagekaldes ikke rigtige sessions, og der gemmes intet suspenderet membership.

## 2. Beskeder

Alle ligger i `Shared/Bizcord.Shared`. Hver besked har `BanId` (sagaens id) og `UserId`.

| Besked | Type | Afsendelse | Modtager |
|---|---|---|---|
| `SuspendMembership` | **Command** (`Commands/`) | `Send`, routet til queue `servers-stub` | Servers |
| `TerminateCall` | **Command** (`Commands/`) | `Send`, routet til queue `servers-stub` | Voice |
| `UserBannedEvent` | Event | `Publish` fra ban-endpointet | Saga, Sessions |
| `MembershipSuspendedEvent` | Event | `Publish` | Saga, Messaging |
| `MembershipSuspensionFailedEvent` | Event | `Publish` | Saga, Sessions |
| `CallTerminatedEvent` | Event | `Publish` | Saga |
| `CallTerminationFailedEvent` | Event | `Publish` | Saga |

En **command** fortæller én kendt modtager, hvad den skal gøre (`Send`). Et **event** oplyser et faktum til dem, der er interesserede (`Publish`/`Subscribe`). Orchestration bruger commands. Det er forskellen til choreography-versionen, der kun brugte events.

## 3. Saga state

| Opgaven | Vores løsning |
|---|---|
| `SagaId` | `BanId` (domænets ord for det samme) |
| `PurchaseSagaState` | `BanSagaData` (`Sagas/BanSagaData.cs`): `Id`, `Revision`, `BanId`, `UserId`, `MembershipSuspended`, `CallTerminated`, `IsCompleted`, `IsFailed`, `FailureReason`, `StartedAt`, `CompletedAt` |
| `ISagaStateRepository` | Rebus saga storage. Vi bruger `StoreInMemory()`. |
| "load state, mark step, save" | Rebus gør det omkring hvert `Handle`-kald |

`CorrelateMessages` erklærer `config.Correlate<Msg>(m => m.BanId, d => d.BanId)` for hver besked, så Rebus kan finde den saga, hvis `BanId` matcher. `IAmInitiatedBy<UserBannedEvent>` betyder, at eventet kan oprette en ny saga. `MarkAsComplete()` afslutter sagaen og fjerner dens data.

`GET /api/bans/{banId}` læser `BanSagaTracker`, en lille read model med tilstandene `Started`, `Suspended`, `Completed`, `Compensated` og `NeedsIntervention`. Sagaen skriver til den. Dubletten er bevidst: Rebus' saga data fjernes, når sagaen er færdig, men endpointet skal stadig kunne svare. `BanSagaTracker` flytter kun en tilstand fremad og overskriver aldrig en sluttilstand.

```mermaid
stateDiagram-v2
    [*] --> Started: UserBannedEvent
    Started --> Suspended: MembershipSuspendedEvent
    Started --> Compensated: MembershipSuspensionFailedEvent
    Suspended --> Completed: CallTerminatedEvent
    Suspended --> NeedsIntervention: CallTerminationFailedEvent
    Completed --> [*]
    Compensated --> [*]
    NeedsIntervention --> [*]
```

## 4. Designvalg

### Hvorfor orchestration med Rebus

- **Opgaven beder om Rebus.** En Rebus-saga er naturligt en orchestrator: én klasse med egne data, der modtager beskederne og bestemmer, hvad der sker.
- **Ban har en rækkefølge og beslutninger.** Trin 2 skal lykkes, før trin 3 starter. Fejler trin 2, kompenseres trin 1. Fejler trin 3, bliver banen stående, og der logges en fejl. Det står nu i **én klasse** (`BanSaga`), som kan læses fra top til bund.

### Det, der var sværere med choreography (Task 01)

- Processen var **implicit** i en kæde af events. For at forstå et ban skulle man læse flere handlers i flere services.
- Tilstanden skulle **genopbygges ud fra events** (fire tracking handlers og en compensation handler), og beslutningen om compensation lå i en separat handler.
- Et nyt trin krævede ændringer i event-kæden, og det var ikke tydeligt, hvor processen sluttede.

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| Orchestration | Rækkefølge og beslutninger skal være synlige. | `BanSaga` styrer forløbet. | Choreography (Task 01). | Samlet logik, men Profile kender nu commands og queue-navnet `servers-stub`. |
| Sagaen i Profile | Profile ejer ban og den eneste compensation (`Unban`). | State i `BanSagaData` i Profile. | Egen orchestrator-service. | Servers og Voice holder ingen saga state. Er Profile nede, kommer ingen saga videre. |
| In-memory saga store | Udviklingsmiljø uden database. | `StoreInMemory()`. | Database-baseret saga storage. | Ingen ekstra infrastruktur. Igangværende sagaer går tabt ved genstart (F9). |
| Egen read model | Saga data slettes ved afslutning. | `BanSagaTracker`. | Beholde saga data. | Status kan læses bagefter. Tilstanden findes to steder og kun i hukommelsen. |
| Irreversibelt trin sidst | Et afsluttet kald kan ikke genskabes. | Membership før `TerminateCall`. | Afslutte kaldet først. | Compensation er kun nødvendig før pivot. |
| Retry i handleren | Voice-timeouts er tekniske fejl. | 4 forsøg i `TerminateCallHandler`. | Rebus' egen retry og error queue. | Synlig backoff og et forretningsevent ved opgivelse. Handleren venter i op til 7 s. |

**Blandede stilarter:** ban kører som orchestrated Rebus-saga, mens unban og `MessagePostedEvent` stadig er events over EasyNetQ. Begge bruger samme RabbitMQ.

**Kobling:** [analysis-and-design.md](analysis-and-design.md) har som mål, at Profile kender så lidt som muligt til andre services. Vi accepterer koblingen til to commands og ét queue-navn. Kontrakterne ligger i `Shared`, og queue-navnet står ét sted (`Messaging/RebusServiceCollectionExtensions.cs`).

## 5. Implementering

**Profile** (`apps/Profile-Microservice/src`)

- `Messaging/RebusServiceCollectionExtensions.cs`: `AddRebusSaga` med RabbitMQ transport og input queue `profile-saga`, `TypeBased()` routing af de to commands, `Sagas(s => s.StoreInMemory())` og `Subscribe<T>()` på fem events i `onCreated`.
- Bussen startes **ikke** af Rebus' egen hosted service. Den er fjernet, og `RebusStartupService` starter bussen i baggrunden, når RabbitMQ kan nås ([reliability.md](reliability.md#opstart-uden-rabbitmq)).
- `Sagas/BanSaga.cs` og `Sagas/BanSagaData.cs`.
- `EndPoints/ProfileEndpoints.cs`: `Ban` svarer 503, hvis bussen ikke er klar. Ellers banner den profilen, publicerer `UserBannedEvent` med Rebus' `IBus.Publish` og svarer 202 med `banId`. `Unban` publicerer stadig med EasyNetQ.
- Forbindelsen bruger `RABBITMQ_HOST`, `RABBITMQ_USER` og `RABBITMQ_PASSWORD` (passwordet kommer fra Vault, når Vault er sat op).

**Servers-Stub** (`apps/Servers-Stub/src`), én Rebus-bus på queue `servers-stub`

- `Handlers/SuspendMembershipHandler.cs` og `Handlers/TerminateCallHandler.cs`.
- `Handlers/SessionsBanHandler.cs` og `Handlers/PostSystemMessageHandler.cs` (bruger `SystemMessageStore`, som `MessagingWorker` også bruger).
- De fire workers (`ServersWorker`, `SessionWorker`, `VoiceWorker`, `MessagingWorker`) håndterer kun unban-siden på EasyNetQ.
- Stubben simulerer fire services i én proces. I et rigtigt system ville hver service have sin egen queue.

## 6. Idempotency og fejl

- Sagaen ignorerer en dublet af `MembershipSuspendedEvent` (`Data.MembershipSuspended`). Der findes ikke et tilsvarende tjek for `UserBannedEvent`: leveres det igen, mens sagaen lever, sender koden `SuspendMembership` igen.
- Messaging ignorerer en ny systembesked til samme bruger (`SystemMessageStore.TryAdd`).
- `ban` på en allerede bannet profil giver 409 og starter ingen saga.
- Forretningsfejl (Servers afviser): sagaen kalder `Unban` og slutter (backward recovery).
- Teknisk fejl (Voice-timeout): `TerminateCallHandler` prøver 4 gange med 1 s, 2 s og 4 s pause (forward recovery). Den fanger selv timeouten, så Rebus' retry og error queue bruges ikke i dette scenarie.
- En command til en stoppet stub venter i queue, **hvis queue allerede findes** (test H). Findes den ikke, se begrænsningerne.

## Sådan kører du det

Fra repo-roden. Kun **én** Profile og **én** stub må køre ad gangen, ellers deler de beskederne mellem sig.

```powershell
docker compose stop profilemicroservice
docker compose up rabbitmq -d
```

Vindue 1, stubben. Start den før første `ban`, så queue `servers-stub` findes:

```powershell
dotnet run --project apps/Servers-Stub/src/ServersStub.csproj
```

Vindue 2, Profile. Endpoints, der bruges her, kræver intet token, men servicen kræver JWT-indstillinger for at starte. Nøglen laves tilfældigt til lejligheden:

```powershell
$env:Jwt__SigningKey = [guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N')
$env:Jwt__Issuer = "bizcord-auth"
$env:Jwt__Audience = "internal-api"
dotnet run --project apps/Profile-Microservice/src/src.csproj --launch-profile http
```

Vent på `Rebus saga bus started.`

## Sådan verificerer du det

Vindue 3:

```powershell
$p = Invoke-RestMethod -Method Post -Uri http://localhost:5210/api/profiles -ContentType 'application/json' -Body '{"displayName":"Saga"}'
$ban = Invoke-RestMethod -Method Post -Uri "http://localhost:5210/api/profiles/$($p.id)/ban"
Start-Sleep -Seconds 10
Invoke-RestMethod "http://localhost:5210/api/bans/$($ban.banId)"
Invoke-RestMethod "http://localhost:5210/api/profiles/$($p.id)"
```

Forventet: `state` er `Completed`, og `isBanned` er `True`.

Stubbens fejlscenarier sættes, før stubben startes: `$env:Stub__FailSuspension = "true"` eller `$env:Stub__VoiceFailures = "N"`. Fjern dem før næste test med `Remove-Item Env:Stub__FailSuspension, Env:Stub__VoiceFailures -ErrorAction SilentlyContinue`. Alle scenarier står i [testing-guide.md, afsnit 5.6](testing-guide.md#56-saga-ban-af-en-bruger-uge-46).

### Testresultater

**Manuelle kørsler 30-11-2026** på den nuværende kode, gennem gatewayen i compose uden Vault ([opsætning](README.md#hvordan-der-er-verificeret-30-11-2026)):

| Test | Opsætning | Resultat |
|---|---|---|
| A | Alt lykkes | 202, `Completed`, `isBanned = true` |
| B | `Stub__FailSuspension=true` | `Compensated`, `isBanned = false` |
| C1 | Ban to gange | 409 |
| C2 | Ban af ukendt id | 404 |
| D | `Stub__VoiceFailures=2` | `Completed`. Forsøg 1 og 2 fejlede (1 s og 2 s pause), forsøg 3 lykkedes. |
| E | `Stub__VoiceFailures=4` | `NeedsIntervention`, `isBanned = true`, `ALERT` i stubbens log |
| F | Ban og derefter unban | `isBanned = false`. Stubben loggede genaktivering, login, voice og sletning af systembeskeden. |
| G | Unban af ukendt id | 404. Gentaget unban på samme profil gav 202. |
| H | Stub stoppet ved ban (queue fandtes) | `Started`. Efter start af stubben blev samme ban `Completed`. |
| I | Queue `servers-stub` findes ikke | **Fejler**, se nedenfor. |

**Automatiske tests:** 30-11-2026 bestod 14 af 14 tests i `apps/Profile-Microservice/tests` (`exit 0`). Ingen af dem tester sagaen.

## Kendte begrænsninger / ikke verificeret

- **Queue `servers-stub` skal findes, før der bannes.** Compose starter ikke stubben, så på en ny RabbitMQ findes queue ikke. Målt 30-11-2026:
  - Det første `ban` svarede 202, men `SuspendMembership` fejlede med `Queue 'servers-stub' does not exist`. Efter 5 forsøg flyttede Rebus beskeden til queue `error` (dead letter).
  - De efterfølgende `ban`-kald svarede **500**. Profilerne stod alligevel som `isBanned = true`. Loggen viste `AlreadyClosedException` med samme `NOT_FOUND`-fejl. Mekanismen bag er ikke undersøgt nærmere. Nogle af eventene blev publiceret trods 500, for antallet af beskeder i `error` voksede.
  - Løsningen i praksis er at køre stubben, før der bannes. Vi har ikke testet, om beskeder i `error` kan genafspilles.
- **Saga data ligger i hukommelsen.** Genstart af Profile mister igangværende sagaer og `BanSagaTracker`. Beskeder til en tabt saga er ikke testet.
- **Ingen saga-timeout.** Kommer et svar aldrig, bliver sagaen i `Started`, og ingen får besked.
- **Ingen outbox.** Ban gemmes, før `UserBannedEvent` publiceres (F10). Fejler publish, kan profilen være bannet uden saga ([målt](reliability.md#målt-30-11-2026)).
- **Ikke testet:** besked til en afsluttet saga, dobbeltlevering og Profile nede midt i en saga.
- **Stubs.** Servers, Voice, Sessions og Messaging er stubs. Rigtig tilbagekaldelse af sessions ville kræve, at Auth-Service modtog eventet.
- **Ingen automatiske tests af sagaen.** Resultaterne ovenfor er manuelle kørsler.

## Relaterede filer

- `apps/Profile-Microservice/src/Sagas/`, `Messaging/RebusServiceCollectionExtensions.cs`, `Messaging/RebusStartupService.cs`
- `apps/Profile-Microservice/src/EndPoints/ProfileEndpoints.cs`, `EndPoints/BanSagaEndpoints.cs`, `Services/BanSagaTracker.cs`
- `apps/Servers-Stub/src/`
- `Shared/Bizcord.Shared/Commands/`, `Shared/Bizcord.Shared/Events/`
