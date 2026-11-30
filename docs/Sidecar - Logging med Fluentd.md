---
tags: [system-integration, sidecar, fluentd, logging, docker-compose, uge-47]
kilde: Opgavetekst "Implement a Sidecar for Logging" + docs.fluentd.org (container-deployment/docker-compose)
---

# Sidecar: logging med Fluentd (Bizcord / Profile)

## TL;DR

En **sidecar** er en ekstra container, der kører **ved siden af** en service og tager sig af en tværgående opgave (her: at sende logs videre), så servicen selv kun skal **skrive til stdout**. Profile har ingen kode, der kender Fluentd. Vi kan skifte logging-løsning uden at ændre C#.

```mermaid
flowchart LR
    P["Profile-container<br/>ILogger til stdout som JSON"] -->|"Docker json-file driver"| F[("Docker-logfil pr. container")]
    F -->|"tail (read-only mount)"| S["Fluentd sidecar<br/>grep: attrs.logsource = profile<br/>parser: udpak JSON"]
    S --> O["Fluentds stdout"]
    S --> E[("Elasticsearch")]
    E --> K["Kibana"]
```

## 1. Hvorfor sidecar?

| Uden sidecar | Med sidecar |
|---|---|
| Servicen skal kende log-systemet (bibliotek, adresse, retry, buffering) | Servicen skriver kun til stdout |
| Skift af log-system = ændring i hver service + nyt deploy | Skift af log-system = ændring i Fluentds konfiguration |
| Logikken til at sende logs gentages i alle services og sprog | Opsætningen kan genbruges til flere services |

Det er **separation of concerns**: forretningslogik i servicen, drift (log shipping) i sidecaren.

**Ulemper og trade-offs**

- Ekstra containere at drifte og overvåge (Fluentd, Elasticsearch, Kibana).
- Større ressourceforbrug. Elasticsearch er sat til 512 MB heap.
- Vores løsning **efterligner** en sidecar: der er én Fluentd-container, som læser Dockers logfiler på hosten og filtrerer på en label. I Kubernetes ville sidecaren ligge i samme pod og dele en volume med servicen.

## 2. Opsætningen

### Profile i `docker-compose.yml`

```yaml
  profilemicroservice:
    labels:
      logsource: profile
    logging:
      driver: "json-file"
      options:
        labels: "logsource"
    environment:
      Logging__Console__FormatterName: json
```

- `json-file` gemmer containerens stdout i en fil.
- `labels: "logsource"` skriver labelen ind i hver loglinje i feltet `attrs`.
- `Logging__Console__FormatterName: json` får ASP.NET Core til at logge én JSON-linje pr. besked. Det kræver ingen kodeændring.
- Profile har **ikke** `depends_on` på `fluentd`.

### `fluentd` i `docker-compose.yml`

| Indstilling | Værdi | Hvorfor |
|---|---|---|
| `build` | `./fluentd` | Eget image med Elasticsearch-plugin |
| `user` | `root` | Dockers logmappe kan kun læses af root |
| `depends_on` | `elasticsearch` (`service_healthy`) | Elasticsearch skal være klar |
| volumes | `fluent.conf` og `/var/lib/docker/containers` (begge read-only) | Konfiguration og logfiler |
| `logging.driver` | `local` | Fluentds egen stdout havner ikke i en json-fil, som den selv læser |
| ports | `24224` TCP og UDP | Publiceret, men `fluent.conf` har ingen `forward`-source, så porten bruges ikke |

### Imaget (`fluentd/Dockerfile`)

Bygger på `fluent/fluentd:v1.17-1` og installerer `elasticsearch` 8.15.0 og `fluent-plugin-elasticsearch`. Gem'en `elasticsearch` er låst til version 8, fordi version 9 ifølge kommentaren i Dockerfile sender en header, som Elasticsearch 8 afviser. Plugin'ets version er ikke låst (6.0.0 i det kørende image 30-11-2026).

### `fluentd/fluent.conf`

| Blok | Indhold | Virkning |
|---|---|---|
| `<source> @type tail` | `/fluentd/log/containers/*/*.log`, `tag docker.*`, `read_from_head true`, `pos_file` | Følger alle containeres logfiler og husker positionen. |
| `<parse> @type json` | `time_key time` | Hver linje fra Docker er JSON med `log`, `stream`, `attrs` og `time`. |
| `<filter docker.**> grep` | `$.attrs.logsource` matcher `^profile$` | Kun Profiles logs fortsætter. |
| `<filter docker.**> parser` | `key_name log`, `reserve_data true`, JSON | Udpakker Profiles JSON til felter som `LogLevel`, `Category`, `Message`, `EventId` og `State`. |
| `<match **> @type copy` | `stdout` og `elasticsearch` | Hver record sendes begge steder. |

Elasticsearch-outputtet bruger `logstash_format` med prefix `bizcord-logs` (ét indeks pr. dag), `reconnect_on_error`, `reload_on_failure` og `flush_interval 5s`.

### Centralt logsystem (EFK)

Elasticsearch 8.15.3 kører som `single-node` på `127.0.0.1:9200` med volumen `es-data`. Kibana 8.15.3 kører på `127.0.0.1:5601`. Sikkerheden er slået fra (`xpack.security.enabled: "false"`), så opsætningen er **kun til udvikling**.

## 3. Designvalg

| Valg | Kontekst | Beslutning | Overvejede alternativer | Konsekvenser og trade-offs |
|---|---|---|---|---|
| `tail` af json-filer | Servicen må ikke afhænge af log-systemet. | Fluentd henter selv fra filerne. | Dockers `fluentd` logging-driver, logging-bibliotek i C#. | Profile kører uden Fluentd. Kræver root og adgang til hostens logmappe. |
| Label og `grep` | Kun Profiles logs skal samles. | Filtrér på `attrs.logsource`. | Filtrér på container-id eller sende alt. | Stabilt, når containeren genskabes. Gælder kun records med tag `docker.**`. |
| JSON-formatter | Fritekst er svær at søge i. | JSON til stdout og parser-filter. | Regex-parsing. | Strukturerede felter. Linjer, der ikke er JSON, fejler i parseren. |
| Driver `local` for Fluentd | Risiko for en logløkke. | Fluentds egne logs gemmes ikke som json-fil. | Kun at stole på `grep`-filteret. | To lag beskyttelse mod løkken. |
| Elasticsearch plus `stdout` | Logs skal kunne søges og fejlsøges. | `@type copy`. | Kun `stdout`, en hostet logtjeneste. | Let at fejlsøge. Alt skrives to gange. |

### Alternativ: Dockers `fluentd` logging-driver

I Fluentd-artiklen bruger servicen `logging: driver: "fluentd"`, så Docker selv sender logs til port 24224 (input `@type forward`).

| | `tail` af json-filer (vores) | `fluentd` logging-driver |
|---|---|---|
| Hvem sender | Fluentd henter fra filer | Docker sender til Fluentd |
| Krav | Adgang til hostens Docker-logmappe (root) | Fluentd skal kunne nås, når servicen starter (medmindre driveren er sat til asynkron forbindelse) |
| Kobling | Servicen og dens compose-konfiguration kender ikke Fluentds adresse | Compose peger på Fluentds adresse |

## Sådan kører du det

```powershell
docker compose up --build -d
docker compose ps elasticsearch fluentd kibana
```

Profile kræver, at Vault er sat op og låst op ([vault-setup.md](vault-setup.md)).

## Sådan verificerer du det

De fulde trin, også for Kibana, står i [testing-guide.md, afsnit 5.7](testing-guide.md#57-logging-med-fluentd-uge-47-task-1). Kort:

```powershell
docker compose logs profilemicroservice --tail 5
docker compose logs fluentd --tail 20
curl.exe -s "http://localhost:9200/_cat/indices/bizcord-logs-*?v"
curl.exe -s "http://localhost:9200/bizcord-logs-*/_count"
curl.exe -s "http://localhost:9200/bizcord-logs-*/_count?q=attrs.logsource:profile"
```

Forventet: JSON-linjer fra Profile, indekser med navnet `bizcord-logs-<dato>` og et antal over 0. De to antal er **ikke** ens, se begrænsningerne.

Målt 30-11-2026 på de eksisterende lokale indekser: der var dokumenter fra tre dage. En stikprøve af et Profile-dokument indeholdt felterne `LogLevel`, `Category`, `Message`, `EventId`, `State`, `stream`, `attrs` og `@timestamp`.

## Kendte begrænsninger / ikke verificeret

- **`fluent.*`-events filtreres ikke.** `grep`-filteret gælder kun `docker.**`, men `<match **>` fanger også Fluentds egne events. Dem finder man derfor i `bizcord-logs-*`. Ved en måling 30-11-2026 havde 266 ud af 1128 dokumenter ikke `attrs.logsource:profile`. Stikprøven viste Fluentds egne meddelelser. Et senere antal af dokumenter uden feltet `attrs.logsource` var 267. En løsning er at kassere `fluent.**` i et eget `<match>` før `<match **>`.
- **Stack traces bliver ikke til rigtige logposter.** Ubehandlede exceptions skrives som ren tekst over flere linjer. Parser-filteret afviser dem med `pattern not matched`, og Fluentd udsender `fluent.warn`-events med den afviste linje. I Fluentds log blev der talt 464 sådanne advarsler. De er derfor ikke søgbare på `LogLevel` eller `Category`. Der er ingen multiline-parsing og ingen `@ERROR`-label.
- `pos_file` ligger i `/fluentd/log/`, som ikke er en volume. Genskabes containeren, forventes filerne at blive læst forfra (`read_from_head true`), så der kommer dubletter. Det er ikke testet.
- Bufferen er ikke konfigureret som file buffer. Adfærden ved længere udfald af Elasticsearch er ikke testet.
- Ingen retention-politik for indekserne.
- Stien `/var/lib/docker/containers` forudsætter, at Docker gemmer logs der (Linux eller Docker Desktops Linux-VM).
- At Profile virker, mens Fluentd er stoppet, er beskrevet i test-guiden, men ikke gentaget 30-11-2026.

## Eksamens-checkliste

- [ ] Hvad er en sidecar, og hvilket problem løser den?
- [ ] Hvilke fordele og ulemper har den (ekstra container, ressourcer)?
- [ ] Hvorfor skriver servicen kun til stdout?
- [ ] Hvad gør `source`, `filter` og `match` i Fluentd?
- [ ] Hvorfor skal Fluentd køre som root, og hvordan undgår vi logløkken?
- [ ] Forskellen på `tail` af logfiler og Dockers `fluentd`-driver
- [ ] Hvad er EFK, og hvorfor er Elasticsearch bedre end en konsol til logs?

## Relaterede filer

- `fluentd/Dockerfile`, `fluentd/fluent.conf`, `docker-compose.yml`
