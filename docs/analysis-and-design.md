# Analyse og design: Profile-mikroservicen (Bizcord)

## 1. Domæne og context

Bizcord er en Discord-lignende platform til realtidskommunikation (kun backend). Det samlede scope er realtidskommunikation, kanaler, brugerprofiler og engagement. Hvert team ejer én bounded context. **Vores bounded context er User Profiles.** Se `diagrams/Bizcord microservices DDD.drawio` for den overordnede opdeling (Servers, Profiles, Messaging).

## 2. Ansvar

Profile-mikroservicen ejer brugerprofiler og, i det overordnede design, deres venneliste: oprettelse, læsning, opdatering og sletning af profiler samt simple aktivitetsdata. Den ejer også, om en profil er bannet.

Vennelisten er endnu ikke en funktion: entiteten `Friend` og feltet `Profile.Friends` findes, men ingen endpoints eller GraphQL-felter bruger dem.

I det overordnede design står Messaging for kommunikation mellem profiler. Messaging ejer og håndterer ikke profiler, men får kun de nødvendige oplysninger fra Profile.

Servers bruger Messaging til, at flere personer kan skrive sammen på en server, og får profiloplysninger fra Profile på samme måde som Messaging. Servers ved, hvilke bruger-id'er der er på en server, og styrer alt i en server.

Messaging og Servers implementeres ikke i dette repo. De er repræsenteret af kontrakter i `Shared` og af stubben `apps/Servers-Stub`.

## 3. Data ownership

Dette er en tidlig, grov og minimal udgave af datamodellen, som kan ændre sig.

### Profiles (implementeret i hukommelsen)

| Data | Ejer | Noter |
|---|---|---|
| Profile (`Id`, `DisplayName`, `CreatedAt`, `LastMessageAt`, `IsBanned`, `BannedAt`, `Friends`) | Profiles | Single source of truth. `ProfileDto` udstiller `id`, `createdAt`, `displayName` og `isBanned`. |
| Friend (`Id`, `DisplayName`, `CreatedAt`) | Profiles | Egen entitet for at undgå rekursive data. Ikke i brug endnu. |

Data ligger i en `ConcurrentDictionary` i `ProfileService` og går tabt ved genstart. Der er ingen database.

### Messaging (design, ikke implementeret her)

| Data | Ejer | Noter |
|---|---|---|
| Message (`id`, `SenderID`, `ChatID`, `MessageBody`, `CreatedAt`) | Messaging | En besked i en chat |
| Chat (`id`, `CreatedByID`, `RecipientID`, `ServerID`) | Messaging | Enten en privat samtale eller en serversamtale (SQL CHECK constraint) |

### Servers (design, ikke implementeret her)

| Data | Ejer | Noter |
|---|---|---|
| Server (`id`, `CreatedAt`) | Servers | Grundlæggende oplysninger om servere |
| Voicechat (`id`, `serverId`, `Name`) | Servers | Serverens egen kopi af en voicechat |
| Textchat (`id`, `serverId`, `Name`) | Servers | Serverens egen kopi af en textchat |
| ServerUsers (`id`, `serverId`, `UserId`) | Servers | Serverens brugere |

## 4. Grænser

- Målet er **loose coupling og high cohesion**: mikroservices deler så lidt information som muligt.
- Ingen mikroservice læser en anden mikroservices data. Adgang sker gennem API eller beskeder.
- Profile kender ikke de andre services' data eller API'er, men den kender message-kontrakter fra deres domæner: den modtager `MessagePostedEvent`.
- Ban-sagaen giver en bevidst undtagelse: Profile sender commands (`SuspendMembership`, `TerminateCall`) til queue `servers-stub` ([begrundelse](saga-task02.md#4-designvalg)).

## 5. Interaktioner

```mermaid
flowchart LR
    C["Klient"] -->|"REST og GraphQL"| G["Gateway"]
    G --> P["Profiles"]
    M["Messaging (ikke i repoet)"] -.->|MessagePostedEvent| P
    P -.->|ProfileActivityUpdatedEvent| Q[("RabbitMQ")]
    P <-.->|"ban-saga og unban"| S["Servers-Stub"]
```

| Retning | Stil | Hvad | Hvorfor |
|---|---|---|---|
| Klient til Profile via gatewayen | Sync (REST og GraphQL) | `/api/profiles`, `/api/bans`, `/internal/profiles`, `/graphql` | Klienten skal have svar med det samme |
| Mellem mikroservices, sync | REST | Ingen i koden i dag. Auth-Service kaldes af klienten, ikke af Profile. | Bruges så lidt som muligt, fordi det øger koblingen |
| Mellem mikroservices, async | Publish/subscribe (EasyNetQ via `IMessageClient`) | `MessagePostedEvent`, `ProfileActivityUpdatedEvent`, `UserUnbannedEvent`, `MembershipReactivatedEvent` | Events, der ikke skal håndteres med det samme |
| Ban-forløbet, async | Rebus: commands og events | Se [saga-task02.md](saga-task02.md#2-beskeder) | Orchestrated saga |
| Profile til Vault (infrastruktur) | Sync | Secret ved opstart | Se [security-east-west-vault.md](security-east-west-vault.md) |

## 6. Videre læsning

| Emne | Dokument |
|---|---|
| Oversigt og ordliste | [README.md](README.md) |
| Gateway, routing og authorization | [gateway-routing-authorization.md](gateway-routing-authorization.md) |
| Fejlpunkter og reliability | [reliability.md](reliability.md) |
| East/West og Vault | [security-east-west-vault.md](security-east-west-vault.md), [vault-setup.md](vault-setup.md) |
| Saga | [saga-ban-user.md](saga-ban-user.md), [saga-task02.md](saga-task02.md) |
| Logging | [Sidecar - Logging med Fluentd](Sidecar%20-%20Logging%20med%20Fluentd.md) |
| GraphQL | [graphql.md](graphql.md) |
| Tests | [testing-guide.md](testing-guide.md) |
