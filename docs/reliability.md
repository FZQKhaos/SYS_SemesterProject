# Fejlpunkter og reliability (uge 44)

## 1. Formål og afgrænsning

Dokumentet opsummerer fejlpunkt-analysen for Profile og forklarer de valgte reliability-mønstre, især hvordan servicen starter uden RabbitMQ. Det fulde katalog står i [FAILURE-POINTS.md](../apps/Profile-Microservice/FAILURE-POINTS.md) (engelsk) og kopieres ikke her. Hvor målingerne nedenfor er nyere end kataloget, er det markeret.

## 2. Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| Identificér fejlpunkter | F1-F11 i `apps/Profile-Microservice/FAILURE-POINTS.md`, opsummeret nedenfor. |
| Vælg og implementér reliability-mønstre | Retry med exponential backoff og timeout i `Messaging/MessageHandlerHostedService.cs`, publish-timeout i `Messaging/MessageClient.cs`, baggrundsstart i `Messaging/RebusStartupService.cs`. |
| Graceful degradation | CRUD virker uden RabbitMQ, når servicen starter. `ban` svarer 503, indtil saga-bussen er klar (`EndPoints/ProfileEndpoints.cs`). |
| Simulér og test fejl | `tests/MessageHandlerHostedServiceTests.cs` og de manuelle trin i afsnit 5. |

## 3. Design

### Fejlpunkter

| ID | Fejlpunkt (kort) | Prioritet | Mitigering | Status |
|---|---|---|---|---|
| F1 | RabbitMQ nede eller hængende ved opstart | Critical | Subscription og saga-bus startes i baggrunden med retry og timeout. | Implementeret |
| F2 | Publish venter for længe, og udfaldet er ukendt | High | 5 s publish-timeout, ingen automatisk retry. | Delvist. Outbox og idempotent consumer mangler. |
| F3 | Profiler ligger kun i hukommelsen | Critical | Durable storage. | Ikke implementeret |
| F4 | Redelivery kan give flere `ProfileActivityUpdatedEvent` | High | Inbox/outbox med `MessageId` som nøgle. | Ikke implementeret (kun timestamp er monotont) |
| F5 | `depends_on` garanterer ikke, at RabbitMQ bliver ved med at være oppe | Medium | Retry ved opstart. | Delvist. Genopkobling målt 30-11-2026, se nedenfor. |
| F6 | Fremtidig database kan gøre CRUD langsom | Future | Timeouts og pool, når persistens tilføjes. | Ikke relevant endnu |
| F7 | Vault forseglet eller utilgængelig ved opstart | High | Retry, health check eller auto-unseal. | Ikke implementeret. Kun `restart: on-failure`. |
| F8 | Én gateway uden timeouts og QoS | High | Downstream-timeouts og flere instanser. | Ikke implementeret |
| F9 | Saga-store i hukommelsen og ingen saga-timeout | High | Durable saga storage og timeouts. | Ikke implementeret |
| F10 | `ban` gemmes, før `UserBannedEvent` publiceres (ingen outbox) | High | Durable storage og outbox. | Ikke implementeret. Konsekvensen er målt 30-11-2026. |
| F11 | Delt symmetrisk JWT-nøgle | High | Asymmetrisk signering. | Ikke implementeret |

**Fund, der ikke står i kataloget:** findes køen `servers-stub` ikke, kan sagaen ikke sende `SuspendMembership`, og `ban` kan svare 500, selv om profilen bliver bannet. Se [saga-task02.md](saga-task02.md#kendte-begrænsninger--ikke-verificeret).

### Opstart uden RabbitMQ

Rebus' egen hosted service (registreret af `AddRebus`) opretter bussen, mens værten starter. Er RabbitMQ nede, kaster den, og så starter hele servicen ikke, heller ikke CRUD, som slet ikke bruger brokeren. `AddRebusSaga` (`Messaging/RebusServiceCollectionExtensions.cs`) fjerner derfor præcis de `IHostedService`-registreringer, som `AddRebus` lige har tilføjet, og registrerer i stedet `RebusStartupService`.

`RebusStartupService` er en `BackgroundService`:

1. `Task.Yield()` frigiver opstartstråden.
2. Den prøver et rigtigt AMQP-login med samme connection string som Rebus (`RequestedConnectionTimeout` 5 s).
3. Fejler login, logger den og venter med exponential backoff: 250 ms, derefter fordobling op til højst 10 s.
4. Lykkes login, henter den `IBus`, som opretter bussen, og kalder `RebusReadiness.MarkReady()`.

`RebusReadiness` er en singleton med et `volatile` flag. `ProfilesController.Ban` tjekker flaget, **før** profilen ændres, og henter først `IBus` bagefter, så en request ikke kan oprette bussen for tidligt.

```mermaid
flowchart TD
    A["Host starter, REST og GraphQL svarer"] --> B["RebusStartupService: AMQP-loginprobe"]
    B -->|fejler| W["Log warning, vent 250 ms og fordobl op til 10 s"]
    W --> B
    B -->|lykkes| C["Opret bussen ved at hente IBus"]
    C -->|lykkes| D["MarkReady, ban er åben"]
    C -->|fejler| E["Log Critical, exit code 1, stop host"]
    E --> F["restart on-failure starter containeren igen"]
    F --> A
```

| Loglinje | Niveau | Betydning |
|---|---|---|
| `RabbitMQ is not ready for the Rebus saga bus. Retrying in {Delay}.` | Warning | Loginprobe fejlede. |
| `Rebus saga bus started.` | Information | `ban` er åben. |
| `Rebus saga bus could not be created although RabbitMQ was reachable. Stopping the application.` | Critical | Fejlstien: exit code 1. |

Svaret, før bussen er klar, er `503` med `{"error":"The ban saga is not ready yet. Try again shortly."}`.

Bus-oprettelsen forsøges ikke igen i samme proces. Ifølge kodekommentaren i `StartBus` husker Rebus en mislykket oprettelse. Derfor sættes `Environment.ExitCode = 1`, og hosten stoppes, så `restart: on-failure` i `docker-compose.yml` kan starte forfra. Med `dotnet run` er der ingen automatisk genstart.

### Subscription og publish (EasyNetQ)

`MessageHandlerHostedService<T>` opretter subscription i baggrunden med 5 s timeout pr. forsøg og samme backoff (250 ms op til 10 s). `MessageClient.PublishAsync` giver op efter 5 s med en `TimeoutException`. En timeout beviser ikke, at beskeden ikke blev leveret.

### Designvalg

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| Fjern bibliotekets hosted service | Den koblede hele servicens opstart til RabbitMQ. | Fjern den og start bussen selv. | Beholde den og lade containeren genstarte, til RabbitMQ er klar. | CRUD er tilgængelig under udfaldet. Løsningen afhænger af, hvordan `AddRebus` registrerer sig, og skal tjekkes ved opgradering. |
| AMQP-login som probe | Et mislykket forsøg på at oprette bussen kan ikke gentages i processen. | Opret først bussen efter et vellykket login. | TCP-portcheck, fast ventetid. | Fanger også forkerte credentials. Fanger ikke manglende permissions (se fejlstien). |
| Exponential backoff med loft | RabbitMQ kan være væk længe. | 250 ms op til 10 s uden maksimalt antal forsøg. | Fast interval, begrænset antal forsøg. | Hurtig genopretning uden at hamre på brokeren. Op til ca. 10 s ekstra ventetid plus probens timeout. |
| 503 før ændring | `ban` uden saga ville efterlade en inkonsistent tilstand. | Tjek readiness, før profilen ændres. | Bann nu og publicér senere (kræver outbox). | Klienten må prøve igen. Lukker ikke hullet, hvis brokeren forsvinder senere (F10). |
| Ingen automatisk publish-retry | Udfaldet af en timeout er ukendt. | Propagér fejlen. | Retry. | Ingen ekstra dubletter, men beskeder kan gå tabt. |
| Ingen circuit breaker | Profile laver ingen sync kald til andre mikroservices under drift. | Isolation, timeout og retry. | Circuit breaker om broker-kald. | Mindre kompleksitet. Bør genovervejes, hvis der kommer sync kald. |

## 4. Sådan kører du det

```powershell
docker compose up --build -d
docker compose ps
```

## 5. Sådan verificerer du det

De fulde kommandoer står i [testing-guide.md, afsnit 5.3](testing-guide.md#53-rabbitmq-nede-uge-44-task-2). Forløbet er:

| Trin | Handling | Forventet |
|---|---|---|
| 1 | `docker compose stop rabbitmq`, derefter `docker compose restart profilemicroservice` | Containeren er `Up`. Retry-linjer i loggen, ingen `Hosting failed`. |
| 2 | Opret en profil, kald `ban`, læs profilen | Oprettelse virker, `ban` giver 503, `isBanned` er `false`. |
| 3 | `docker compose start rabbitmq`, vent ca. 60 s | `Rebus saga bus started.` i loggen. |
| 4 | Kør stubben, og kald `ban` igen | 202, og `/api/bans/{banId}` viser `Completed`. |

Automatiske tests af retry og timeout (kræver ikke RabbitMQ):

```powershell
dotnet test apps/Profile-Microservice/tests --filter FullyQualifiedName~MessageHandlerHostedServiceTests
```

### Målt 30-11-2026

[Opsætningen](README.md#hvordan-der-er-verificeret-30-11-2026) var compose uden Vault, og kaldene gik gennem gatewayen. Det lukker tre punkter, som `FAILURE-POINTS.md` beskriver som ikke testet.

**503/202 på `ban` gennem gatewayen:** containeren forblev `Up` uden `Hosting failed`. De første delays var 250 ms, 500 ms og 1 s. `ban` gav 503, og `isBanned` var `false`. Efter genopretning gav `ban` 202, og sagaen nåede `Completed` (stubben kørte).

**RabbitMQ forsvinder, efter at bussen er startet:**

| Observation | Resultat |
|---|---|
| `GET` på en profil under udfaldet | 200 |
| `ban` under udfaldet | **500** efter ca. 21 s. Profilen stod som `isBanned = true`. |
| Nyt `ban` på samme profil | 409. Der blev ikke startet en saga for profilen, heller ikke efter genopretningen. |
| `unban` under udfaldet | **500** efter ca. 6 s, men profilen blev unbanned. `UserUnbannedEvent` blev ikke bekræftet sendt. |
| Efter at RabbitMQ var startet igen (ca. 60 s ventetid) | Consumere på `profile-saga` og `MessagePostedEvent`-køen var tilbage. Et nyt `ban` gav 202 og `Completed`. |
| Containeren | Ingen genstarter |

`RebusReadiness` nulstilles aldrig, så endpointet svarer ikke 503 i denne situation. Det bekræfter F10 i praksis: en profil kan ende som bannet uden saga, og API'et kan ikke starte den igen uden et `unban` først.

**Fejlstien:** RabbitMQ-brugeren fik fjernet sine permissions (login virkede, men køer kunne ikke deklareres). Bus-oprettelsen fejlede efter ca. 60 s med `Critical`-linjen ovenfor, processen sluttede med exit code 1, og containeren blev genstartet. Efter at permissions var gendannet, startede bussen, og `ban` gav 202. Mens oprettelsen stod på, gav `ban` 503 uden at ændre profilen. Gendannes permissions inden for de ca. 60 s, gennemføres oprettelsen uden genstart.

## 6. Kendte begrænsninger / ikke verificeret

- Genopkobling er kun testet med ét kort udfald, hvor samme RabbitMQ-container blev stoppet og startet. Lange udfald, netværksfejl og en ny broker uden de gamle køer er ikke testet.
- Om `UserUnbannedEvent` fra det fejlede `unban` senere blev leveret, er ikke undersøgt.
- At en `MessagePostedEvent` faktisk behandles efter genopkobling, er ikke testet. Kun consumeren er set.
- Vault-fejl: med en utilgængelig Vault stopper Profile med `Could not read 'bizcord/profile' from Vault at ...` (målt med en enkelt container uden netværk). Forseglet Vault og genstart i compose er ikke testet 30-11-2026.
- F2, F3, F4, F7, F8, F9, F10 og F11 er fortsat helt eller delvist uløste.

## 7. Relaterede filer

- `apps/Profile-Microservice/FAILURE-POINTS.md`
- `apps/Profile-Microservice/src/Messaging/RebusStartupService.cs`, `RebusServiceCollectionExtensions.cs`, `MessageHandlerHostedService.cs`, `MessageClient.cs`
- `apps/Profile-Microservice/src/EndPoints/ProfileEndpoints.cs`
- `apps/Profile-Microservice/tests/MessageHandlerHostedServiceTests.cs`
- `docker-compose.yml`
