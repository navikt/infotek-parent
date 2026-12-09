# Systemarkitektur for Infotek

## 1. Systemoversikt

Systemet består av **14 forvaltede apprepoer og verktøyrepoet `infotek-parent`**, fordelt på namespace infotek, infotrygd og historisk. De 14 apprepoene definerer 18 workloads. Dette er en samling selvstendige apper og noen konkrete integrasjonskjeder, ikke én sammenhengende tjenestekjede.

Analysen bygger på kildekode, API-controllere og -klienter, sikkerhetskonfigurasjon, Maven-/pnpm-manifester, Flyway-migrasjoner, schedulere, Dockerfiles, Nais-definisjoner og GitHub Actions i lokale arbeidskopier 9. desember 2026. Omfanget på 15 repoer er avklart med bestiller. [Repository-inventaret](repository-inventory.md) inneholder alle repoer, teknologi, innganger, kildebevis og lokal branch/HEAD.

Ingen produksjonskall, fetch/pull eller runtime-oppslag er gjort. Flere lokale branches avviker fra default branch eller har bortfalt upstream. Dokumentasjonen viser derfor **implementert og konfigurert arkitektur i dette kildesnapshottet**, ikke en attestasjon av produksjon. Enkelte discovery-resultater var innholdsbegrenset og er ikke rekonstruert.

### Bevisnivåer

| Nivå | Betydning |
|---|---|
| Implementert | Et faktisk controller-/klient-/repository-/producer-/consumer-kall finnes i kildekoden |
| Konfigurert | URL, scope, topic, konsument eller nettverkspolicy finnes; det beviser ikke at kall utføres |
| NEEDS VERIFICATION | Aktiv deployment, flagg, provider-godkjenning, ekstern implementasjon eller fysisk dataforbindelse er ikke kontrollert |

En implementert forbindelse kan samtidig kreve runtime-verifisering. Stiplede forbindelser i diagrammet brukes også for bygg/infrastruktur og eksplisitt betinget runtime. Et referansenummer `[E01]` peker til kildebevis i seksjon 12.

### Hovedflyter

1. **Databaseuttrekk og statistikk.** Nettleseren leser aggregater gjennom databaseuttrekk-BFF, som bruker OBO til backend og Oracle. Ved overføring sender frontend allerede viste rader til BFF. BFF sender dem med nytt OBO-token til statistikkens `POST /api/importutkast`. Statistikk sjekker rolle, preautorisert `azp`, identitet og payload og oppretter et eierbundet utkast. Brukeren åpner administrasjon med `importId`, kontrollerer tallene og lagrer separat. Ingen felles database eller direkte statistikk–Oracle-kobling er identifisert. Integrasjonen krever `statistikk.import.enabled=true`; prod-verdier setter dette, men faktisk drift er **NEEDS VERIFICATION**. [E01–E03, E07, E26]
2. **Brukeroppslag.** React/BFF i GCP kaller brukeroppslag-backend i FSS med OBO. Backend kontrollerer appgruppe og persontilgang, henter PDL-data, leser Infotrygd-saker fra Oracle og skriver audit. Dette er en annen API-kjede enn hentsaksliste; ingen forbindelse mellom disse to backendene er funnet. [E04, E06, E14, E15]
3. **Historisk import og innsyn.** De tre historiske appenes vedvarende jobber kaller Exodus med client_credentials. Exodus validerer tabelltilgang og leser Oracle. Batchene lagres i `tmp_import`, iterator/jobbsteg lagres, og egne domene-/oppslagstabeller fylles i appens PostgreSQL. Senere innsyn leser denne lokale datamodellen og bruker PDL/Tilgangsmaskin, samt EREG for regnskap. Polling av jobbkø er ikke det samme som å kjøre fullimport hvert 30. sekund. [E05–E07, E14–E16, E25]
4. **Gosys/sakslister.** Konfigurert konsument er `infotrygd-sak-rest-facade` i namespace isa. Hentsaksliste-backend leser Oracle og bruker PDL og tilgangskontroll. Bruker- og `api_gosys`-systemkall har forskjellige adgangsløp; systemrollen hopper over den samme personkontrollen. Den eksterne facade-koden er ikke analysert. [E06, E14, E15, E21]
5. **Genie.** Nettleseren bruker Genie-API-er for sak, brev, klage og utbetaling. Appen eier sin PostgreSQL, bruker separat pdfgen og eksterne dokument-/oppgavetjenester. Kabal-oversendelse er REST; Kabal-status og betalingsstatus konsumeres på Kafka. Betalinger og saksstatistikk produseres på egne topics. Ingen konsument i `infotek-statistikk` eller annet scoped repo er identifisert for Genie-statistikken. [E07–E17]
6. **Feed og overvåking.** Feed-proxy validerer STS inn og kaller eksterne API-er med sine egne Azure client_credentials. Replikeringsmonitoren leser Oracle-status og publiserer metrikker; den flytter ikke data. Portal, countdown og kontrollrammeverk har ikke identifiserte app-til-app-runtime-kall i dette omfanget. [E18, E23–E26]

## 2. Samlet arkitekturdiagram

Alle 15 repoer har R-ID og faktisk repo-navn. Ekstra noder merket «samme repo» er workloads/moduler, ikke nye repoer. `UIH` samler tre separate React-klienter visuelt; det er ingen felles frontend-tjeneste. En pil følger normalt kaller/produsent mot mottaker. Det historiske batch-returløpet er tegnet særskilt.

Diagrammet er også tilgjengelig som [standalone Mermaid](system-arkitektur.mmd). Databasene er gruppert som Oracle-kilder i FSS og seks app-eide PostgreSQL-databaser i GCP. [Databaseutsnittet i seksjon 6](#databaseutsnitt) viser bare datatilgang og import, uten øvrige integrasjoner.

```mermaid
flowchart LR
    %% Local source snapshot: 14 managed repositories + infotek-parent.
    %% Solid arrows: implemented calls/data access. Dotted: conditional/configured/infrastructure.
    %% Thick arrows: implemented Kafka production/consumption. E references: system-arkitektur.md.

    subgraph ACTORS["User / External Actors"]
        USER["Nav-ansatt"]
        DEV["Utvikler / CI"]
        GOSYS["Gosys via<br/>infotrygd-sak-rest-facade<br/>(ekstern, konfigurert)"]
        EF["familie-ef-sak<br/>(ekstern konsument)"]
        FEEDCALLER["STS-autorisert feed-konsument<br/>(ekstern)"]
        HELTCALLER["Helt-konsument<br/>NEEDS VERIFICATION"]
    end

    subgraph UI["Frontend / User Interfaces"]
        %% repository: infotekportalen
        R02["R02 infotekportalen<br/>Statisk lenkeportal + Node-server"]
        %% repository: infotrygd-the-final-countdown
        R05["R05 infotrygd-the-final-countdown<br/>Statisk React-app + Node-server"]
        UI01["React-kontrolloversikt<br/>(i R01)"]
        UI03["React-databaseuttrekk<br/>(i R03)"]
        UI04["React-statistikk<br/>(i R04)"]
        UI06["React-brukeroppslag<br/>(i R06)"]
        UIH["Tre separate React-klienter<br/>pensjon / regnskap / TU<br/>(i R11 / R12 / R13)"]
        UI14["React-Genie<br/>(i R14)"]
    end

    subgraph ENTRY["API Gateway / Entry Points"]
        WW["Wonderwall per app<br/>Entra-innlogging, ikke felles gateway"]
        %% repository: infotek-databaseuttrekk
        R03["R03 infotek-databaseuttrekk<br/>infotrygd-databaseuttrekk-frontend<br/>BFF i GCP"]
        %% repository: infotrygd-brukeroppslag
        R06["R06 infotrygd-brukeroppslag<br/>infotrygd-brukeroppslag-frontend<br/>BFF i GCP"]
        %% repository: historisk-exodus
        R10["R10 historisk-exodus<br/>Oracle-uttrekksgateway i FSS"]
        EXHELT["historisk-exodus-helt<br/>(samme R10-kode, eget schema/policy)"]
        %% repository: infotrygd-feed-proxy-v2
        R07["R07 infotrygd-feed-proxy-v2<br/>STS-inn / Azure client_credentials-ut"]
    end

    subgraph SERVICES["Backend Applications / Services"]
        %% repository: infotek-minimum-kontrollrammeverk
        R01["R01 infotek-minimum-kontrollrammeverk<br/>Kontroller / svar / rapporter"]
        DBBACK["infotrygd-databaseuttrekk-backend<br/>(samme R03)<br/>Prod FSS, dev GCP/mock"]
        %% repository: infotek-statistikk
        R04["R04 infotek-statistikk<br/>Månedstall / importutkast"]
        BRBACK["infotrygd-brukeroppslag-backend<br/>(samme R06), FSS"]
        %% repository: infotrygd-hentsaksliste
        R08["R08 infotrygd-hentsaksliste<br/>infotrygd-hentsaksliste-backend, FSS"]
        %% repository: historisk-pensjon
        R11["R11 historisk-pensjon<br/>Innsyn + import, GCP"]
        %% repository: historisk-regnskap
        R12["R12 historisk-regnskap<br/>Innsyn + import, GCP"]
        %% repository: historisk-tidsbegrenset-uforestonad
        R13["R13 historisk-tidsbegrenset-uforestonad<br/>TU / attføring / rehabilitering, GCP"]
        %% repository: genie
        R14["R14 genie<br/>Sak / brev / klage / utbetaling, GCP"]
        PDF["genie-pdfgen<br/>(samme R14), HTTP/PDF"]
    end

    subgraph LIBS["Shared Libraries / Common Components"]
        COMMON["R06 common<br/>Intern Maven-modul"]
        GLIBS["R14 libs + genie-api<br/>Interne Maven-biblioteker / OpenAPI-klient"]
        %% repository: infotek-parent
        R15["R15 infotek-parent<br/>Make / Python / repos.yaml<br/>Ikke runtime-applikasjon"]
        PACKAGES["GitHub Packages<br/>Maven parent / frontend-config<br/>Ingen scoped appforbruker funnet"]
    end

    subgraph BATCH["Batch Processing / Scheduled Jobs"]
        HJOBS["Tre separate jobbkøer i R11/R12/R13<br/>Vedvarende task-/iterator-tilstand<br/>Pollintervall 30 s"]
        CLEAN["Importutkast-opprydding i R04<br/>Hver time"]
        GJOB["Oppgavegjenoppretting i R14<br/>Cron 06:00 + ShedLock"]
        %% repository: infotrygd-replikering
        R09["R09 infotrygd-replikering<br/>Replikeringsmonitor, FSS<br/>Pollintervall 30 s; flytter ikke data"]
    end

    subgraph KAFKA["Messaging / Kafka"]
        PAY["infotek.utbetaling.v1"]
        STATUS["helved.status.v1"]
        KLAGE["klage.behandling-events.v1"]
        SAKSTAT["infotek.genie.statistikk.saksbehandling.v1<br/>Downstream-konsument ukjent"]
    end

    subgraph DATA["Databaser / dataeierskap"]
        subgraph SOURCES["Oracle-kilder i FSS"]
            ORACLE[("Oracle / Infotrygd<br/>Lesetilgang etter workload/schema<br/>Fysisk deling: NEEDS VERIFICATION")]
        end
        subgraph APPDB["App-eide PostgreSQL-databaser i GCP / Cloud SQL"]
            PG01[("infotek-minimum-kontrollrammeverk<br/>PostgreSQL 18 / schema kontroll<br/>Kontroller / perioder / svar / rapporter")]
            PG04[("infotek-statistikk<br/>PostgreSQL 18 / schema statistikk<br/>Månedstall / historikk / importutkast")]
            PG11[("historisk-pensjon<br/>PostgreSQL 14<br/>PS/PSH / tmp_import / jobber")]
            PG12[("historisk-regnskap<br/>PostgreSQL 15<br/>KP/UH / tmp_import / jobber")]
            PG13[("historisk-tidsbegrenset-uforestonad<br/>PostgreSQL 16<br/>T/AF/RR / tmp_import / jobber")]
            PG14[("genie<br/>PostgreSQL 18<br/>Saker / vedtak / betaling / brev / ShedLock")]
        end
    end

    subgraph EXTERNAL["External Systems"]
        ENTRA["Entra ID<br/>JWT / OBO / client_credentials"]
        STS["STS / JWT discovery<br/>for feed-innkall"]
        PDL["PDL<br/>GraphQL"]
        TM["Tilgangsmaskin<br/>REST personkontroll"]
        EREG["EREG<br/>REST organisasjoner"]
        DOCUMENT["Dokarkiv / Dokdist / SAF<br/>Journal / distribusjon / dokument"]
        TASKEMP["Oppgave / Entra Proxy<br/>Oppgaver / enheter / tema"]
        KABAL["Kabal<br/>REST oversendelse / Kafka-events"]
        HELVED["Helved (abetal / peisschtappern)<br/>Betalingskontrakt og status<br/>GRU/GRA blokkert i lokal kode"]
        FEEDAPIS["BAKS / FPSAK / sykepenger /<br/>yrkesskade / Inst2 / Oppgave"]
        VAULT["Vault<br/>Mountede Oracle-credentials"]
    end

    subgraph INFRA["Infrastructure / Deployment"]
        NAIS["Nais Applications<br/>infotek / infotrygd / historisk<br/>GCP + FSS; deploystatus ikke verifisert"]
        OBS["Prometheus / Grafana / logs<br/>Audit etter appkonfigurasjon"]
        CI["GitHub Actions + Docker-images<br/>Maven / pnpm / registries"]
    end

    USER -->|"HTTPS / navigasjon [E01]"| UI
    USER -->|"Innlogging [E26]"| WW
    WW -.->|"OIDC / sesjon [E26]"| ENTRA
    UI01 -->|"REST /api [E01]"| R01
    UI03 -->|"REST /api [E01]"| R03
    UI04 -->|"REST /api [E01]"| R04
    UI06 -->|"REST /api [E01]"| R06
    UIH -->|"REST /api [E01]"| R11
    UIH -->|"REST /api [E01]"| R12
    UIH -->|"REST /api [E01]"| R13
    UI14 -->|"REST / OpenAPI-klient [E01]"| R14

    R03 -->|"REST / OBO [E02]"| DBBACK
    R03 -.->|"REST POST /api/importutkast / OBO<br/>enabled=true; runtime NEEDS VERIFICATION [E03]"| R04
    R06 -->|"REST POST /api/innsyn/bruker / OBO [E04]"| BRBACK
    R11 -->|"REST /api/hentUttrekk, /api/tellRader<br/>client_credentials [E05]"| R10
    R12 -->|"REST / uttrekk / client_credentials [E05]"| R10
    R13 -->|"REST / uttrekk / client_credentials [E05]"| R10
    R10 -->|"Paginerte JSON-batcher [E05]"| HJOBS
    HJOBS -->|"tmp_import + domeneimport [E05]"| PG11
    HJOBS -->|"tmp_import + domeneimport [E05]"| PG12
    HJOBS -->|"tmp_import + domeneimport [E05]"| PG13

    R01 -->|"JPA/JDBC, eier [E07]"| PG01
    R04 -->|"JPA/JDBC, eier [E07]"| PG04
    R11 -->|"JDBC, eier [E07]"| PG11
    R12 -->|"JDBC, eier [E07]"| PG12
    R13 -->|"JDBC, eier [E07]"| PG13
    R14 -->|"JPA/JDBC, eier [E07]"| PG14
    DBBACK -->|"JDBC, leser prod [E06]"| ORACLE
    BRBACK -->|"JDBC, leser [E06]"| ORACLE
    R08 -->|"JDBC, leser [E06]"| ORACLE
    R09 -->|"SQL status / max(OPPDATERT) [E06]"| ORACLE
    R10 -->|"JDBC uttrekk [E06]"| ORACLE
    EXHELT -->|"JDBC, eget schema [E20]"| ORACLE

    R14 -->|"HTTP POST genpdf [E08]"| PDF
    R14 -->|"REST oversendelse v4 [E09]"| KABAL
    R14 ==>|"Kafka produce [E10]"| PAY
    PAY -.->|"Topic-ACL; ekstern implementasjon<br/>NEEDS VERIFICATION [E10]"| HELVED
    HELVED -.->|"Forventet ekstern statusprodusent<br/>NEEDS VERIFICATION [E11]"| STATUS
    STATUS ==>|"Kafka consume / fagsystem-filter [E11]"| R14
    KABAL -.->|"Forventet ekstern eventprodusent<br/>NEEDS VERIFICATION [E12]"| KLAGE
    KLAGE ==>|"Kafka consume / kildefilter [E12]"| R14
    R14 ==>|"Kafka produce [E13]"| SAKSTAT

    BRBACK -->|"GraphQL [E14]"| PDL
    R08 -->|"GraphQL [E14]"| PDL
    R11 -->|"GraphQL [E14]"| PDL
    R12 -->|"GraphQL [E14]"| PDL
    R13 -->|"GraphQL [E14]"| PDL
    R14 -->|"GraphQL [E14]"| PDL
    BRBACK -->|"REST / persontilgang [E15]"| TM
    R08 -->|"REST / brukerløp; systemunntak [E15]"| TM
    R11 -->|"REST / persontilgang [E15]"| TM
    R12 -->|"REST / persontilgang [E15]"| TM
    R13 -->|"REST / persontilgang [E15]"| TM
    R14 -->|"REST / persontilgang [E15]"| TM
    R12 -->|"REST [E16]"| EREG
    R14 -->|"REST [E16]"| EREG
    R14 -->|"REST + SAF GraphQL [E17]"| DOCUMENT
    R14 -->|"REST [E17]"| TASKEMP
    R09 -->|"Prometheus gauges [E18]"| OBS
    VAULT -.->|"Mount / JDBC-credentials [E06]"| DBBACK
    VAULT -.->|"Mount / JDBC-credentials [E06]"| BRBACK
    VAULT -.->|"Mount / JDBC-credentials [E06]"| R08
    VAULT -.->|"Mount / JDBC-credentials [E06]"| R09
    VAULT -.->|"Mount / JDBC-credentials [E06]"| R10
    VAULT -.->|"Mount / JDBC-credentials [E20]"| EXHELT

    HELTCALLER -.->|"Konfigurert konsument, runtime<br/>NEEDS VERIFICATION [E20]"| EXHELT
    GOSYS -.->|"REST POST /api/innsyn/saksliste<br/>Konfigurert konsument [E21]"| R08
    EF -.->|"REST /api/ensligForsoerger/harPensjonsdata<br/>Konfigurert konsument [E22]"| R11
    FEEDCALLER -->|"REST / STS JWT [E23]"| R07
    R07 -.->|"JWT discovery / validering [E23]"| STS
    R07 -->|"REST / egne Azure client_credentials [E24]"| FEEDAPIS
    R07 -.->|"client_credentials [E24]"| ENTRA
    R03 -.->|"OBO [E02/E03]"| ENTRA
    R06 -.->|"OBO [E04]"| ENTRA
    R11 -.->|"client_credentials til Exodus [E05]"| ENTRA
    R12 -.->|"client_credentials til Exodus [E05]"| ENTRA
    R13 -.->|"client_credentials til Exodus [E05]"| ENTRA

    HJOBS -.->|"In-process scheduler [E25]"| R11
    HJOBS -.->|"In-process scheduler [E25]"| R12
    HJOBS -.->|"In-process scheduler [E25]"| R13
    CLEAN -->|"Slett utløpte utkast [E25]"| PG04
    GJOB -->|"Oppgavearbeid / ShedLock [E25]"| R14
    R06 -.->|"Maven build, intern [E27]"| COMMON
    BRBACK -.->|"Maven build, intern [E27]"| COMMON
    R14 -.->|"Maven / generert TS-klient, intern [E27]"| GLIBS
    DEV -->|"CLI / workflows [E19]"| R15
    R15 -.->|"Publiserer byggkonfigurasjon [E19]"| PACKAGES
    R15 -.->|"Managed repo-verktøy, ikke runtime [E19]"| CI
    CI -.->|"Docker / Nais deploy [E28]"| NAIS
    NAIS -.->|"Hoster server-workloads [E28]"| SERVICES
    NAIS -.->|"Hoster gateway/BFF-workloads<br/>og app-sidecars [E28]"| ENTRY
    NAIS -.->|"Hoster statisk HTTP-server [E28]"| R02
    NAIS -.->|"Hoster statisk HTTP-server [E28]"| R05
    NAIS -.->|"Hoster Oracle-monitor [E28]"| R09
    NAIS -.->|"Plattformintegrasjoner [E18/E28]"| OBS

    subgraph LEGEND["Legend"]
        L1["Heltrukket: implementert kall / data"]
        L2["Stiplet: betinget, konfigurert,<br/>bygg eller infrastruktur (se etikett)"]
        L3["Tykk pil: Kafka produce/consume<br/>Ekstern provider verifiseres separat"]
        L4["Sylinder: datalager<br/>R-ID: faktisk repository"]
    end
    classDef critical fill:#fff2cc,stroke:#b45f06,stroke-width:3px
    classDef tooling fill:#eeeeee,stroke:#666666,stroke-dasharray:5 5
    classDef storage fill:#e7f0ff,stroke:#3765a8
    classDef verify fill:#fff0f0,stroke:#a53d3d,stroke-dasharray:5 5
    class R10,ENTRA critical
    class R15,PACKAGES,COMMON,GLIBS tooling
    class ORACLE,PG01,PG04,PG11,PG12,PG13,PG14 storage
    class HELTCALLER,SAKSTAT verify
```

## 3. Alle 15 repoer

| ID | Repository | Ansvar og avgrensning |
|---|---|---|
| R01 | infotek-minimum-kontrollrammeverk | Kontroller, perioder, svar og rapportsnapshots; egen dataeier |
| R02 | infotekportalen | Statisk lenkeportal; målappene eier sine API-er og innlogging |
| R03 | infotek-databaseuttrekk | Oracle-aggregater gjennom egen BFF/backend; betinget statistikk-import |
| R04 | infotek-statistikk | Månedstall, historikk og eierbundne importutkast |
| R05 | infotrygd-the-final-countdown | Nedtelling/tidslinje i nettleseren; ingen forretningsbackend |
| R06 | infotrygd-brukeroppslag | Person-/saksinnsyn via BFF, Oracle, PDL og persontilgang |
| R07 | infotrygd-feed-proxy-v2 | STS-beskyttet REST-proxy til eksterne Azure-beskyttede API-er |
| R08 | infotrygd-hentsaksliste | Oracle-sakslister for bruker- og systemkonsumenter |
| R09 | infotrygd-replikering | Oracle-lagmonitor; ikke replikering/datatransport |
| R10 | historisk-exodus | Oracle-uttrekksgateway; også egen helt-workload |
| R11 | historisk-pensjon | Historisk pensjonsinnsyn og egen Exodus-import |
| R12 | historisk-regnskap | Historisk regnskapsinnsyn/eksport og egen Exodus-import |
| R13 | historisk-tidsbegrenset-uforestonad | Historisk TU/AF/RR-innsyn og egen Exodus-import |
| R14 | genie | Sak, vedtak, brev, klage og betaling; interne libs og pdfgen |
| R15 | infotek-parent | Oversikt, repo-verktøy og publiserbar byggkonfigurasjon; ikke runtime |

Detaljert sekskolonne-inventar og beskrivelse av hvert repo finnes i [repository-inventory.md](repository-inventory.md). Søk i undersøkte Maven/package-manifester fant ingen deklarert cross-repo-forbruker av R15-pakkene. Interne `common`-/`libs`-moduler er ikke egne felles runtime-tjenester.

## 4. Repo-avhengighetsmatrise

Rad er avhengig/kaller, kolonne er provider. `R` er implementert runtime-kall, `D` er eksplisitt dataavhengighet fra uttrekkskontrakt, `B` er deklarert byggavhengighet, og `T` er utvikler-/repo-verktøy. `R*` krever importflagget. `.` betyr ingen identifisert forbindelse, ikke garantert fravær. Selvreferanser er `-`.

`T` i parent-raden betyr at Make/scripts kan operere på registrerte managed repoer når en utvikler kjører dem. Det er ikke et app-API, en kjøretidsavhengighet eller en Maven-arv. Delte plattformtjenester står separat under matrisen.

| Fra \ til | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 | R11 | R12 | R13 | R14 | R15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R01 | - | . | . | . | . | . | . | . | . | . | . | . | . | . | . |
| R02 | . | - | . | . | . | . | . | . | . | . | . | . | . | . | . |
| R03 | . | . | - | R* | . | . | . | . | . | . | . | . | . | . | . |
| R04 | . | . | . | - | . | . | . | . | . | . | . | . | . | . | . |
| R05 | . | . | . | . | - | . | . | . | . | . | . | . | . | . | . |
| R06 | . | . | . | . | . | - | . | . | . | . | . | . | . | . | . |
| R07 | . | . | . | . | . | . | - | . | . | . | . | . | . | . | . |
| R08 | . | . | . | . | . | . | . | - | . | . | . | . | . | . | . |
| R09 | . | . | . | . | . | . | . | . | - | . | . | . | . | . | . |
| R10 | . | . | . | . | . | . | . | . | . | - | . | . | . | . | . |
| R11 | . | . | . | . | . | . | . | . | . | R,D | - | . | . | . | . |
| R12 | . | . | . | . | . | . | . | . | . | R,D | . | - | . | . | . |
| R13 | . | . | . | . | . | . | . | . | . | R,D | . | . | - | . | . |
| R14 | . | . | . | . | . | . | . | . | . | . | . | . | . | - | . |
| R15 | T | T | T | T | T | T | T | T | T | T | T | T | T | T | - |

| Forbindelse | Kildebevis | Status |
|---|---|---|
| R03 → R04 | E03 | Implementert/betinget, prod-flagget konfigurert; runtime NEEDS VERIFICATION |
| R11/R12/R13 → R10 | E05 | Klienter, jobbkall, gateway og konsumentregler implementert; produksjonsgjennomføring ikke testet |
| R15 → registrerte managed repoer | E19 | Utviklerverktøy/metadata, ingen runtime-avhengighet |
| R06 backend/BFF → common | E27 | Intern Maven-byggavhengighet |
| R14 backend → libs; frontend → generert genie-api | E01/E27 | Interne byggavhengigheter |
| Scoped apper → parent-POM/frontend-config | E19 | Ingen deklarert B-avhengighet identifisert |

Felles Nais, Entra, Vault, PDL og Tilgangsmaskin er infrastruktur-/provider-avhengigheter, ikke repo-til-repo-kall. Oracle brukes av flere workloads, men fysisk DB-/schema-identitet er **NEEDS VERIFICATION**. Det er derfor ingen app-til-app-D-kant ut fra Oracle alene. Ingen delt PostgreSQL-tilgang mellom repoer er identifisert. Portalens nettleserlenker er ikke `R` i matrisen.

## 5. API-er, innganger og tilgang

| Provider | Viktige innganger | Klient / mekanisme | Bevis |
|---|---|---|---|
| Kontrollrammeverk | `/api/state`, `/api/controls/{id}`, `/api/periods/{periodId}/responses/{controlId}`, `/api/reports`, `/api/backup` | Egen React; autentiserte lesere, drift skriver, `If-Match` | E01/E26 |
| Databaseuttrekk-BFF | `/api/saker/statistikk`, `/api/lopende-saker/...`, `/api/statistikk-importer` | React → BFF; egne backend-klienter med OBO; sistnevnte er betinget import | E01–E03 |
| Statistikk | `/api/statistikk/...`, `/api/arbeidskategorier/historikk`, `/api/importutkast` | Egen UI og databaseuttrekk; import sjekker `azp`, rolle, tenant/oid og format | E03/E07/E26 |
| Brukeroppslag | `POST /api/innsyn/bruker` | Egen BFF med OBO; gruppe- og persontilgang | E04/E15 |
| Hentsaksliste | `POST /api/innsyn/saksliste` | Konfigurert facade/Gosys; særskilt systemrolle | E15/E21 |
| Exodus | `POST /api/hentUttrekk`, `POST /api/tellRader`; `/tables`-controller finnes også | Historiske importjobber, client_credentials og tabelltilgang | E05 |
| Historiske apper | Pensjon/TU `POST /api/data`; regnskap `POST /api/innsyn/personEllerOrganisasjon`; pensjon `POST /api/ensligForsoerger/harPensjonsdata` | Egen UI med bruker; pensjon også ekstern systemkonsument; separate drifts-/jobbruter | E05/E22/E26 |
| Genie | Sak, vedtak, brev, klage, oppgave og historikk under `/api`; OpenAPI-generert klient | Egen UI; rolle/tema/enhet/personkontroll | E01/E26 |
| Genie-pdfgen | `POST /api/v1/genpdf/genie/brev`, `/api/v1/genpdf/genie/notat`; HTML under `/api/v1/genhtml/genie/...` | Genie HTTP; inbound-policy avgrenser workload | E08 |
| Feed-proxy | Blant annet `GET /api/sykepenger/vedtaksfeed/v1/feed`, `GET /api/fpsak/foreldrepenger/v1/feed`, `POST /api/oppgave/v1/opprett` | STS-inn, egne Azure-tokens ut; utgående Oppgave-API har andre ruter | E23/E24 |
| Portal/countdown | Statisk HTTP og health-ruter | Nettleser; ingen forretnings-API-er identifisert | E01/E28 |

PDL og SAF er eksterne GraphQL-providere. Ingen egen GraphQL-server er identifisert i de 15 repoene. OpenAPI-generator i Genie bruker `/v3/api-docs`; det er ikke identifisert statiske `*openapi*.yaml`-spesifikasjoner i scoped repoer.

Wonderwall/Entra-innlogging erstatter ikke backend-autorisasjon. OBO bevarer brukerens kontekst mellom relevante BFF-er og backender. Historiske Exodus-jobber bruker maskinidentitet. Feed-proxy bruker ikke STS→Azure token exchange. Genie kontrollerer roller, tema, enhet og person; drift alene gir ikke generell saksadgang. Audit finnes i flere innsynsapper, men destinasjon og driftsstatus er ikke kontrollert for alle apps.

## 6. Databaser og dataeierskap

### Databaseutsnitt

Hver PostgreSQL-sylinder er appens eget lager, ikke en delt teamdatabase. Oracle-sylinderen samler eksterne kilder visuelt; den betyr ikke at alle Oracle-klientene bruker samme fysiske database eller schema. Ingen databaseforbindelse er lagt til for apper uten identifisert databasetilgang.

Pilene merket JDBC viser hvem som åpner forbindelsen. Pilene merket JSON viser uttrekksdata fra Exodus til importjobber i de historiske appene. Importjobbene tilhører hver sin app og skriver bare til appens eget PostgreSQL-lager. [E05–E07]

```mermaid
flowchart LR
    subgraph FSS["FSS / Oracle-klienter"]
        D_ORACLE[("Oracle-kilder / Infotrygd<br/>Schema etter workload<br/>Fysisk deling: NEEDS VERIFICATION")]
        D_EXODUS["historisk-exodus<br/>Tilgangskontrollert uttrekks-API"]
        D_HELT["historisk-exodus-helt<br/>Samme repo / eget schema og policy"]
        D_BACK["infotrygd-databaseuttrekk-backend"]
        D_BRUKER["infotrygd-brukeroppslag-backend"]
        D_SAK["infotrygd-hentsaksliste-backend"]
        D_MON["infotrygd-replikering<br/>Måler status, flytter ikke data"]
    end

    subgraph GCP["GCP / apper og egne Cloud SQL-databaser"]
        D_BFF["infotrygd-databaseuttrekk-frontend<br/>BFF, ingen egen database identifisert"]
        D_STAT["infotek-statistikk<br/>Utkast først, separat lagring av månedstall"]
        D_PG04[("infotek-statistikk<br/>PostgreSQL 18 / schema statistikk<br/>Månedstall / historikk / importutkast")]
        D_PENS["historisk-pensjon<br/>API + egne importjobber"]
        D_PG11[("historisk-pensjon<br/>PostgreSQL 14<br/>PS/PSH / tmp_import / jobbtilstand")]
        D_REGN["historisk-regnskap<br/>API + egne importjobber"]
        D_PG12[("historisk-regnskap<br/>PostgreSQL 15<br/>KP/UH / tmp_import / jobbtilstand")]
        D_TU["historisk-tidsbegrenset-uforestonad<br/>API + egne importjobber"]
        D_PG13[("historisk-tidsbegrenset-uforestonad<br/>PostgreSQL 16<br/>T/AF/RR / tmp_import / jobbtilstand")]
        D_KONT["infotek-minimum-kontrollrammeverk"]
        D_PG01[("infotek-minimum-kontrollrammeverk<br/>PostgreSQL 18 / schema kontroll<br/>Kontroller / perioder / svar / rapporter")]
        D_GENIE["genie"]
        D_PG14[("genie<br/>PostgreSQL 18<br/>Saker / vedtak / betaling / brev / ShedLock")]
    end

    D_BACK -->|"JDBC / les prod [E06]"| D_ORACLE
    D_BRUKER -->|"JDBC / les [E06]"| D_ORACLE
    D_SAK -->|"JDBC / les [E06]"| D_ORACLE
    D_MON -->|"JDBC / status og etterslep [E06]"| D_ORACLE
    D_EXODUS -->|"JDBC / uttrekk [E06]"| D_ORACLE
    D_HELT -->|"JDBC / eget schema [E20]"| D_ORACLE
    D_BFF -->|"REST / OBO [E02]"| D_BACK
    D_BFF -.->|"Aggregater / REST / OBO<br/>Flaggstyrt, runtime NEEDS VERIFICATION [E03]"| D_STAT
    D_STAT -->|"JPA/JDBC / les og skriv, eier [E07]"| D_PG04
    D_EXODUS -->|"JSON-batcher som REST-svar [E05]"| D_PENS
    D_EXODUS -->|"JSON-batcher som REST-svar [E05]"| D_REGN
    D_EXODUS -->|"JSON-batcher som REST-svar [E05]"| D_TU
    D_PENS -->|"JDBC / innsyn og import, eier [E05/E07]"| D_PG11
    D_REGN -->|"JDBC / innsyn og import, eier [E05/E07]"| D_PG12
    D_TU -->|"JDBC / innsyn og import, eier [E05/E07]"| D_PG13
    D_KONT -->|"JPA/JDBC / les og skriv, eier [E07]"| D_PG01
    D_GENIE -->|"JPA/JDBC / les og skriv, eier [E07]"| D_PG14

    classDef postgres fill:#e7f0ff,stroke:#3765a8,stroke-width:2px
    classDef source fill:#fff2cc,stroke:#b45f06,stroke-width:2px
    class D_PG01,D_PG04,D_PG11,D_PG12,D_PG13,D_PG14 postgres
    class D_ORACLE source
```

Uttrekk hentes med REST/client_credentials fra de tre historiske appene; JSON-pilene viser responsens dataretning, ikke at Exodus starter importen. Det er ingen direkte Oracle→PostgreSQL-replikering i denne kjeden. Databaseuttrekk-backend i FSS gjelder prod; dev bruker GCP/mock.

Portal, countdown, feed-proxy, pdfgen og parent-verktøy har ingen egen applikasjonsdatabase identifisert. Brukeroppslag-BFF bruker sin backend, ikke Oracle direkte. Ingen av de seks PostgreSQL-databasene er identifisert som direkte lest eller skrevet av et annet repo. [E02–E08, E23/E24]

### Databaser per eier

| Eier | Konfigurert lager | Datamodell / bruk | Andre repoers direkte tilgang |
|---|---|---|---|
| R01 | PostgreSQL 18; `kontroll` | Krav, perioder, svar, rapportsnapshots, revisjoner/legacy | Ingen identifisert |
| R04 | PostgreSQL 18; `statistikk` | Månedstall, historikk, årsstatistikk og importutkast | Ingen identifisert; R03 bruker API |
| R11 | PostgreSQL 14 | PS/PSH-pensjonsdata, `tmp_import`, vedvarende jobber | Ingen identifisert |
| R12 | PostgreSQL 15 | KP/UH-regnskapsdata, staging, vedvarende jobber | Ingen identifisert |
| R13 | PostgreSQL 16 | T/AF/RR-data, staging, vedvarende jobber | Ingen identifisert |
| R14 | PostgreSQL 18 | Sak, vedtak, betaling, brev, event/oppgave/notat og ShedLock | Ingen identifisert |
| Eksterne Oracle-kilder | Oracle; schema etter workload | R03/R06/R08 leser saker; R09 leser status; R10/Exodus-helt leser uttrekk | Fysisk felles DB og kildens dataeier NEEDS VERIFICATION |

Versjoner er fra Nais/JSON, ikke fra en aktiv database. Effektivt PostgreSQL-schema for R11/R12/R13/R14 er ikke endelig etablert; dette dokumentet antar ikke `public`. Oracle-schema `INFOTRYGD` er eksplisitt i R03-prodverdier. Andre Oracle-schemaer injiseres via miljø-/workload-konfigurasjon. Vault monterer tilgangsmateriale hos workloadene, ikke i en «felles appdatabase».

Historiske apps eier sine PostgreSQL-kopier, ikke Oracle-kildenes opphav. Exodus leverer JSON og iterator, ikke felles JDBC-tilgang til disse kopiene. Tilsvarende er et statistikkimportutkast en API-overføring av aggregater, ikke database-replikering. [E03, E05–E07, E20]

JSON backup/restore i R01, Excel-eksport i R04/R12 og PDF-/dokumentflyten i Genie er identifisert. Ingen filbasert pipeline mellom de 15 repoene er identifisert.

## 7. Kafka, hendelser og jobber

### Genie-topicene

| Topic | Scoped rolle | Ekstern side | Filter / kontrakt / bevis |
|---|---|---|---|
| `infotek.utbetaling.v1` | Genie produserer | Topic-ACL gir Helved-appene `abetal`/`peisschtappern` lesetilgang | Validerer betalingskontrakt; GRU/GRA stoppes. Ekstern behandling NEEDS VERIFICATION. E10 |
| `helved.status.v1` | Genie konsumerer | Forventet Helved-statusprodusent; ekstern kode ikke analysert | Gruppe `infotek.genie.utbetaling.status`, fagsystem-filter. E11 |
| `klage.behandling-events.v1` | Genie konsumerer | Forventet Kabal-eventprodusent; ekstern kode ikke analysert | Gruppe `infotek.genie.kabal.behandling-events-1`, kildefilter. E12 |
| `infotek.genie.statistikk.saksbehandling.v1` | Genie produserer | Ingen downstream-konsument funnet i scope | Egen saksstatistikk; retentionHours 720 i topic-definisjon. Ikke koblet til R04. E13 |

Nais-topicressursene heter henholdsvis `utbetaling.v1` og `genie.statistikk.saksbehandling.v1` i namespace infotek; fullstendige Kafka-navn har namespace-prefiks. Status-/klagetopicene eies eksternt. Lokal mockproduksjon/-konsum i `genie/mocks` er ikke bevis på ekstern produksjon.

Ingen annen inter-repo-Kafka-flyt er identifisert. Kafka/JPA-transaksjonsbruk i Genie er ikke bevis på atomisk commit på tvers av database og Kafka eller ende-til-ende exactly-once.

### In-process-jobber

| Repo | Jobb | Tidspunkt / tilstand |
|---|---|---|
| R11/R12/R13 | `JobSchedulerLoop`, Exodus-import og domeneimport | Konfigurert pollintervall 30 s; jobb-, retry-, timeout- og iterator-tilstand vedvarer |
| R04 | `ImportutkastOpprydding` | Én times initial delay og fixed delay; scheduling enablet i egen konfigurasjon |
| R09 | `ReplikeringsstatusService` | Fixed delay 30 s; publiserer status og lag, ikke replikering |
| R14 | `OppgaveGjenopprettingScheduler` | Cron `0 0 6 * * *`; ShedLock minimum 1 m/maksimum 30 m; tidssone NEEDS VERIFICATION |

Dette er jobber i applikasjonene, ikke egne repoer eller identifiserte Kubernetes CronJobs. Jobbkode med lignende navn i de historiske repoene beviser ikke en delt publisert biblioteksavhengighet. [E25/E27]

## 8. Eksterne systemer

| Provider | Scoped konsumenter | Mekanisme / avgrensning |
|---|---|---|
| Entra ID/Wonderwall | Konfigurerte GCP-apper, BFF-er og beskyttede API-er | Innlogging/JWT; OBO for bruker; client_credentials for maskin |
| STS | Feed-proxy | JWT-validering/discovery inn; ikke videresendt token |
| PDL | R06-backend, R08, R11/R12/R13, R14 | `POST /graphql`, persondata; auth etter klientkonfigurasjon |
| Tilgangsmaskin | R06-backend, R08, R11/R12/R13, R14 | REST-personkontroll; R08 har eksplisitt systemunntak |
| EREG | R12, R14 | REST-organisasjonsoppslag |
| Dokarkiv/Dokdist/SAF | R14 | Journalføring, distribusjon og dokumenter via REST; SAF også GraphQL |
| Oppgave/Entra Proxy | R14 | REST-oppgaver, enhet og tema |
| Kabal | R14 | REST `/api/oversendelse/v4/sak`; ekstern eventflyt på Kafka |
| Helved | R14 | Kafka-betaling/status; ACL og klientkontrakt finnes, provider-avtaler delvis uavklart |
| BAKS/FPSAK/sykepenger/yrkesskade/Inst2/Oppgave | R07 | REST-feed/oppgave med proxyens egne Azure-tokens |
| Vault/Oracle | Oracle-facing workloads | Monterte credentials og JDBC |
| Sak-rest-facade/Gosys | R08 | Konfigurert ekstern inngang |
| familie-ef-sak | R11 | Konfigurert ekstern pensjonskonsument |
| Helt-konsument | Exodus-helt | Konfigurert policy; ekstern runtime NEEDS VERIFICATION |

Provider-URL og nettverksallowlist alene bekrefter ikke at en integrasjon er tilgjengelig, tillatt eller aktiv i produksjon. Ingen kilde hos disse eksterne providerne er analysert. [E08–E17, E20–E24, E26]

## 9. Deployment-arkitektur

| Repository | Workloads | Namespace / konfigurert plassering |
|---|---|---|
| R01 | infotek-minimum-kontrollrammeverk | infotek, GCP |
| R02 | infotekportalen | infotek, GCP; identifisert dev-pipeline |
| R03 | infotrygd-databaseuttrekk-frontend; infotrygd-databaseuttrekk-backend | infotrygd; frontend GCP, backend prod FSS/dev GCP med mock |
| R04 | infotek-statistikk | infotek, GCP; prod-verdier/CI finnes, `repos.yaml` lister bare dev |
| R05 | infotrygd-the-final-countdown | infotek, GCP; prod-manifest finnes |
| R06 | infotrygd-brukeroppslag-frontend; infotrygd-brukeroppslag-backend | infotrygd; frontend GCP, backend FSS |
| R07 | infotrygd-feed-proxy-v2 | infotrygd, FSS |
| R08 | infotrygd-hentsaksliste-backend | infotrygd, FSS |
| R09 | infotrygd-replikering | infotrygd, FSS |
| R10 | historisk-exodus; historisk-exodus-helt | historisk, FSS; felles kode, ulikt schema/policy |
| R11 | historisk-pensjon | historisk, GCP |
| R12 | historisk-regnskap | historisk, GCP |
| R13 | historisk-tidsbegrenset-uforestonad | historisk, GCP |
| R14 | genie; genie-pdfgen | infotek, GCP; dev-deploy i undersøkt pipeline, prod-konfigurasjon finnes |
| R15 | Ingen app-workload | Publiserer pakker og tilbyr verktøy |

Dette gir 6 workloads i infotek, 7 i infotrygd og 5 i historisk. Oracle-facing backender er hovedsakelig i FSS; brukerflater/BFF-er og egne PostgreSQL-apper er i GCP. Nais-network policies og Azure-konsumentregistrering definerer deployment-grenser. Det er ikke identifisert én felles API-gateway for alle repoene.

GitHub Actions bygger/tester Maven/pnpm og bygger Docker-images før Nais-deploy. Frontend kan være statisk Node-app, bundlet med backend eller del av BFF-image. `common`/`libs`, mock-server og generert TypeScript-klient deployes ikke automatisk som selvstendige tjenester.

De undersøkte definisjonene bruker Nais Applications; ingen `Chart.yaml` eller egne CronJob-definisjoner er identifisert. PostgreSQL er appspesifikk GCP/Cloud SQL-konfigurasjon, ikke en database i alle Docker-images. Lokale H2-/mock-profiler er ikke produksjonslagre.

Maven-byggene er Kotlin/Spring Boot med Java-target 25 i mange repoer. Noen Dockerfiles bruker OpenJDK 27, mens Genie bruker Java 25 distroless. Byggtarget og image-runtime må skilles. Dette dokumentet endrer ingen versjoner. Metrikker/logging/audit varierer per app; diagrammets observability-boks betyr ikke at alle apper har alle mekanismer. [E18/E28]

## 10. Arkitekturobservasjoner

- Exodus er en delt runtime-provider for tre separate historiske dataimporter. Alle tre klient-/jobbflytene er kildebekreftet, selv om README-omtalen er ujevn.
- Databaseuttrekk→statistikk er en implementert, flaggstyrt aggregatoverføring med separat utkast/lagring. Den er verken automatisk statistikkoppdatering eller direkte Oracle-tilgang hos statistikk.
- Flere uavhengige innsynsapper gjentar klient-/jobbmønstre. Dette er ikke bevis på felles biblioteksarv. Parent-pakkene er publiserbare, men scoped forbrukere er ikke identifisert.
- Genie-statistikk har ingen kildebekreftet forbindelse til `infotek-statistikk`. Heller ikke Genie-historikkendepunktet gir bevis for et aktivt arvet Infotrygd-kall: det undersøkte endepunktet leser `SakRepository`.
- Nais-allowlists og tokenregistreringer viser adgangsintensjon, ikke utførte kall. Brukeroppslags Exodus-konfigurasjon er derfor ikke tegnet som runtime.
- Dataeierskap følger appens PostgreSQL og migrasjoner. Felles teknologi, Vault eller Oracle-host er ikke nok til å tegne delte databaser.
- Replikeringsmonitoren måler eksisterende dataflytting; ingen implementasjon av selve replikeringsmotoren er identifisert.
- Metadata og deploydefinisjoner avviker noen steder, blant annet statistikk-prod i `repos.yaml`. Lokale feature-branches og Java-target/image-avvik begrenser hva en kan si om aktiv produksjonsarkitektur.

## 11. Ukjente forhold og verifisering

| Forhold | Status | Hva må kontrolleres |
|---|---|---|
| Aktive branches/images/miljøer | NEEDS VERIFICATION | Synkroniserte default branches og Nais/CI-deployrevisjoner; lokal snapshot er ikke prod |
| Statistikkimport i prod | NEEDS VERIFICATION | Aktivt flagg, audience/scope, preautorisert sender og reelt OBO-kall; prøv utkast før separat lagring |
| Historisk import | NEEDS VERIFICATION | Jobbaktivering, tabellroller, egress, batch-/iteratorstatus og datavolum i aktivt miljø |
| TU→Exodus egress | NEEDS VERIFICATION | Klient/URL/scope finnes, men vist ekstern outbound-host matcher ikke en eksplisitt Exodus-host |
| Oracle-topologi/dataeier | NEEDS VERIFICATION | Fysisk database, schema, roller og ansvar per workload; ingen antakelse om én DB |
| PostgreSQL-schema/version | NEEDS VERIFICATION | Effektive schemaer i R11/R12/R13/R14 og runtime-versjon for alle |
| Kafka-providerne | NEEDS VERIFICATION | Helved/Kabal-produsenter, ekstern ACL, schema/kontrakt, headerfiltre og statusflyt |
| Genie-statistikk downstream | NEEDS VERIFICATION | Eventuelle konsumenter utenfor repo-omfanget; ikke anta R04 |
| Genie produksjonsintegrasjoner | NEEDS VERIFICATION | Provider-godkjenninger, valgfrie/blanke verdier og GRU/GRA-betalingskontrakter |
| Exodus-helt/facade/familie-ef-sak | NEEDS VERIFICATION | Ekstern konsumentkode og faktisk runtime; bare scoped provider/config er analysert |
| Innloggings-/auditdrift | NEEDS VERIFICATION | Miljøspesifikke gruppe-ID-er, policy, audit-destinasjon og tilgjengelighet |
| Genie cron | NEEDS VERIFICATION | Tidssone og faktisk jobbgjennomføring |
| Parent-pakkeforbruk | NEEDS VERIFICATION utenfor scope | Andre repoer kan bruke pakkene; ingen scoped deklarasjon funnet |
| Innholdsbegrenset materiale | Ikke analysert | Ingen omgåelse eller rekonstruksjon; ingen konklusjon om utilgjengelig kode |

Ingen ubekreftet forbindelse er lagt til fordi to repoer deler navn, teknologi eller konfigurasjon. «Ingen identifisert» er et søkefunn med avgrenset scope, ikke en garanti om fravær.

## 12. Kildebevis for diagramforbindelser

Stiene er relative til `infotek-parent`. Fil/linje peker til implementasjonen eller konfigurasjonen som begrunner etiketten. Per-repo-entrypoints, migrasjoner og Dockerfiles er også listet i inventaret.

### E01: nettleser og egne API-er

Frontend-kall: `repos/infotek-minimum-kontrollrammeverk/frontend/src/api.ts:9-30`; `repos/infotek-statistikk/frontend/src/lib/api.ts:64-81`; `repos/infotek-databaseuttrekk/frontend/src/api/sakApi.ts:25-80`; `repos/infotrygd-brukeroppslag/backend-for-frontend/frontend/src/api/Api.ts:10-22`; `repos/historisk-pensjon/frontend/src/api/Api.ts:21-30`; `repos/historisk-regnskap/frontend/src/api/Api.ts:23-35`; `repos/historisk-tidsbegrenset-uforestonad/frontend/src/api/Api.ts:18-25`. Provider-ruter: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/kotlin/no/nav/infotek/kontroll/kontroll/rest/KontrollController.kt:16-49`; `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/controller/SakStatistikkController.kt:14-31`; `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/rest/ArbeidskategoriHistorikkController.kt:11-18`; `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:15-29`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:23-44`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:15-29`. Genie-klient: `repos/genie/packages/genie-api/openapi-ts.config.ts:1-14`. Portalens `<a href>`: `repos/infotekportalen/src/App.tsx:27-40`. Dette er ikke en felles frontend-tjeneste.

### E02: databaseuttrekk-BFF til backend

REST-metoder: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/BackendClient.kt:14-44`. OBO og ikke-lokal profil: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/BackendClientConfiguration.kt:24-39`. URL/scope og egress: `repos/infotek-databaseuttrekk/nais/app/frontend.yaml:48-60`.

### E03: betinget databaseuttrekk-import

Sender: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/controller/StatistikkImportController.kt:35-105`; `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/StatistikkClient.kt:47-79`; `repos/infotek-databaseuttrekk/nais/prod.json:1-23`. Receiver/preautorisert `azp`: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/rest/ImportutkastController.kt:27-60`. Eier og lagring: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/ImportutkastService.kt:14-46`. Validering av versjon 1/2 og flere måletyper: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/ImportutkastValidering.kt:13-55`. Inbound/POST-unntak fra Wonderwall: `repos/infotek-statistikk/.nais/app/backend.yaml:29-51`. Prod-runtime er ikke testet.

### E04: brukeroppslag-BFF til backend

POST: `repos/infotrygd-brukeroppslag/backend-for-frontend/src/main/kotlin/no/nav/historisk/innsyn/bff/client/InnsynClient.kt:7-11`. OBO/jwt-bearer-grant: `repos/infotrygd-brukeroppslag/backend-for-frontend/src/main/resources/application.yml:34-44`; klientoppsett: `repos/infotrygd-brukeroppslag/backend-for-frontend/src/main/kotlin/no/nav/historisk/innsyn/bff/client/InnsynClientConfig.kt:14-37`.

### E05: tre historiske klienter til Exodus og batchlagring

Klientene: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-21`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-21`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-17`. Faktiske jobbkall/staging/iterator: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:29-90`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:27-89`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:28-81`. Gateway/tabellkontroll: `repos/historisk-exodus/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/UttrekkController.kt:15-32`. Konsumentroller: `repos/historisk-exodus/nais/app/backend.yaml:29-108`. Token-grant i appkonfigurasjon: `repos/historisk-pensjon/src/main/resources/application.yml:74-90`; `repos/historisk-regnskap/src/main/resources/application.yml:80-95`; `repos/historisk-tidsbegrenset-uforestonad/src/main/resources/application.yml:82-95`.

### E06: Oracle/JDBC og Vault

R03 datasource: `repos/infotek-databaseuttrekk/backend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/config/NaisDataSourceConfig.kt:10-34`. R06 repository-/tilgangsflyt: `repos/infotrygd-brukeroppslag/backend/src/main/kotlin/no/nav/historisk/innsyn/service/BrukeroppslagService.kt:15-61`; montert Vault: `repos/infotrygd-brukeroppslag/nais/app/backend.yaml:15-28`. R08 datasource: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/config/DatasourceConfig.kt:12-32`. R09 SQL: `repos/infotrygd-replikering/src/main/kotlin/no/nav/historisk/innsyn/service/ReplikeringsstatusService.kt:79-105`; Vault: `repos/infotrygd-replikering/nais/app/backend.yaml:15-28`. R10 Oracle/schema: `repos/historisk-exodus/src/main/resources/application.yml:18-31`; Vault: `repos/historisk-exodus/nais/app/backend.yaml:15-28`. R03 mounts: `repos/infotek-databaseuttrekk/nais/app/backend.yaml:15-29`. Fysisk felles DB er ikke etablert av dette beviset.

### E07: seks egne PostgreSQL-lagre

Datasource/schema og migrasjoner: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/resources/application.yaml:1-20`; `repos/infotek-minimum-kontrollrammeverk/backend/src/main/resources/db/migration/V1__kontrolloversikt.sql:1-56`; `repos/infotek-statistikk/backend/src/main/resources/application.yaml:25-40`; `repos/infotek-statistikk/backend/src/main/resources/db/migration/V1.007__create_statistikk_importutkast.sql:1-17`. PG-ressurser: `repos/historisk-pensjon/nais/app/backend.yaml:11-25`; `repos/historisk-regnskap/nais/app/backend.yaml:11-25`; `repos/historisk-tidsbegrenset-uforestonad/nais/app/backend.yaml:11-26`; `repos/historisk-tidsbegrenset-uforestonad/nais/prod.json:15-15`; `repos/genie/.nais/app/backend.yaml:11-27`. Genie datasource og eierskap: `repos/genie/backend/src/main/resources/application.yaml:42-54`; `repos/genie/backend/src/main/resources/db/migration/V1.001__init.sql:4-76`. Flere migrasjoner er listet per repo i inventaret.

### E08: Genie til egen pdfgen-workload

HTTP-POST: `repos/genie/libs/pdfgen/src/main/kotlin/no/nav/infotek/pdfgen/PdfgenClient.kt:9-24`. Workload/inbound: `repos/genie/.nais/app/pdfgen.yaml:1-20`. Ingen ekstra repo eller bekreftet intern Azure-auth hos pdfgen er lagt til.

### E09: Genie til Kabal REST

Validering/kall: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/klage/KlageService.kt:65-85`. Kontrakt: `repos/genie/libs/kabal/src/main/kotlin/no/nav/kabal/KabalClient.kt:16-26`, `/api/oversendelse/v4/sak`.

### E10: betalingsproducer og Helved-ACL

Producer: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/utbetaling/kafka/UtbetalingKafkaProducer.kt:25-70`. Kontraktsblokk: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/utbetaling/HelvedKontrakt.kt:5-18`. Topic/ACL: `repos/genie/.nais/app/topics.yaml:1-19`. Fullt navn: `repos/genie/backend/src/main/resources/application.yaml:5-16`. ACL beviser tillatt leser, ikke utført ekstern betaling.

### E11: betalingsstatusconsumer

Listener, consumer group og fagsystem-filter: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/utbetaling/kafka/UtbetalingStatusConsumer.kt:26-45`. Topic-default: `repos/genie/backend/src/main/resources/application.yaml:5-16`. Ekstern Helved-statusprodusent er **NEEDS VERIFICATION**.

### E12: Kabal-eventconsumer

Listener/group/kildefilter: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/klage/kafka/KabalBehandlingEventConsumer.kt:22-48`. Topic-default: `repos/genie/backend/src/main/resources/application.yaml:5-16`. Ekstern eventproduksjon/ACL er **NEEDS VERIFICATION**.

### E13: saksstatistikkproducer

Send: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/statistikk/kafka/SakStatistikkKafkaProducer.kt:28-48`. Topic-default: `repos/genie/backend/src/main/resources/application.yaml:5-16`; topic/retention/Genie-ACL: `repos/genie/.nais/app/topics.yaml:23-37`. Ingen scoped downstream-konsument identifisert.

### E14: PDL GraphQL

`repos/infotrygd-brukeroppslag/backend/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-13`; `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-14`; `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-14`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-14`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-13`; `repos/genie/libs/pdl/src/main/kotlin/no/nav/pdl/PdlClient.kt:8-19`. Disse er klienter til `/graphql`, ikke lokale GraphQL-servere.

### E15: personkontroll og systemunntak

R06: `repos/infotrygd-brukeroppslag/backend/src/main/kotlin/no/nav/historisk/innsyn/service/BrukeroppslagService.kt:20-36`. R08 særskilt `api_gosys`: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/integration/tilgangskontroll/TilgangskontrollServiceImpl.kt:23-42`. Historisk: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/service/InnsynService.kt:20-45`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/service/PersonUtbetalingerService.kt:20-45`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/service/InnsynService.kt:20-45`. Genie-kontrakt: `repos/genie/libs/tilgangsmaskin/src/main/kotlin/no/nav/tilgangsmaskin/TilgangsmaskinClient.kt:10-25`.

### E16: EREG

R12 root-URI: `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/integration/ereg/EregClientConfig.kt:13-30`. Genie REST-kontrakt: `repos/genie/libs/ereg/src/main/kotlin/no/nav/ereg/EregClient.kt:12-25`. Detaljert R12-endpoint er ikke antatt likt Genie-kontrakten.

### E17: Genies dokument-, oppgave- og ansattklienter

Dokdist: `repos/genie/libs/dokarkiv/src/main/kotlin/no/nav/dokdist/DokdistClient.kt:14-26`; SAF GraphQL: `repos/genie/libs/dokarkiv/src/main/kotlin/no/nav/saf/graphql/SafGraphqlClient.kt:15-27`; SAF REST: `repos/genie/libs/dokarkiv/src/main/kotlin/no/nav/saf/rest/SafRestClient.kt:12-25`. Oppgave: `repos/genie/libs/oppgave/src/main/kotlin/no/nav/oppgave/OppgaveClient.kt:12-35`; Entra Proxy: `repos/genie/libs/entra-proxy/src/main/kotlin/no/nav/entraproxy/EntraProxyClient.kt:8-21`. Journalføring: `repos/genie/libs/dokarkiv/src/main/kotlin/no/nav/dokarkiv/DokarkivClient.kt:20-45`.

### E18: observability, ikke replikeringsmotor

Metrikker/status/NaN: `repos/infotrygd-replikering/src/main/kotlin/no/nav/historisk/innsyn/service/ReplikeringsstatusService.kt:36-105`. Prometheus/varsler: `repos/infotrygd-replikering/nais/app/backend.yaml:55-63`; `repos/infotrygd-replikering/nais/alert.yml:1-26`. Appspesifikke audit-/loggingverdier: `repos/historisk-pensjon/nais/app/backend.yaml:49-68`; `repos/infotek-statistikk/.nais/app/backend.yaml:80-89`. Ikke alle mekanismer gjelder alle apps.

### E19: parent-verktøy og publisering

Managed-utvalg og clone-verktøy: `Makefile:25-40`; repo-metadata: `repos.yaml:1-18`. Maven-package/registry: `platform/maven/pom.xml:7-25`; `platform/maven/pom.xml:109-115`. Frontend-config: `platform/pnpm/package.json:1-21`. Publisering: `.github/workflows/publish-parent-pom.yml:28-38`; `.github/workflows/publish-frontend-config.yml:32-53`. Ingen deklarerte scoped appforbrukere ble identifisert i manifestene; ingen runtime-piler fra parent til app-API-er.

### E20: Exodus-helt

Separat workload/schema/policy: `repos/historisk-exodus/nais/app/backend_helt.yaml:1-45`; `repos/historisk-exodus/nais/prod.json:1-31`. Samme controller som E05. Ekstern konsument er konfigurert, ikke runtime-verifisert.

### E21: ekstern facade til sakslister

Provider-controller: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/HentSaksListeController.kt:14-28`. Inbound-konsument: `repos/infotrygd-hentsaksliste/nais/app/backend.yaml:29-40`. Koden i den eksterne facade-konsumenten er ikke analysert.

### E22: familie-ef-sak til pensjon

Provider-controller: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/EnsligForsoergerApiController.kt:15-32`. Azure/inbound-konsument: `repos/historisk-pensjon/nais/app/backend.yaml:29-48`. Ekstern runtime er ikke verifisert.

### E23: STS-beskyttet feed-innkall

Protected-controller: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/api/SykepengerFeedProxyController.kt:17-30`; `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/api/OppgaveProxyController.kt:17-30`. Discovery/validering: `repos/infotrygd-feed-proxy-v2/src/main/resources/application.yaml:9-36`. Ekstern konsumentimplementasjon er ikke analysert.

### E24: feed-proxy med egne Azure-tokens

Interceptor: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/integration/http/interceptor/BearerTokenClientCredentialsClientInterceptor.kt:19-34`. client_credentials og target-registreringer: `repos/infotrygd-feed-proxy-v2/src/main/resources/application.yaml:34-83`. HTTP GET/POST/PATCH: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/integration/http/klient/AbstractRestClient.kt:18-65`. Ingen STS→Azure-utveksling er utledet.

### E25: schedulere

Historiske schedulere: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/common/job/scheduler/JobSchedulerLoop.kt:26-53`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/common/job/scheduler/JobSchedulerLoop.kt:26-53`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/common/job/scheduler/JobSchedulerLoop.kt:26-53`. Statistikk: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/ImportutkastOpprydding.kt:9-26`; `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/config/ImportutkastSchedulingConfiguration.kt:1-13`. Replikeringsmonitor: E18. Genie cron/ShedLock: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/oppgave/OppgaveGjenopprettingScheduler.kt:10-24`. Vedvarende tabeller er listet i inventaret.

### E26: innlogging og app-autorisasjon

Kontrollrammeverk read/write: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/kotlin/no/nav/infotek/kontroll/config/SecurityConfig.kt:120-148`; Statistikk: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/config/SecurityConfig.kt:39-69`. Genie: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/config/SecurityConfig.kt:28-70`. Wonderwall: `repos/infotek-statistikk/.nais/app/backend.yaml:36-51`; historisk: `repos/historisk-pensjon/nais/app/backend.yaml:29-48`. Portalens egne lenker: E01. Bruker-, person- og systemkontroll: E15. Import `azp`: E03.

### E27: interne byggmoduler

R06 common-avhengighet: `repos/infotrygd-brukeroppslag/backend/pom.xml:18-25`; `repos/infotrygd-brukeroppslag/backend-for-frontend/pom.xml:103-110`. R14-moduler og backend-libs: `repos/genie/libs/pom.xml:14-28`; `repos/genie/backend/pom.xml:17-105`. Generert TypeScript-klient: E01. Dette er ikke cross-repo-runtime.

### E28: images, Nais og workflows

Workload-spesifikasjoner er listet for alle 14 apprepoer i inventaret. Representative Docker-/CI-kilder: `repos/infotek-databaseuttrekk/backend/Dockerfile:1-10`; `repos/infotrygd-brukeroppslag/.github/workflows/master.yml:1-30`; `repos/historisk-exodus/.github/workflows/master.yaml:38-96`; `repos/historisk-pensjon/Dockerfile:1-11`; `repos/infotekportalen/.github/workflows/deploy-dev.yml:77-96`; `repos/genie/.github/workflows/main.yml:20-50`; `repos/genie/.github/workflows/pdfgen.yml:20-50`. Nais-ressurser og JSON-verdier viser konfigurert plassering, ikke aktuelle aktive images.
