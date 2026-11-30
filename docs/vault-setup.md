# Runbook: opsætning af Vault (uge 45)

## 1. Formål og afgrænsning

Runbooken viser, hvordan Vault sættes op, så Profile kan hente sit RabbitMQ-password. Den dækker første opsætning, daglig unseal, verifikation og geninitialisering. Den er kun til lokal udvikling: Vault kører uden TLS. Designet er beskrevet i [security-east-west-vault.md](security-east-west-vault.md).

## 2. Krav-dækning

| Krav | Hvor og hvordan det er opfyldt |
|---|---|
| Vault kører med persistent storage | `docker-compose.yml` (service `vault`, volumen `vault-data`) og `apps/Vault/config.hcl`. |
| Secret til Profile | KV v2, mount `secret`, sti `bizcord/profile`, nøgle `RabbitMqPassword`. |
| Egen identitet med begrænset adgang | userpass-bruger `profile-svc` med policyen `profile-read`. |

## 3. Design

| Indstilling | Værdi | Kilde |
|---|---|---|
| Image | `hashicorp/vault:1.21.0`, kommando `server` | `docker-compose.yml` |
| Storage | `file` i `/vault/file` (volumen `vault-data`) | `config.hcl` |
| Listener | TCP `0.0.0.0:8200`, `tls_disable = 1` | `config.hcl` |
| Øvrigt | `disable_mlock = true`, `ui = true`, `api_addr = "http://vault:8200"` | `config.hcl` |
| Port på hosten | `127.0.0.1:8200` | `docker-compose.yml` |
| CLI i containeren | `VAULT_ADDR=http://127.0.0.1:8200` | `docker-compose.yml` |

```mermaid
stateDiagram-v2
    [*] --> Uinitialiseret
    Uinitialiseret --> Forseglet: operator init (én gang)
    Forseglet --> Oplaast: operator unseal indtil threshold
    Oplaast --> Forseglet: genstart af containeren
```

Designvalgene står i [security-east-west-vault.md](security-east-west-vault.md#designvalg).

### Håndtering af hemmeligheder

- Output fra `operator init` (unseal-nøgler og root token) vises kun én gang. Gem det i en password manager.
- Init-output og `.env` må **aldrig** committes, indsættes i dokumenter eller sendes i chat.
- Indtast hemmeligheder ved en prompt, ikke som argument i en kommando, så de ikke havner i shell-historikken.
- Brug kun root token til opsætning. Profile bruger altid `profile-svc`.

## 4. Sådan kører du det

Alle kommandoer køres fra repo-roden. Værdier i `<...>` er placeholders.

### 4.1 Forbered `.env`

Vælg et stærkt password til `profile-svc`, og opret `.env` med alle fire variabler ([README](README.md#variabler-i-env)). Linjen til Vault har formen:

```text
PROFILE_SVC_VAULT_PASSWORD=<PROFILE_SVC_PASSWORD>
```

Compose kan ikke starte nogen service, før alle fire variabler findes.

### 4.2 Start Vault

```powershell
docker compose up -d vault
docker compose exec vault vault status
```

Ved første opsætning viser status `Initialized false` og `Sealed true`.

### 4.3 Initialisér (kun første gang)

```powershell
docker compose exec vault vault operator init -key-shares=<KEY_SHARES> -key-threshold=<KEY_THRESHOLD>
```

`<KEY_SHARES>` er antallet af unseal-nøgler, og `<KEY_THRESHOLD>` er antallet, der skal til for at låse op. Gem `<UNSEAL_KEY_1>`, `<UNSEAL_KEY_2>` osv. og `<ROOT_TOKEN>` i password manageren. Kør **ikke** kommandoen på en Vault, der allerede er initialiseret.

### 4.4 Unseal

Kør kommandoen `<KEY_THRESHOLD>` gange med hver sin nøgle. Nøglen indtastes ved prompten og vises ikke.

```powershell
docker compose exec vault vault operator unseal
```

Fortsæt, til `docker compose exec vault vault status` viser `Sealed false`. Det skal gentages efter hver genstart af Vault.

### 4.5 Log ind og aktivér engines

Åbn en shell i containeren. Resten af afsnit 4.5-4.8 køres inde i den.

```powershell
docker compose exec vault sh
```

```sh
vault login                              # indtast <ROOT_TOKEN> ved prompten
vault secrets enable -path=secret kv-v2
vault auth enable userpass
```

Fejlen `path is already in use` betyder, at trinnet allerede er udført. Tjek med `vault secrets list` og `vault auth list`.

### 4.6 Opret policyen `profile-read`

Policyen ligger ikke i repoet. Nedenstående er formuleret ud fra koden, som kun læser `secret/bizcord/profile` med KV v2 (HTTP-stien indeholder derfor `data/`).

```hcl
path "secret/data/bizcord/profile" {
  capabilities = ["read"]
}
```

```sh
vault policy write profile-read - <<'EOF'
path "secret/data/bizcord/profile" {
  capabilities = ["read"]
}
EOF
vault policy read profile-read
```

### 4.7 Opret brugeren `profile-svc`

`password=-` får CLI'en til at læse værdien fra stdin. `<PROFILE_SVC_PASSWORD>` skal være den samme som i `.env`.

```sh
read -rs PW        # indtast <PROFILE_SVC_PASSWORD>, tryk Enter
printf '%s' "$PW" | vault write auth/userpass/users/profile-svc token_policies=profile-read password=-
unset PW
```

### 4.8 Skriv hemmeligheden

`<RABBITMQ_PASSWORD>` skal være lig med `RABBITMQ_DEFAULT_PASS` for servicen `rabbitmq` i `docker-compose.yml`. Ellers kan Profile ikke logge ind på RabbitMQ.

```sh
read -rs PW        # indtast <RABBITMQ_PASSWORD>, tryk Enter
printf '%s' "$PW" | vault kv put -mount=secret bizcord/profile RabbitMqPassword=-
unset PW
rm -f ~/.vault-token   # fjern root token fra containeren
exit
```

### 4.9 Start systemet

```powershell
docker compose up --build -d
```

Compose giver Profile disse miljøvariabler:

| Variabel | Kilde |
|---|---|
| `Vault__Address` | `http://vault:8200` (fast i compose) |
| `Vault__Username` | `profile-svc` (fast i compose) |
| `Vault__Password` | `${PROFILE_SVC_VAULT_PASSWORD}` fra `.env` |

### Geninitialisering af Vault

Brug dette, hvis unseal-nøgler eller root token er tabt eller kan være lækket. **Alt indhold i Vault slettes.**

```powershell
docker compose stop profilemicroservice vault
docker compose rm -f vault
docker volume ls --filter name=vault-data              # find det fulde navn
docker volume rm <COMPOSE_PROJECT>_vault-data
```

Vælg derefter et **nyt** password til `profile-svc`, opdatér `PROFILE_SVC_VAULT_PASSWORD` i `.env`, og gentag afsnit 4.2-4.8. Genskab Profile, så den får det nye password:

```powershell
docker compose up -d --force-recreate profilemicroservice
```

Brug ikke `docker compose down -v`: det sletter også Elasticsearch-data (`es-data`).

## 5. Sådan verificerer du det

**1. Status**

```powershell
docker compose exec vault vault status
curl.exe -s http://localhost:8200/v1/sys/seal-status
```

Forventet: `Initialized true`, `Sealed false` og `"sealed":false`.

**2. Login som `profile-svc` og læsning af secret** (viser ikke værdien):

```powershell
docker compose exec vault sh
```

```sh
export VAULT_TOKEN=$(vault login -method=userpass -token-only -no-store username=profile-svc)
vault token lookup -format=json | grep -A3 '"policies"'
vault kv get -mount=secret bizcord/profile > /dev/null && echo "read ok"
vault kv get -mount=secret bizcord/andet
unset VAULT_TOKEN
exit
```

Skriv passwordet ved prompten. Forventet: policylisten indeholder `profile-read`, derefter `read ok`, og den sidste læsning afvises med `permission denied`.

**3. Profile**

```powershell
docker compose ps profilemicroservice
docker compose logs profilemicroservice --tail 50
```

Forventet: containeren er `Up`, loggen indeholder `Rebus saga bus started.`, og ingen linje indeholder `Could not read`.

HTTP-baserede tests af policyen står i [testing-guide.md, afsnit 5.5](testing-guide.md#55-vault-uge-45-task-2).

| Symptom i loggen | Sandsynlig årsag |
|---|---|
| `Could not read 'bizcord/profile' from Vault ...` | Vault er forseglet eller nede, passwordet er forkert, policyen mangler, eller secret findes ikke. |
| `Vault secret is missing the key 'RabbitMqPassword'.` | Nøglen er stavet forkert eller tom. |
| Gentagne `RabbitMQ is not ready for the Rebus saga bus.`, mens RabbitMQ kører | Passwordet i Vault passer ikke til RabbitMQ. |

## 6. Kendte begrænsninger / ikke verificeret

- **Runbookens kommandoer er ikke kørt igennem fra bunden.** De er skrevet til Vault CLI og holdt op mod `config.hcl`, compose og koden. Vi har ikke kørt `operator init` i forbindelse med dokumentationen.
- 30-11-2026 blev kun seal-status aflæst på den eksisterende lokale Vault. Den var initialiseret og låst op (version 1.21.0).
- Ingen TLS, ingen auto-unseal, ingen audit log og kun én node.

## 7. Relaterede filer

- `apps/Vault/config.hcl`, `docker-compose.yml`
- `apps/Profile-Microservice/src/Program.cs`, `VaultSettings.cs`, `SecretSettings.cs`
