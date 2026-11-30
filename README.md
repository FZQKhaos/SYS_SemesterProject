# Bizcord: User Profiles

Semesterprojekt i System Integration (E2026, EASV). Bizcord er en Discord-lignende platform, og vores bounded context er **User Profiles**. Løsningen er bygget i .NET 10 og består af en Ocelot-gateway, en Auth-Service, Profile-mikroservicen (REST, GraphQL og en Rebus-saga), en stub for de andre contexts samt RabbitMQ, Vault og logging med Fluentd, Elasticsearch og Kibana.

## Arkitektur

```mermaid
flowchart LR
    C["Klient"] -->|"POST /connect/token :8100"| A["Auth-Service"]
    C -->|"HTTP + Bearer token :8000"| G["Gateway (Ocelot)"]
    G -->|"HTTP"| P["Profile-Microservice<br/>REST, GraphQL, BanSaga"]
    P -->|"læser secret ved opstart"| V["Vault"]
    P <-->|"AMQP: EasyNetQ og Rebus"| R[("RabbitMQ")]
    R <-->|"AMQP"| S["Servers-Stub<br/>(ikke i compose)"]
    P -.->|"stdout via Docker-logfil"| F["Fluentd sidecar"]
    F --> E[("Elasticsearch")]
    E --> K["Kibana"]
```

## Quick start

Kræver Docker Desktop, .NET 10 SDK og PowerShell. Kør fra repo-roden.

1. Opret en `.env`-fil med de fire variabler, der er beskrevet i [docs/README.md](docs/README.md#variabler-i-env).
2. Start Vault, og sæt den op første gang (eller lås den op) efter [docs/vault-setup.md](docs/vault-setup.md):
   ```powershell
   docker compose up -d vault
   ```
3. Start resten:
   ```powershell
   docker compose up --build -d
   docker compose ps
   ```
4. Skal du bruge `ban`, så start stubben i et separat vindue, **før** første `ban`. Den opretter køen `servers-stub` ([hvorfor](docs/saga-task02.md#kendte-begrænsninger--ikke-verificeret)):
   ```powershell
   dotnet run --project apps/Servers-Stub/src/ServersStub.csproj
   ```

Gatewayen svarer på `http://localhost:8000`. Alle ruter kræver et token.

## Dokumentation

Start i [docs/README.md](docs/README.md). Her findes oversigt, designvalg og trin til at køre og verificere hver delopgave.
