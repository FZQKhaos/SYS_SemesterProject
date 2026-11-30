# GraphQL (uge 47)

## 1. Formål og afgrænsning

Dokumentet beskriver Profiles GraphQL-endpoint: schema, eksempler, authorization og tests. GraphQL er et ekstra presentation layer ved siden af REST og bruger samme `IProfileService`. Ban og unban findes kun i REST.

## 2. Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| GraphQL-endpoint i en service | `POST /graphql` (`MapGraphQL` i `Program.cs`) med HotChocolate (`HotChocolate.AspNetCore` 16.7.5 i `src.csproj`). |
| Queries | `GraphQL/ProfileQuery.cs` |
| Mutations | `GraphQL/ProfileMutation.cs` |
| Klienten vælger felter | Testen `CreateProfile_ThenQueryById_ReturnsOnlyRequestedFields`. |
| Adgang gennem gatewayen | Ruten `/graphql` i `apps/Gateway/src/ocelot.json` (kun `POST`, kræver Bearer token). |
| Automatiske tests | 5 tests i `apps/Profile-Microservice/tests/GraphQLTests.cs`. |

## 3. Design

```mermaid
flowchart LR
    C["Klient"] -->|"POST /graphql + Bearer"| G["Gateway"]
    G --> H["HotChocolate"]
    H --> Q["ProfileQuery / ProfileMutation"]
    R["ProfilesController (REST)"] --> S["IProfileService"]
    Q --> S
    Q --> M["ProfileMapper"]
    M --> D["ProfileDto"]
```

### Schema

Skemaet herunder er udledt af C#-koden. Det er ikke eksporteret fra serveren, fordi introspection var afvist i containeren (`Production`) med fejlkoden `HC0046`.

```graphql
type Query {
  profiles: [ProfileDto!]!
  profileById(id: String!): ProfileDto
}

type Mutation {
  createProfile(input: CreateProfileInput!): ProfileDto!
  updateProfile(input: UpdateProfileInput!): ProfileDto!
  deleteProfile(id: String!): Boolean!
}

type ProfileDto {
  id: String!
  createdAt: DateTime
  displayName: String
  isBanned: Boolean!
}

input CreateProfileInput {
  displayName: String!
}

input UpdateProfileInput {
  id: String!
  displayName: String!
}
```

`isBanned` kommer fra `Profile.IsBanned` via `ProfileMapper.ToSharedModel` til `ProfileDto`. Klienten får feltet ved at bede om det. `LastMessageAt`, `BannedAt` og `Friends` findes på entiteten, men er ikke en del af `ProfileDto` og kan ikke hentes. Et kald til `lastMessageAt` afvises.

### Fejl

| Situation | Svar |
|---|---|
| Tomt `displayName` | GraphQL-fejl med `extensions.code = DISPLAYNAME_REQUIRED` |
| `updateProfile` med ukendt id | GraphQL-fejl med `extensions.code = PROFILE_NOT_FOUND` |
| `profileById` med ukendt id | `null`, ingen fejl |
| `deleteProfile` med ukendt id | `false` |

De to fejlkoder returneres med HTTP 200 og et `errors`-felt.

### Authorization

**GraphQL har ingen egen authorization.** Der er hverken `[Authorize]` på resolvers eller krav på `MapGraphQL`. Kun gatewayen beskytter `/graphql`. Det betyder:

- Ethvert gyldigt token giver adgang til alle queries og mutations. En `viewer` kan oprette og slette (en mutation med `viewer`-token blev gennemført, målt 30-11-2026).
- Kan en kalder nå Profile-porten direkte, kræves der intet token. I compose er porten ikke publiceret, men andre containere på netværket kan nå den. Det samme gælder ved `dotnet run` på port `5210`.

Se [security-east-west-vault.md](security-east-west-vault.md#hvad-beskytter-hvad).

### Designvalg

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| HotChocolate | GraphQL i ASP.NET Core. | Code-first med `AddQueryType` og `AddMutationType`. | GraphQL.NET, schema-first. | Skemaet følger C#-typerne. Ændringer i C# kan ændre kontrakten. |
| Ved siden af REST | Eksisterende klienter bruger REST. | Fælles `IProfileService`. | Erstatte REST, separat BFF-service. | Ingen duplikeret domænelogik. Validering gentages i controller og mutation. |
| Egne input-typer | Skemaet skal kunne udvikle sig uafhængigt af REST. | `CreateProfileInput`, `UpdateProfileInput`. | Genbruge REST-requests. | Lidt mere kode, løsere kobling. |
| `ProfileDto` som output | Samme kontrakt som REST. | Genbrug af `Shared`-modellen. | Egen GraphQL-type. | Enkelt, men typenavnet `ProfileDto` bliver synligt i schemaet. |
| Authorization kun i gatewayen | Samme model som de fleste REST-endpoints. | Ingen kontrol i Profile. | `HotChocolate.Authorization` med policies pr. resolver. | Enkelt, men ingen defense in depth og ingen forskel på roles. |
| Kun `POST` | Queries sendes i body. | Gatewayen tillader kun `POST`. | Også `GET`. | `GET /graphql` gennem gatewayen giver 404. |

## 4. Sådan kører du det

```powershell
docker compose up --build -d
```

Hent `$tok` som vist i [testing-guide.md, afsnit 1](testing-guide.md#tokens-bruges-i-de-fleste-manuelle-tests). Eksemplerne sender JSON til `curl.exe` via stdin (`--data-binary "@-"`), så PowerShell ikke ændrer anførselstegnene.

```powershell
function Send-Gql($query, $variables = @{}) {
  @{ query = $query; variables = $variables } | ConvertTo-Json -Depth 5 -Compress |
    curl.exe -s -H "Authorization: Bearer $tok" -H "Content-Type: application/json" --data-binary "@-" http://localhost:8000/graphql
}
```

Mutation, opret:

```powershell
Send-Gql 'mutation($n: String!) { createProfile(input: { displayName: $n }) { id displayName isBanned } }' @{ n = 'Ada' }
```

Query, liste, og gem et id:

```powershell
Send-Gql '{ profiles { id displayName isBanned } }'
$id = (Send-Gql '{ profiles { id } }' | ConvertFrom-Json).data.profiles[0].id
```

Query, én profil med `isBanned`:

```powershell
Send-Gql 'query($id: String!) { profileById(id: $id) { displayName isBanned createdAt } }' @{ id = $id }
```

Mutations, ret og slet:

```powershell
Send-Gql 'mutation($id: String!) { updateProfile(input: { id: $id, displayName: "Ada L" }) { displayName } }' @{ id = $id }
Send-Gql 'mutation($id: String!) { deleteProfile(id: $id) }' @{ id = $id }
```

## 5. Sådan verificerer du det

| Kald | Forventet svar |
|---|---|
| `createProfile` | `data.createProfile` med `id`, `displayName` og `"isBanned":false` |
| `profileById` | Kun de ønskede felter |
| `updateProfile` | `{"data":{"updateProfile":{"displayName":"Ada L"}}}` |
| `deleteProfile` | `{"data":{"deleteProfile":true}}` |

Uden token:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" -X POST http://localhost:8000/graphql
```

Forventet: `401`. Eksemplerne og 401 er kørt gennem gatewayen 30-11-2026 (mod `localhost`-porten i [testopsætningen](README.md#hvordan-der-er-verificeret-30-11-2026)). Flere cases står i [testing-guide.md, afsnit 5.8](testing-guide.md#58-graphql-uge-47-task-2).

### Automatiske tests

```powershell
dotnet test apps/Profile-Microservice/tests --filter FullyQualifiedName~GraphQLTests
```

| Test | Viser |
|---|---|
| `CreateProfile_ThenQueryById_ReturnsOnlyRequestedFields` | Oprettelse og feltvalg |
| `Profiles_ReturnsCreatedProfile` | Listen indeholder den oprettede profil |
| `ProfileById_UnknownId_ReturnsNull` | `null` ved ukendt id |
| `CreateProfile_EmptyName_ReturnsGraphQLError` | Koden `DISPLAYNAME_REQUIRED` |
| `UpdateAndDelete_Profile_Works` | Ret og slet |

Testene bruger `WebApplicationFactory<Program>`, sætter selv test-JWT-indstillinger og **kræver ikke RabbitMQ**, fordi GraphQL kun bruger `IProfileService`, og messaging starter i baggrunden. De kalder servicen direkte og tester derfor ikke gatewayens authorization. De ligger i xUnit-collectionen `Profile host` sammen med integrationstesten. 30-11-2026 bestod alle 14 tests i projektet (`$LASTEXITCODE` 0), med RabbitMQ kørende. Kørslen uden RabbitMQ er ikke gentaget denne dag.

## 6. Kendte begrænsninger / ikke verificeret

- Ingen authorization i GraphQL-laget.
- Ingen egne grænser for query-dybde eller cost og ingen rate limiting i koden. HotChocolates standardgrænser er ikke undersøgt.
- Ingen pagination: `profiles` returnerer alle profiler.
- Introspection var afvist i containeren. Adfærden i `Development` er ikke testet.
- Data ligger i hukommelsen og forsvinder ved genstart (F3).

## 7. Relaterede filer

- `apps/Profile-Microservice/src/GraphQL/ProfileQuery.cs`, `ProfileMutation.cs`
- `apps/Profile-Microservice/src/Program.cs`, `Mappings/ProfileMapper.cs`, `src.csproj`
- `Shared/Bizcord.Shared/Models/ProfileDto.cs`
- `apps/Profile-Microservice/tests/GraphQLTests.cs`
- `apps/Gateway/src/ocelot.json`
