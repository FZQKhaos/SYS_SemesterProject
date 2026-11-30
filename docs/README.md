# Dokumentation: Bizcord User Profiles

## Indeks

| Dokument | Indhold |
|---|---|
| [gateway-routing-authorization.md](gateway-routing-authorization.md) | Uge 43: Ocelot-ruter, JWT-validering, authorization og header stripping. |
| [reliability.md](reliability.md) | Uge 44: fejlpunkter F1-F11, retry, timeout og opstart uden RabbitMQ. |
| [security-east-west-vault.md](security-east-west-vault.md) | Uge 45: trust-model, East/West-sikkerhed og brugen af Vault i koden. |
| [vault-setup.md](vault-setup.md) | Uge 45: runbook til opsætning, unseal og geninitialisering af Vault. |
| [saga-ban-user.md](saga-ban-user.md) | Uge 46, Task 01: scenariet "ban af en bruger" og analysen af sagaen. |
| [saga-task02.md](saga-task02.md) | Uge 46, Task 02: den orchestrated saga med Rebus. |
| [Sidecar - Logging med Fluentd.md](Sidecar%20-%20Logging%20med%20Fluentd.md) | Uge 47: logging-sidecar med Fluentd, Elasticsearch og Kibana. |
| [graphql.md](graphql.md) | Uge 47: GraphQL-endpointet, schema, eksempler og tests. |
| [analysis-and-design.md](analysis-and-design.md) | Domæne, bounded contexts, data ownership og interaktioner. |
| [testing-guide.md](testing-guide.md) | Alle automatiske og manuelle tests med kommandoer. |
| [Profile README](../apps/Profile-Microservice/README.md) (engelsk) | Servicens ansvar, events og tests. |
| [FAILURE-POINTS.md](../apps/Profile-Microservice/FAILURE-POINTS.md) (engelsk) | Det fulde katalog over fejlpunkter. |

Om designvalg: afsnittene "Overvejede alternativer" beskriver relevante alternativer og de trade-offs, der taler for og imod dem. De er ikke et referat af møder eller beslutningsforløb.

## Systemoversigt

### Services og porte

| Service i compose | Kode / image | Port på hosten | Rolle |
|---|---|---|---|
| `gateway` | `apps/Gateway` | `8000` (alle interfaces) | Indgang til Profile. Routing og authorization. |
| `auth-service` | `apps/Auth-Service` | `127.0.0.1:8100` | Udsteder JWT. |
| `profilemicroservice` | `apps/Profile-Microservice` | ingen (intern `8080`) | REST, GraphQL, saga og event-consumer. |
| `rabbitmq` | `rabbitmq:3-management` | `5672`, `15672` (alle interfaces) | Message broker og management-UI. |
| `vault` | `hashicorp/vault:1.21.0` | `127.0.0.1:8200` | Opbevarer Profiles hemmelighed. |
| `fluentd` | `fluentd/Dockerfile` | `24224` TCP/UDP (alle interfaces) | Logging-sidecar. |
| `elasticsearch` | `elasticsearch:8.15.3` | `127.0.0.1:9200` | Gemmer logs. |
| `kibana` | `kibana:8.15.3` | `127.0.0.1:5601` | Søgning i logs. |
| (ikke i compose) | `apps/Servers-Stub` | ingen | Stub for Servers, Voice, Sessions og Messaging. Køres med `dotnet run`. |

Kilde: [docker-compose.yml](../docker-compose.yml). Når Profile køres lokalt med `dotnet run --launch-profile http`, lytter den på `http://localhost:5210`.

### Hvem taler med hvem

| Fra | Til | Form | Indhold |
|---|---|---|---|
| Klient | Auth-Service | sync, HTTP | Henter token. Går ikke gennem gatewayen. |
| Klient | Gateway | sync, HTTP | REST og GraphQL. |
| Gateway | Profile | sync, HTTP | Videresendte requests. |
| Profile | Vault | sync, HTTP | Login og læsning af secret, kun ved opstart. |
| Profile | RabbitMQ (EasyNetQ) | async | Consumer `MessagePostedEvent`. Publisher `ProfileActivityUpdatedEvent` og `UserUnbannedEvent`. |
| Profile | RabbitMQ (Rebus) | async | Ban-sagaen: commands og events. |
| Servers-Stub | RabbitMQ | async | Deltager i sagaen (Rebus) og i unban-forløbet (EasyNetQ). |
| Fluentd | Docker-logfiler, Elasticsearch | sidecar | Læser Profiles stdout og videresender. |

### Request-flow

```mermaid
sequenceDiagram
    participant C as Klient
    participant A as Auth-Service
    participant G as Gateway
    participant P as Profile
    C->>A: POST /connect/token (clientId, clientSecret)
    A-->>C: JWT med claims sub og role
    C->>G: Request med Authorization Bearer
    G->>G: Fjern X-UserId og X-Role fra klienten
    G->>G: Valider token og krævet role
    G->>P: Videresend request
    P-->>G: Svar
    G-->>C: Svar
```

## Forudsætninger

- Docker Desktop, .NET 10 SDK og PowerShell.
- En `.env`-fil i repo-roden.
- En initialiseret Vault, der er låst op ([vault-setup.md](vault-setup.md)). Uden den kan Profile ikke starte i compose.

### Variabler i `.env`

`.env` må aldrig committes. Compose stopper med en fejl, hvis en variabel mangler, også hvis du kun starter en enkelt service.

| Variabel | Formål | Bruges af |
|---|---|---|
| `JWT_SIGNING_KEY` | Symmetrisk nøgle på mindst 32 bytes til signering og validering af JWT. | `auth-service`, `gateway`, `profilemicroservice` |
| `MESSAGE_SERVICE_SECRET` | Client secret for `messageservice` (role `internal-service`). | `auth-service` |
| `UNPRIVILEGED_SECRET` | Client secret for `unprivileged` (role `viewer`). | `auth-service` |
| `PROFILE_SVC_VAULT_PASSWORD` | Password til Vault-brugeren `profile-svc`. | `profilemicroservice` |

## Kør alt

```powershell
docker compose up -d vault            # lås Vault op bagefter, se vault-setup.md
docker compose up --build -d
docker compose ps
dotnet run --project apps/Servers-Stub/src/ServersStub.csproj   # separat vindue, nødvendig for ban
```

## Verificér alt

| Område | Hurtigt tjek | Detaljer |
|---|---|---|
| Automatiske tests | `docker compose stop profilemicroservice`, `docker compose up rabbitmq -d`, `dotnet test apps/Profile-Microservice/tests` (14 tests) | [testing-guide.md, afsnit 4](testing-guide.md#4-automatiske-tests) |
| Gateway | Kald uden token giver 401 | [gateway](gateway-routing-authorization.md#5-sådan-verificerer-du-det) |
| Reliability | `ban` giver 503, før saga-bussen er klar | [reliability](reliability.md#5-sådan-verificerer-du-det) |
| East/West og Vault | `/api/internal/profiles` uden token giver 401 direkte på Profile | [sikkerhed](security-east-west-vault.md#5-sådan-verificerer-du-det) |
| Saga | `ban` ender i `Completed`, når stubben kører | [saga](saga-task02.md#sådan-verificerer-du-det) |
| Logging | `bizcord-logs-*` har dokumenter | [sidecar](Sidecar%20-%20Logging%20med%20Fluentd.md#sådan-verificerer-du-det) |
| GraphQL | `{ profiles { id } }` gennem gatewayen | [graphql](graphql.md#5-sådan-verificerer-du-det) |

Efter `docker compose up -d` skal du igen have kørt stubben mindst én gang, hvis RabbitMQ-containeren er blevet genskabt (fx efter `docker compose down`).

### Hvordan der er verificeret 30-11-2026

Målingerne, som dokumenterne omtaler med denne dato, er udført i et separat compose-projekt med samme `docker-compose.yml` og en midlertidig override-fil, der ikke ligger i repoet:

- egne porte, volumes og midlertidige engangsværdier som secrets
- **uden Vault**: `Vault__Address` var tom, og RabbitMQ-passwordet blev givet som miljøvariabel
- ekstra publiceret port til Profile, så direkte adgang kunne testes
- Servers-Stub kørt med `dotnet run` mod samme RabbitMQ

Opstart med Vault og de enkelte trin i [vault-setup.md](vault-setup.md) er derfor ikke en del af målingerne.

## Ordliste

| Term | Forklaring |
|---|---|
| gateway | Fælles indgang, der modtager klienternes requests og sender dem videre. |
| routing | Valg af downstream-service ud fra sti og HTTP-metode. |
| authentication | Kontrol af, hvem der kalder. |
| authorization | Kontrol af, hvad den, der kalder, må. |
| token / claim | Signeret bevis på identitet (JWT) og de oplysninger, det indeholder. |
| policy | Navngiven regel for adgang, både i ASP.NET Core og i Vault. |
| header stripping | Gatewayen fjerner headers fra klienten, som kun systemet selv må sætte. |
| upstream / downstream | Siden mod klienten og siden mod servicen, set fra gatewayen. |
| East/West / North/South | Trafik mellem services og trafik mellem klient og system. |
| bounded context | Afgrænset del af domænet med egne data og eget sprog. |
| message broker / queue | Mellemled for beskeder (RabbitMQ) og den kø, de venter i. |
| consumer | Komponent, der modtager og behandler beskeder. |
| command / event | Besked, der beder én modtager gøre noget, og besked om, at noget er sket. |
| saga | Forløb af lokale trin på tværs af services uden en fælles transaktion. |
| orchestration / choreography | En central komponent styrer forløbet, eller hver service reagerer selv på events. |
| compensation | Handling, der ophæver virkningen af et tidligere trin. |
| pivot | Trinnet, hvorefter sagaen kun går fremad. |
| retry / backoff | Nyt forsøg og den voksende pause mellem forsøgene. |
| timeout | Øvre grænse for ventetid. |
| circuit breaker | Mønster, der midlertidigt stopper kald til en fejlende afhængighed. |
| dead letter | Besked, der flyttes til en fejlkø, når den ikke kan behandles. |
| idempotent | Kan udføres flere gange med samme resultat. |
| outbox | Beskeder gemmes sammen med dataændringen og publiceres bagefter. |
| unseal | Oplåsning af Vault, så den kan læse sine krypterede data. |
| sidecar | Hjælpecontainer ved siden af en service med en tværgående opgave. |
