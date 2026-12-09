# Repo-inventar for Infotek-systemet

Analysert 9. desember 2026: **14 forvaltede repoer og `infotek-parent`**, totalt 15. Omfanget er avklart med bestiller. `infotek-parent` er verktøy og byggkonfigurasjon, ikke en applikasjon. De 14 apprepoene definerer 18 workloads; frontend, backend og pdfgen er ikke ekstra repoer.

Kilder er lokale arbeidskopier, ikke bekreftede deployversjoner. Alle 14 underrepoer hadde ren arbeidskopi ved analysen, men flere stod på feature-/Dependabot-branches med bortfalt remote-branch. Ingen fetch eller pull er kjørt. Kildebevis under er lokale filstier med linjenumre. Et API eller en klient i kildekoden beviser implementasjon, ikke fungerende produksjonsintegrasjon.

Hoveddiagram, databaseutsnitt, avhengighetsmatrise og forbindelsesbevis finnes i [system-arkitektur.md](system-arkitektur.md). Standalone-diagrammet finnes i [system-arkitektur.mmd](system-arkitektur.mmd).

## Inventar

| Repository | Purpose | Technology | Type | Database | Integrations |
|---|---|---|---|---|---|
| infotek-minimum-kontrollrammeverk | Krav, periodiske kontrollsvar og rapporter | Kotlin, Spring Boot, React/TypeScript, Vite, Aksel, Maven | Fullstack, én workload | Egen PostgreSQL 18, schema `kontroll` | Entra ID/Wonderwall; JSON-backup og HTML-rapporter via egne API-er |
| infotekportalen | Samler lenker til selvstendige apper | React/TypeScript, Vite, Aksel, Node.js, pnpm | Statisk portal med HTTP-server | Ingen identifisert | Nettlesernavigasjon; ikke server-til-server-kall til målappene |
| infotek-databaseuttrekk | Leser og viser aggregater fra Infotrygd | Kotlin, Spring Boot, React/TypeScript, Vite, Maven/pnpm | Backend og frontend/BFF, to workloads | Oracle i prod, schema `INFOTRYGD`; mockdata i dev | Entra OBO, Vault, audit; betinget REST-import til infotek-statistikk |
| infotek-statistikk | Månedstall, trender, historikk og importutkast | Kotlin, Spring Boot, React/TypeScript, Vite, Aksel, JPA/Flyway | Fullstack, én workload | Egen PostgreSQL 18, schema `statistikk` | Entra/Wonderwall; importutkast fra databaseuttrekk; Excel-eksport |
| infotrygd-the-final-countdown | Nedtelling og utfasingstidslinje | React/JavaScript, Vite, Aksel, Node.js, pnpm | Statisk app med HTTP-server | Ingen identifisert | Ingen app-til-app-API-er funnet |
| infotrygd-brukeroppslag | Personoppslag og Infotrygd-sakshistorikk | Kotlin, Spring Boot, React/TypeScript, Maven/pnpm | Backend, frontend/BFF og intern common-modul; to workloads | Oracle, konfigurert schema | PDL GraphQL, Tilgangsmaskin, Entra OBO, Vault, audit; ubrukt/ubekreftet Exodus-konfigurasjon |
| infotrygd-feed-proxy-v2 | Videresender beskyttede feed-/oppgavekall | Kotlin, Spring Boot, Maven | REST-proxy, én FSS-workload | Ingen identifisert | STS inn; Azure client_credentials ut; BAKS/FPSAK/sykepenger/yrkesskade/Inst2/Oppgave |
| infotrygd-hentsaksliste | Henter sakslister for autoriserte konsumenter | Kotlin, Spring Boot, Maven | Backend, én FSS-workload | Oracle, konfigurert schema | Sak-rest-facade/Gosys, PDL, Tilgangsmaskin, Entra, Vault, audit |
| infotrygd-replikering | Måler etterslep i Oracle-replikering | Kotlin, Spring Boot, Micrometer, Maven | Monitor med scheduler, én FSS-workload | Oracle-status/tabeller; ingen egen appdatabase funnet | Vault, Entra, Prometheus/Grafana/varsler |
| historisk-exodus | Tilgjengeliggjør historiske Oracle-data som paginerte uttrekk | Kotlin, Spring Boot, JDBC, Maven | Gateway; historisk- og helt-workload fra samme kode | Oracle; separate konfigurerte historisk-/helt-skjemaer | Pensjon, regnskap og TU via REST/client_credentials; ekstern helt-konsument konfigurert |
| historisk-pensjon | Innsyn i historiske pensjonsdata | Kotlin, Spring Boot, React/TypeScript, Maven/pnpm | Fullstack med vedvarende jobbkø, én GCP-workload | Egen PostgreSQL 14 | Exodus, PDL, Tilgangsmaskin, Entra/Wonderwall, familie-ef-sak, audit |
| historisk-regnskap | Innsyn og Excel-eksport for historiske regnskapsdata | Kotlin, Spring Boot, React/TypeScript, Maven/pnpm | Fullstack med vedvarende jobbkø, én GCP-workload | Egen PostgreSQL 15 | Exodus, PDL, EREG, Tilgangsmaskin, Entra/Wonderwall, audit |
| historisk-tidsbegrenset-uforestonad | Innsyn i TU, attføring og rehabiliteringspenger | Kotlin, Spring Boot, React/TypeScript, Maven/pnpm | Fullstack med vedvarende jobbkø, én GCP-workload | Egen PostgreSQL 16 | Exodus, PDL, Tilgangsmaskin, Entra/Wonderwall, audit |
| genie | Saksbehandling, vedtak, brev, klage og utbetaling | Kotlin, Spring Boot, React/TypeScript, Maven/pnpm, JPA/Flyway, Kafka | Fullstack, interne biblioteker og separat pdfgen; to workloads | Egen PostgreSQL 18 | PDL, Tilgangsmaskin, EREG, Entra Proxy, Oppgave, Dokarkiv, Dokdist, SAF, Kabal, Helved/Kafka; flere produksjonsavtaler uavklart |
| infotek-parent | Oversikt, repo-operasjoner og publiserbare byggkonfigurasjoner | Python, Make, Maven XML, pnpm/JSON, GitHub Actions | Umbrella-/verktøyrepo, ikke deployet app | Ingen applikasjonsdatabase | Git/GitHub/Nais-verktøy; GitHub Packages. Ingen deklarerte appforbrukere av parent-POM/frontend-config funnet |

## Analyserte revisjoner

ID-ene brukes i avhengighetsmatrisen. Korte SHA-er identifiserer kildegrunnlaget, ikke produksjonsversjonen.

| ID | Repository | Lokal branch | HEAD |
|---|---|---|---|
| R01 | infotek-minimum-kontrollrammeverk | chore/infotek-drift-gruppe | `30a562d` |
| R02 | infotekportalen | main | `ff5de52` |
| R03 | infotek-databaseuttrekk | chore/infotek-drift-gruppe | `88d0498` |
| R04 | infotek-statistikk | chore/infotek-drift-gruppe | `dc6c707` |
| R05 | infotrygd-the-final-countdown | main | `edbc28c` |
| R06 | infotrygd-brukeroppslag | master | `33bb8d0` |
| R07 | infotrygd-feed-proxy-v2 | chore/java-25 | `35536e4` |
| R08 | infotrygd-hentsaksliste | main | `458f9d2` |
| R09 | infotrygd-replikering | master | `4fca41a` |
| R10 | historisk-exodus | master | `100e43e` |
| R11 | historisk-pensjon | master | `a66988e` |
| R12 | historisk-regnskap | master | `044d7e1` |
| R13 | historisk-tidsbegrenset-uforestonad | master | `4fb6f01` |
| R14 | genie | dependabot/npm_and_yarn/npm-186c696c67 | `bed57a6` |
| R15 | infotek-parent | docs/applikasjonsoversikt-html | `c2d64e1` |

## R01: infotek-minimum-kontrollrammeverk

React-frontend og Kotlin/Spring Boot-backend bygges som to Maven-moduler, men leveres som én app. Hovedinnganger er `frontend/src/main.tsx` og `backend/.../Application.kt`. API-et tilbyr tilstand, krav, periodebesvarelser, rapporter og backup. Skrivekall bruker `If-Match` for revisjonskontroll.

- Kode/API: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/kotlin/no/nav/infotek/kontroll/kontroll/rest/KontrollController.kt:15-49`; frontend-kall: `repos/infotek-minimum-kontrollrammeverk/frontend/src/api.ts:1-35`.
- Data: JPA-repositorier og tabeller `revision`, `control`, `period`, `response`, `report`, `legacy_data`: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/kotlin/no/nav/infotek/kontroll/kontroll/Repositories.kt:1-42`; `repos/infotek-minimum-kontrollrammeverk/backend/src/main/resources/db/migration/V1__kontrolloversikt.sql:1-56`.
- Auth: autentiserte lesere, driftgruppe for PUT/POST/DELETE: `repos/infotek-minimum-kontrollrammeverk/backend/src/main/kotlin/no/nav/infotek/kontroll/config/SecurityConfig.kt:120-148`.
- Deployment: namespace infotek, GCP, Cloud SQL 18, Wonderwall og probes: `repos/infotek-minimum-kontrollrammeverk/.nais/app/backend.yaml:1-60`; JAR-image: `repos/infotek-minimum-kontrollrammeverk/backend/Dockerfile:1-6`. Ingen identifisert runtime-kobling til andre av de 15 repoene.

## R02: infotekportalen

Portalens React-kort inneholder vanlige lenker. Klikket flytter nettleseren til målappen; det gir ikke en server-til-server-avhengighet. Node-serveren leverer en forhåndsinnlest katalog av statiske filer og portal-konfigurasjon.

- Innganger: `repos/infotekportalen/src/main.tsx:1-20`; `repos/infotekportalen/server.mjs:70-105`.
- Navigasjon: `repos/infotekportalen/src/App.tsx:27-40`; målappens egen tilgang forklares også i komponenten, `repos/infotekportalen/src/App.tsx:110-125`.
- Deployment: `repos/infotekportalen/.nais/app.yaml:1-25`; `repos/infotekportalen/Dockerfile:1-17`. Dev-pipeline: `repos/infotekportalen/.github/workflows/deploy-dev.yml:77-96`.
- Ingen database, Kafka-klient eller forretnings-API identifisert. Prod-deployment er ikke bekreftet.

## R03: infotek-databaseuttrekk

Tre kodeområder blir to workloads: React og BFF ligger sammen i `infotrygd-databaseuttrekk-frontend`; backend ligger i `infotrygd-databaseuttrekk-backend`. Prod-BFF i GCP kaller FSS-backend med OBO. Dev har egen backend med mockdata i GCP.

- Innganger: `repos/infotek-databaseuttrekk/frontend/src/main.tsx:1-16`; `repos/infotek-databaseuttrekk/backend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/Application.kt:1-11`; `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/BackendForFrontendApplication.kt:1-11`.
- Backend-kall: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/BackendClient.kt:14-44`; OBO: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/BackendClientConfiguration.kt:24-39`.
- Statistikk: frontend sender viste/normaliserte rader, ikke et nytt Oracle-uttrekk: `repos/infotek-databaseuttrekk/frontend/src/api/sakApi.ts:64-80`. Betinget controller og HTTP-klient: `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/controller/StatistikkImportController.kt:35-105`; `repos/infotek-databaseuttrekk/backend-for-frontend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/bff/client/StatistikkClient.kt:47-79`.
- Data/deployment: Oracle via Vault og Hikari: `repos/infotek-databaseuttrekk/backend/src/main/kotlin/no/nav/infotrygd/databaseuttrekk/config/NaisDataSourceConfig.kt:10-34`; prod-schema/flag: `repos/infotek-databaseuttrekk/nais/prod.json:1-23`; to images: `repos/infotek-databaseuttrekk/backend/Dockerfile:1-10` og `repos/infotek-databaseuttrekk/backend-for-frontend/Dockerfile:1-12`. Runtime i prod: **NEEDS VERIFICATION**.

## R04: infotek-statistikk

Fullstack-app med egne månedstall og historikk. Importutkast lagres separat og knyttes til oppretterens tenant/oid. Opprettelse av utkast endrer ikke månedstall; brukeren må lagre via den ordinære statistikkflyten.

- API: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/rest/StatistikkController.kt:10-55`; import: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/rest/ImportutkastController.kt:27-60`.
- Lagring/eierskap: `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/statistikk/ImportutkastService.kt:14-46`; schema: `repos/infotek-statistikk/backend/src/main/resources/application.yaml:25-40`; Flyway: `repos/infotek-statistikk/backend/src/main/resources/db/migration/V1.007__create_statistikk_importutkast.sql:1-17`.
- Auth: driftrolle for import og skriving; import-POST validerer tillatt `azp`: controller over og `repos/infotek-statistikk/backend/src/main/kotlin/no/nav/infotek/statistikk/config/SecurityConfig.kt:39-69`.
- Deployment: `repos/infotek-statistikk/.nais/app/backend.yaml:12-55`. Ingen Oracle-klient eller Kafka-forbruker identifisert. README om uferdig import er ikke oppdatert med alle implementasjonene i kildekoden.

## R05: infotrygd-the-final-countdown

Statisk React-app som beregner nedtelling fra lokalt klokkeslett og viser utfasingstidslinje. Node-serveren server statiske assets og health-ruter. Ingen forretningsbackend eller dataflyt til andre repoer er identifisert.

- Inngang/beregning: `repos/infotrygd-the-final-countdown/frontend/src/main.jsx:1-11`; `repos/infotrygd-the-final-countdown/frontend/src/App.jsx:1-65`.
- HTTP-server: `repos/infotrygd-the-final-countdown/frontend/server.mjs:75-110`.
- Deployment: `repos/infotrygd-the-final-countdown/frontend/Dockerfile:27-39`; `repos/infotrygd-the-final-countdown/.nais/app/frontend.yaml:1-35`; `repos/infotrygd-the-final-countdown/.github/workflows/main.yml:16-50`. Prod-manifest finnes, men prod-runtime er ikke bekreftet.

## R06: infotrygd-brukeroppslag

Backend og frontend/BFF er separate images. `common` inneholder delte DTO-er og klient-/feilhåndteringskomponenter i samme repo. BFF kaller backend med brukerens OBO-kontekst. Backend kontrollerer gruppe og persontilgang før Oracle-oppslag og audit.

- API-kall: `repos/infotrygd-brukeroppslag/backend-for-frontend/src/main/kotlin/no/nav/historisk/innsyn/bff/client/InnsynClient.kt:7-11`; tokenklient: `repos/infotrygd-brukeroppslag/backend-for-frontend/src/main/resources/application.yml:34-44`.
- Forretningsflyt: `repos/infotrygd-brukeroppslag/backend/src/main/kotlin/no/nav/historisk/innsyn/service/BrukeroppslagService.kt:15-61`.
- Bygg: `repos/infotrygd-brukeroppslag/pom.xml:1-45`; `repos/infotrygd-brukeroppslag/backend/pom.xml:18-25`; `repos/infotrygd-brukeroppslag/backend-for-frontend/pom.xml:103-110`.
- Deployment: `repos/infotrygd-brukeroppslag/nais/app/backend.yaml:1-50`; `repos/infotrygd-brukeroppslag/nais/app/frontend.yaml:1-45`. Exodus-URL/tokenregistrering finnes i backend-konfigurasjon, men et aktivt Exodus-kall ble ikke identifisert.

## R07: infotrygd-feed-proxy-v2

REST-proxy med STS-beskyttede innkommende ruter og egne Azure client_credentials for utgående kall. Proxyen utveksler ikke innkommende STS-token til Azure og videresender det ikke. GET/POST/PATCH følger rutens behov; klienten styrer polling.

- Ruter/auth: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/api/SykepengerFeedProxyController.kt:17-30`; `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/api/OppgaveProxyController.kt:17-30`.
- Utgående token: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/integration/http/interceptor/BearerTokenClientCredentialsClientInterceptor.kt:19-34`; `repos/infotrygd-feed-proxy-v2/src/main/resources/application.yaml:9-59`.
- HTTP-mekanismer: `repos/infotrygd-feed-proxy-v2/src/main/kotlin/no/nav/infotrygd/feed/proxy/integration/http/klient/AbstractRestClient.kt:18-65`.
- Deployment: `repos/infotrygd-feed-proxy-v2/.deploy/nais/nais_prod.yaml:1-71`; `repos/infotrygd-feed-proxy-v2/Dockerfile:1-8`. Ingen database, Kafka-integrasjon eller scheduler funnet.

## R08: infotrygd-hentsaksliste

Én backend-workload, ikke en egen frontend. Konfigurert inngang er sak-rest-facade i namespace isa. Gruppe-/Gosys-tilgang og personkontroll gjennomføres i tjenestelaget. Systemrolle `api_gosys` har et separat løp uten samme personkontroll.

- API/tjeneste: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/HentSaksListeController.kt:14-28`; `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/service/HentSaksListeService.kt:45-65`.
- Auth: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/integration/tilgangskontroll/TilgangskontrollServiceImpl.kt:23-42`.
- Oracle/Vault: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/config/DatasourceConfig.kt:12-32`; PDL-klient: `repos/infotrygd-hentsaksliste/backend/src/main/kotlin/no/nav/historisk/innsyn/integration/pdl/PdlClient.kt:8-14`.
- Deployment/konsument: `repos/infotrygd-hentsaksliste/nais/app/backend.yaml:1-50`; source hos den eksterne facade-konsumenten er ikke analysert.

## R09: infotrygd-replikering

Monitoren leser aktive `replikering_status`-oppføringer og sammenligner `max(OPPDATERT)` med Oracle-tid. Den eksponerer etterslep og oppdateringssuksess som Micrometer/Prometheus-metrikker. Dette er ikke programmet som replikerer data.

- Scheduler/målinger: `repos/infotrygd-replikering/src/main/kotlin/no/nav/historisk/innsyn/service/ReplikeringsstatusService.kt:36-106`.
- Kilder/feiltilstand: samme fil viser statusoppslag og `NaN` når en forsinkelse ikke er tilgjengelig, `repos/infotrygd-replikering/src/main/kotlin/no/nav/historisk/innsyn/service/ReplikeringsstatusService.kt:79-105`.
- Data/auth: `repos/infotrygd-replikering/src/main/resources/application.yml:10-40`; Vault-oppsett i `repos/infotrygd-replikering/nais/app/backend.yaml:1-45`.
- Deployment/varsler: `repos/infotrygd-replikering/nais/alert.yml:1-26`; `repos/infotrygd-replikering/.github/workflows/master.yml:38-59`. Hvilken ekstern prosess som flytter data, er **NEEDS VERIFICATION**.

## R10: historisk-exodus

Tilstandsløs gateway med `POST /api/hentUttrekk` og `POST /api/tellRader`. Tilgang til tabell kontrolleres før uttrekk. To workloads, `historisk-exodus` og `historisk-exodus-helt`, bruker samme kode/image med forskjellig schema og konsumentoppsett.

- API/tilgang: `repos/historisk-exodus/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/UttrekkController.kt:15-32`.
- Oracle: `repos/historisk-exodus/src/main/resources/application.yml:18-31`; klienten mottar innhold, schema og iterator, ikke en felles appdatabase.
- Kontrakter: de tre historiske klientene implementerer begge API-er; se E05 i hoveddokumentet.
- Deployment: `repos/historisk-exodus/nais/app/backend.yaml:29-108`; `repos/historisk-exodus/nais/app/backend_helt.yaml:1-45`; `repos/historisk-exodus/nais/prod.json:1-31`. Helt-konsumentens runtime må verifiseres.

## R11: historisk-pensjon

React-innsyn og Spring Boot-backend med egen PostgreSQL og vedvarende jobbkø. Importjobber kaller Exodus, lagrer JSON-batcher i `tmp_import` og viderefører iterator i jobbtilstand. Personoppslag bruker PDL og Tilgangsmaskin; system-API for familie-ef-sak er separat.

- Inngang/API: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:15-30`; `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/EnsligForsoergerApiController.kt:15-32`.
- Import: `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-21`; `repos/historisk-pensjon/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:29-90`.
- Lagring: `repos/historisk-pensjon/src/main/resources/db/migration/V1.003__vedtaksoversikt.sql:1-85`; vedvarende jobbtabeller i `repos/historisk-pensjon/src/main/resources/db/migration/V1.004__jobber.sql:1-19`.
- Deployment: `repos/historisk-pensjon/nais/app/backend.yaml:11-56`; `repos/historisk-pensjon/Dockerfile:1-11`. Jobbkoden finnes i dette repoet, ikke i et delt scheduler-repo.

## R12: historisk-regnskap

Historisk innsyn for person/organisasjon med Excel-eksport. Import, jobbtilstand og regnskapsdata eies av denne appen. PDL, EREG og Tilgangsmaskin suppleres med gruppetilgang og audit.

- API: `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:23-45`.
- Import: `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-21`; `repos/historisk-regnskap/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:27-89`.
- Data: `repos/historisk-regnskap/src/main/resources/db/migration/V1.001__init.sql:1-60`; `repos/historisk-regnskap/src/main/resources/db/migration/V1.004__regnskapstabeller_v2.sql:1-110`.
- Deployment: `repos/historisk-regnskap/nais/app/backend.yaml:11-52`; `repos/historisk-regnskap/Dockerfile:1-12`. Ingen direkte PostgreSQL-tilgang til pensjon/TU identifisert.

## R13: historisk-tidsbegrenset-uforestonad

Egen fullstack-app for TU og tilhørende historiske ytelser. Koden har Exodus-klient og importjobber, selv om README alene gir mindre informasjon om flyten. Scheduler poller vedvarende jobber; den starter ikke nødvendigvis en ny fullimport ved hver polling.

- API: `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/rest/controller/InnsynController.kt:15-30`.
- Import/jobber: `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/integration/exodus/ExodusClient.kt:6-17`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/job/exodus/migrer/HentTabellTask.kt:28-81`; `repos/historisk-tidsbegrenset-uforestonad/src/main/kotlin/no/nav/historisk/innsyn/common/job/scheduler/JobSchedulerLoop.kt:26-53`.
- Data: `repos/historisk-tidsbegrenset-uforestonad/src/main/resources/db/migration/V1.001__init.sql:1-29`; `repos/historisk-tidsbegrenset-uforestonad/src/main/resources/db/migration/V1.016__jobber.sql:1-35`.
- Deployment: `repos/historisk-tidsbegrenset-uforestonad/nais/app/backend.yaml:11-26`; `repos/historisk-tidsbegrenset-uforestonad/nais/prod.json:15-15` fastsetter PostgreSQL 16. Exodus-egress må kontrolleres: URL/scope finnes, men det tilsvarende eksterne host-navnet mangler i vist outbound-policy.

## R14: genie

Fullstack-app med flere interne Maven-biblioteker og en separat pdfgen-workload. REST-kall brukes for person, tilgang, dokument, oppgave og klage. Kafka brukes for utbetaling, status, Kabal-hendelser og saksstatistikk. Lokal mock-server er ikke et separat produksjonsrepo.

- API/bygg: `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/sak/rest/SakController.kt:33-60`; `repos/genie/libs/pom.xml:14-28`; `repos/genie/backend/pom.xml:17-105`; generert frontend-klient: `repos/genie/packages/genie-api/openapi-ts.config.ts:1-14`.
- PDF: `repos/genie/libs/pdfgen/src/main/kotlin/no/nav/infotek/pdfgen/PdfgenClient.kt:9-24`; `repos/genie/.nais/app/pdfgen.yaml:1-20`.
- Data/hendelser: `repos/genie/backend/src/main/resources/db/migration/V1.001__init.sql:4-76`; topics og klienter er dokumentert i E10–E13 i hoveddokumentet.
- Deployment/avgrensning: `repos/genie/.nais/app/backend.yaml:11-35`; `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/utbetaling/HelvedKontrakt.kt:5-18` stopper GRU/GRA-betaling uten avklart kontrakt. `repos/genie/backend/src/main/kotlin/no/nav/infotek/genie/sak/rest/SakshistorikkController.kt:19-48` leser egen sakslagring, ikke den arvede Infotrygd-klienten. Produksjonstilganger og eksterne avtaler: **NEEDS VERIFICATION**.

## R15: infotek-parent

Umbrella-repoet registrerer repoer i `repos.yaml` og tilbyr Make/Python-verktøy for utviklere. Maven-POM og frontend-config kan publiseres til GitHub Packages. Publisering er en byggflyt; det gjør ikke parent til en kjøretidstjeneste.

- Repo-oversikt/verktøy: `repos.yaml:1-18`; `Makefile:25-40`; `Makefile:577-610`.
- Maven-produkt: `platform/maven/pom.xml:7-25`; `platform/maven/pom.xml:109-115`.
- Frontend-produkt: `platform/pnpm/package.json:1-21`; eksporterte tsconfig-/Biome-filer er byggkonfigurasjon, ikke en UI-app.
- Publisering: `.github/workflows/publish-parent-pom.yml:28-38`; `.github/workflows/publish-frontend-config.yml:32-53`. Ingen `infotek-parent`-POM eller `@navikt/infotek-frontend-config`-referanser ble funnet i undersøkte POM-, package-, JSON- eller YAML-konfigurasjoner i de 14 repoene. Lik konfigurasjon er ikke bevis på arv.

## Begrensninger i inventaret

Databaseskjema, runtime-versjoner, topic-ACLer, godkjente provider-tilganger og faktisk deploy må verifiseres mot miljøet. Ingen Nais-/GitHub-runtime-oppslag eller produksjonskall inngår i denne analysen. Enkelte discovery-resultater var utelatt av innholdspolicy; de er ikke rekonstruert eller brukt som kilde. Ingen applikasjonskilde er endret.
