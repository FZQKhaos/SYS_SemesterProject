# East/West-sikkerhed og Vault (uge 45)

## 1. Formål og afgrænsning

Dokumentet beskriver trust-modellen, hvad der beskytter trafikken mellem services, og hvordan Profile henter sin hemmelighed i Vault. Opsætningen af Vault står i runbooken [vault-setup.md](vault-setup.md), og gatewayens regler står i [gateway-routing-authorization.md](gateway-routing-authorization.md).

## 2. Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| East/West: en service validerer selv kald | Profile validerer JWT og kræver policyen `InternalService` på `/api/internal/profiles` (`Program.cs`, `EndPoints/InternalProfilesEndpoints.cs`). **Gælder kun dette endpoint.** |
| Services er ikke eksponeret unødigt | `profilemicroservice` har ingen `ports` i `docker-compose.yml`. |
| Hemmeligheder i Vault | Profile læser RabbitMQ-passwordet fra Vault ved opstart (`Program.cs`, `VaultSettings.cs`, `SecretSettings.cs`). |
| Least privilege | Egen userpass-bruger `profile-svc` med policyen `profile-read` ([vault-setup.md](vault-setup.md)). Policyen ligger ikke i repoet. |

## 3. Design

### North/South og East/West

- **North/South** er trafik mellem klient og system. Den går gennem gatewayen (port `8000`) og, for tokens, direkte til Auth-Service (`127.0.0.1:8100`).
- **East/West** er trafik mellem services: gateway til Profile, og services til RabbitMQ, Vault og Elasticsearch.

```mermaid
flowchart LR
    subgraph Host["Hosten"]
        C["Klient"]
    end
    subgraph Net["Compose-netværk (ét fælles default-netværk)"]
        G["Gateway<br/>token og role"]
        A["Auth-Service"]
        P["Profile<br/>token kun på /api/internal/profiles"]
        R[("RabbitMQ")]
        V["Vault"]
        X["Enhver anden container på netværket"]
    end
    C -->|North/South| G
    C -->|North/South| A
    G -->|"East/West, HTTP"| P
    P -->|"East/West, AMQP"| R
    P -->|"East/West, HTTP"| V
    X -.->|"kan kalde Profile direkte"| P
```

### Hvad beskytter hvad

| Beskyttelse | Virker mod kald gennem gatewayen | Virker mod direkte kald inde i netværket |
|---|---|---|
| JWT-validering i gatewayen | ja | nej |
| `RouteClaimsRequirement` (ban, unban, bans, internal) | ja | nej |
| Header stripping | ja | nej |
| Ingen publiceret port for Profile | forhindrer direkte adgang fra hosten | nej |
| JWT og policy i Profile | kun `/api/internal/profiles` | kun `/api/internal/profiles` |

Målt 30-11-2026 med en midlertidigt publiceret Profile-port, som svarer til en kalder inde på netværket:

| Direkte kald til Profile | Resultat |
|---|---|
| `/api/internal/profiles` uden token / `viewer` / `internal-service` | 401 / 403 / 200 |
| `GET /api/profiles` uden token | 200 |
| `GET /api/profiles/me` med `X-UserId: hacker` | 200 med `{"userId":"hacker"}` |
| `POST /graphql` uden token | virker |
| `POST /api/profiles/{id}/ban` uden token | 202, profilen kan bannes |

`ProfilesController`, `BanSagaController` og GraphQL har ingen `[Authorize]`, og `Program.cs` sætter ingen fallback policy. East/West-sikkerheden er derfor **delvis**: den er vist på ét endpoint, og resten bygger på netværksisolering.

### Ikke implementeret

- mTLS eller anden TLS mellem services. Trafikken er HTTP og AMQP uden kryptering, og Vault har `tls_disable = 1`.
- Netværkssegmentering. `docker-compose.yml` definerer ingen egne `networks`.
- Service-til-service-identitet i gatewayens kald. Klientens token sendes videre.
- Separate RabbitMQ-brugere og permissions. Compose opretter én bruger, og stubbens standardværdier bruger den samme. Beskeder signeres ikke, så en, der har brugerens credentials, kan publicere fx events til sagaen.
- Authorization i Elasticsearch og Kibana (`xpack.security.enabled: "false"`).

### Vault i koden

| Element | Værdi | Kilde |
|---|---|---|
| Aktivering | Kun når `Vault:Address` er sat. Ellers springes Vault over. | `Program.cs` |
| Login | userpass, brugeren fra `Vault:Username` (`profile-svc` i compose) | `Program.cs`, `docker-compose.yml` |
| Secret engine | KV version 2 (`KvV2Read`) | `Program.cs` |
| Mount | `secret` (default i `VaultSettings.MountPath`) | `VaultSettings.cs` |
| Sti | `bizcord/profile` (default i `VaultSettings.SecretPath`). HTTP-stien er `secret/data/bizcord/profile`. | `VaultSettings.cs` |
| Nøgle i secret | `RabbitMqPassword` | `SecretSettings.cs` |
| Klientbibliotek | `HashiCorp.Vault` 0.3.0 | `src.csproj` |

Passwordet lægges i konfigurationen som `RABBITMQ_PASSWORD` (in-memory), så både EasyNetQ (`AddMessageClient`) og Rebus (`AddRebusSaga`) bruger det. `SecretSettings` registreres også som singleton.

```mermaid
sequenceDiagram
    participant P as Profile (opstart)
    participant V as Vault
    P->>V: userpass login som profile-svc
    V-->>P: client token
    P->>V: KV v2 read secret/bizcord/profile
    V-->>P: RabbitMqPassword
    P->>P: Sæt RABBITMQ_PASSWORD i konfigurationen
```

### Når Vault er nede eller forseglet

Login og læsning sker synkront, før applikationen bygges. Fejler det, kastes `InvalidOperationException` med teksten `Could not read 'bizcord/profile' from Vault at <adresse>: <årsag>`. Mangler nøglen, er teksten `Vault secret is missing the key 'RabbitMqPassword'.` Processen stopper.

Der er ingen retry i koden. Compose venter kun på `service_started` og genstarter Profile (`restart: on-failure`). En genstart låser ikke Vault op. Det skal gøres manuelt (F7).

### Designvalg

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| Netværksisolering plus ét beskyttet endpoint | Profile må kun nås gennem gatewayen. | Ingen publiceret port. Egen JWT-validering på det interne endpoint. | `[Authorize]` på alle endpoints, fallback policy, mTLS, service mesh. | Enkelt og let at teste lokalt. En kompromitteret container på netværket har fri adgang til det meste af Profile. |
| Vault til RabbitMQ-passwordet | Hemmeligheden skal ikke stå i Profiles konfiguration. | Hentes ved opstart. | Miljøvariabel, Docker secrets, cloud secret manager. | Passwordet er ikke miljøvariabel på Profile. Det står dog stadig som `RABBITMQ_DEFAULT_PASS` i compose (udviklingsværdi). |
| userpass som login | Profile skal have sin egen identitet. | userpass-bruger med password fra `.env`. | AppRole, Kubernetes auth, statisk token. | Enkel opsætning. "Secret zero" er flyttet til `.env`. AppRole passer bedre til maskiner. |
| Fail fast | Uden passwordet kan messaging ikke virke. | Stop opstarten. | Starte uden messaging og prøve igen. | Fejlen er tydelig, men hele API'et er nede, i modsætning til ved RabbitMQ-udfald. |
| File storage | Lokal udvikling. | `storage "file"` med volumen `vault-data`. | Dev mode, integrated storage (Raft). | Data overlever genstart, men Vault starter forseglet og har ingen redundans. |

## 4. Sådan kører du det

Følg [vault-setup.md](vault-setup.md) første gang. Derefter:

```powershell
docker compose up -d vault
docker compose exec vault vault operator unseal    # gentages, indtil threshold er nået
docker compose up --build -d
```

## 5. Sådan verificerer du det

- Vault og policy: [testing-guide.md, afsnit 5.5](testing-guide.md#55-vault-uge-45-task-2). Forventet: 200 på egen sti og 403 på andre stier og ved skrivning.
- East/West: [testing-guide.md, afsnit 5.4](testing-guide.md#54-eastwest-sikkerhed-profile-direkte-uge-45-task-1). Forventet: 401, 403 og 200 på `/api/internal/profiles`.
- Profile har ingen publiceret port:

```powershell
docker compose ps profilemicroservice
```

Forventet: kolonnen `PORTS` viser højst `8080/tcp` uden `->`.

## 6. Kendte begrænsninger / ikke verificeret

- Policyen `profile-read` ligger ikke som fil i repoet. HCL i runbooken er formuleret ud fra koden. Den kørende policy er ikke sammenlignet med den.
- Vault-login, policy-tests og opstart med forseglet Vault er ikke gentaget 30-11-2026. Kun seal-status blev aflæst, og en utilgængelig Vault blev testet.
- Profiles token fra Vault fornyes ikke. Det bruges kun ved opstart, så ændringer i secret kræver genstart af Profile.
- `.dockerignore` udelukker kun `bin`, `obj`, `.git` og `.vs`. Dockerfiles bruger `COPY . .`, så `.env` kan komme med i build context og i build-lag. Final image får kun output fra `dotnet publish`.
- RabbitMQ (`5672`, `15672`), gatewayen og Fluentd (`24224`) publiceres på alle interfaces. RabbitMQ bruger udviklings-credentials fra compose.

## 7. Relaterede filer

- `apps/Profile-Microservice/src/Program.cs`, `VaultSettings.cs`, `SecretSettings.cs`
- `apps/Profile-Microservice/src/EndPoints/InternalProfilesEndpoints.cs`
- `apps/Vault/config.hcl`, `docker-compose.yml`, `.dockerignore`
