# API Gateway: routing og authorization (uge 43)

## 1. Formål og afgrænsning

Dokumentet beskriver vores egen Ocelot-gateway i `apps/Gateway`: ruterne, JWT-valideringen, authorization og header stripping. Gatewayen er en del af dette repo og er **ikke** lærerens standalone-gateway. Sikkerheden mellem services er beskrevet i [security-east-west-vault.md](security-east-west-vault.md).

## 2. Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| Routing gennem en gateway | 8 ruter i `apps/Gateway/src/ocelot.json`. Gatewayen publiceres på port `8000` (`docker-compose.yml`). |
| Authentication ved gatewayen | Alle 8 ruter har `AuthenticationProviderKeys: ["Bearer"]`. JWT-validering i `apps/Gateway/src/Program.cs`. |
| Authorization efter role | `RouteClaimsRequirement: { "role": "internal-service" }` på 4 ruter. |
| Klienten må ikke kunne udgive sig for en anden | Header stripping af `X-UserId` og `X-Role` i `Program.cs` og `AddHeadersToRequest` på `/api/profiles/me`. |
| Udstedelse af tokens | `POST /connect/token` i `apps/Auth-Service/src/Program.cs`. |

## 3. Design

### Ruter

Alle ruter går til `http://profilemicroservice:8080`.

| # | Upstream-sti | Metode | Downstream-sti | Token | Krævet role |
|---|---|---|---|---|---|
| 1 | `/internal/profiles` | GET | `/api/internal/profiles` | ja | `internal-service` |
| 2 | `/api/profiles/me` (`Priority: 1`) | GET | `/api/profiles/me` | ja | ingen |
| 3 | `/api/profiles` | GET, POST | `/api/profiles` | ja | ingen |
| 4 | `/api/profiles/{id}` | GET, PUT, DELETE | `/api/profiles/{id}` | ja | ingen |
| 5 | `/api/profiles/{id}/ban` | POST | `/api/profiles/{id}/ban` | ja | `internal-service` |
| 6 | `/api/profiles/{id}/unban` | POST | `/api/profiles/{id}/unban` | ja | `internal-service` |
| 7 | `/api/bans/{banId}` | GET | `/api/bans/{banId}` | ja | `internal-service` |
| 8 | `/graphql` | POST | `/graphql` | ja | ingen |

`ocelot.json` indeholder hverken rate limiting, `QoSOptions` eller egne timeouts (fejlpunkt F8, se [reliability.md](reliability.md)).

"Ingen" krævet role betyder, at **ethvert gyldigt token** giver adgang. En `viewer` kan altså oprette, ændre og slette profiler, både via REST og GraphQL.

### Request-flow

```mermaid
flowchart TD
    R["Request til gatewayen"] --> S["Fjern X-UserId og X-Role"]
    S --> M{"Matcher sti og metode en rute?"}
    M -->|nej| N["404"]
    M -->|ja| T{"Gyldigt Bearer token?"}
    T -->|nej| U["401"]
    T -->|ja| Q{"Opfylder token RouteClaimsRequirement?"}
    Q -->|nej| F["403"]
    Q -->|ja| H["Tilføj headers fra claims (kun ruten me)"]
    H --> P["Videresend til Profile"]
```

Diagrammet viser udfaldene. Den interne rækkefølge i Ocelot er ikke undersøgt. Det eneste, vores egen kode bestemmer, er, at header stripping sker før `UseOcelot()`.

### Tokens

Auth-Service udsteder et token, når `clientId` og `clientSecret` passer. Klienterne står i `apps/Auth-Service/src/appsettings.json` (`messageservice` med role `internal-service` og `unprivileged` med role `viewer`). Deres secrets kommer fra miljøvariabler. Sammenligningen bruger `CryptographicOperations.FixedTimeEquals` (`SecretMatches`).

| Egenskab | Værdi eller kilde |
|---|---|
| Algoritme | HMAC-SHA256, symmetrisk nøgle |
| Claims | `sub` (clientId) og `role` |
| Levetid | 5 minutter (`Jwt:LifetimeMinutes`) |
| Issuer / audience | `Jwt__Issuer` og `Jwt__Audience` i `docker-compose.yml` (`bizcord-auth`, `internal-api`) |
| Nøgle | `Jwt__SigningKey`, sat fra `JWT_SIGNING_KEY` |

Gatewayen validerer issuer, audience, levetid og signatur med `ClockSkew` på 30 sekunder. `MapInboundClaims = false` bevarer claim-navnene `sub` og `role`, som `ocelot.json` henviser til. Gatewayen og Auth-Service afbryder opstarten, hvis nøglen er kortere end 32 bytes.

### Header stripping

Angrebet, der forhindres: `GET /api/profiles/me` svarer med den bruger, der står i headeren `X-UserId` (`ProfilesController.GetMe`). Hvis gatewayen lod klientens egne headers passere, kunne en klient med et gyldigt token sende `X-UserId: <en-anden-bruger>` og optræde som den bruger.

Derfor sker der to ting:

1. En middleware før Ocelot fjerner `X-UserId` og `X-Role` fra **alle** indkommende requests.
2. På ruten `/api/profiles/me` sætter `AddHeadersToRequest` de to headers igen ud fra de validerede claims (`Claims[sub] > value` og `Claims[role] > value`).

### Hvordan downstream-services stoler på gatewayen

- `/api/profiles/me` stoler **blindt** på `X-UserId`. Profile kan ikke se, om headeren kommer fra gatewayen.
- Tilliden bygger på netværket: `profilemicroservice` har ingen publiceret port i compose.
- Kun `/api/internal/profiles` validerer selv tokenet i Profile (`[Authorize(Policy = "InternalService")]`). Det virker gennem gatewayen, fordi `Authorization`-headeren følger med downstream: et kald til `/internal/profiles` med rigtig role gav 200 (målt 30-11-2026).
- De øvrige endpoints i Profile har ingen authorization. Se [security-east-west-vault.md](security-east-west-vault.md).

`/graphql` er kun åben for `POST` med Bearer token. GraphQL har ingen egen authorization ([graphql.md](graphql.md)).

### Designvalg

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| Egen gateway | Ruter og role-krav følger Profiles API og ændres sammen med det. | Gatewayen ligger i repoet (`apps/Gateway`) og bygges af vores compose. | En delt eller udleveret standalone-gateway. | Ruter versioneres sammen med servicen. Til gengæld har vi selv ansvaret for drift og sikkerhed. |
| Ocelot | Projektet er i .NET, og behovet er routing og authorization. | Ocelot 25.0.2 med deklarative ruter i `ocelot.json`. | YARP, en reverse proxy uden for .NET, egen proxy-kode. | Ruter kan læses ét sted. Ændringer kræver nyt image, fordi filen bygges ind. |
| Authorization i ruten | Nogle handlinger må kun udføres af interne services. | `RouteClaimsRequirement` på claim `role`. | Kun authorization i hver service. | Afvisning sker tidligt. Reglen beskytter ikke kald, der går uden om gatewayen. |
| Header stripping globalt | Identitets-headers må ikke kunne styres af klienten. | Fjern headers på alle requests før routing. | Kun at overskrive dem på ruten `me`. | En ny rute er beskyttet fra start. Nye identitets-headers skal huskes på listen. |
| Specifik rute for `me` | `/api/profiles/me` matcher også `/api/profiles/{id}`. | `Priority: 1` på `me`. | Et andet stinavn uden overlap. | Pæn URL, men `me` kan ikke være et profil-id. |
| Symmetrisk JWT-nøgle | Tre services skal kunne bruge tokens. | Én delt HMAC-nøgle. | Asymmetrisk signering, hvor kun Auth-Service har den private nøgle. | Enkel opsætning, men alle tre services kan udstede gyldige tokens (F11). |

## 4. Sådan kører du det

Sæt først `.env` og Vault op ([README](README.md#kør-alt)). Derefter:

```powershell
docker compose up --build -d
docker compose ps
```

Ændringer i `ocelot.json` kræver `--build`.

Hent `$tok` (`internal-service`) og `$tokV` (`viewer`) med kommandoerne i [testing-guide.md, afsnit 1](testing-guide.md#tokens-bruges-i-de-fleste-manuelle-tests). Tokens udløber efter 5 minutter.

## 5. Sådan verificerer du det

```powershell
# 1. Uden token og med ugyldigt token
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8000/api/profiles/me
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer abc" http://localhost:8000/api/profiles/me

# 2. Gyldigt token
curl.exe -s -w " %{http_code}`n" -H "Authorization: Bearer $tok" http://localhost:8000/api/profiles/me

# 3. Forsøg på at spoofe identiteten
curl.exe -s -w " %{http_code}`n" -H "Authorization: Bearer $tok" -H "X-UserId: hacker" -H "X-Role: admin" http://localhost:8000/api/profiles/me

# 4. Role-krav
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $tokV" http://localhost:8000/internal/profiles
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $tok" http://localhost:8000/internal/profiles

# 5. Ukendt rute, downstream-sti og forkert metode
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $tok" http://localhost:8000/findes-ikke
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $tok" http://localhost:8000/api/internal/profiles
curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $tok" http://localhost:8000/graphql
```

| Trin | Forventet |
|---|---|
| 1 | `401` og `401` |
| 2 | `{"userId":"messageservice"} 200` |
| 3 | `{"userId":"messageservice"} 200` (klientens headers ignoreres) |
| 4 | `403` og `200` |
| 5 | `404`, `404` og `404` |

Alle resultater i tabellen er målt 30-11-2026 ([opsætning](README.md#hvordan-der-er-verificeret-30-11-2026)). Desuden blev det målt, at en `viewer` får 403 på `ban`, `unban` og `/api/bans/{banId}`, men 200 på listen og 201 ved oprettelse. Forkert `clientSecret` gav 401 hos Auth-Service. Flere kommandoer står i [testing-guide.md, afsnit 5.1 og 5.2](testing-guide.md#51-routing-gennem-gatewayen-uge-43-task-1).

## 6. Kendte begrænsninger / ikke verificeret

- Ingen rate limiting, QoS eller egne timeouts i gatewayen. Ocelots standardadfærd ved langsomme downstream-kald er ikke undersøgt.
- Kun én gateway-instans. `gateway` har ingen `restart`-politik i compose.
- Ingen TLS: gatewayen kører HTTP.
- Authorization findes kun på `role`. Der er ingen kontrol af, om den, der kalder, ejer profilen.
- Auth-Service nås direkte på `127.0.0.1:8100` og går ikke gennem gatewayen.
- Udløbne tokens og tokens med forkert issuer eller audience er ikke testet gennem gatewayen.
- At `X-Role` fra klienten fjernes, følger af koden. `GetMe` returnerer kun `userId`, så det kan ikke ses i svaret.

## 7. Relaterede filer

- `apps/Gateway/src/Program.cs`, `apps/Gateway/src/ocelot.json`, `apps/Gateway/src/Gateway.csproj`, `apps/Gateway/Dockerfile`
- `apps/Auth-Service/src/Program.cs`, `apps/Auth-Service/src/appsettings.json`
- `apps/Profile-Microservice/src/EndPoints/ProfileEndpoints.cs`, `apps/Profile-Microservice/src/EndPoints/InternalProfilesEndpoints.cs`
- `docker-compose.yml`
