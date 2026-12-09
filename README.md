# infotek-parent

Infotek-teamets felles plattform-repo. Her finner du verktøy for å jobbe med alle teamets repos, felles dokumentasjon og AI-konfigurasjon.

## Team-ressurser

| Ressurs | Lenke |
|---------|-------|
| 📋 Trello | [infotek](https://trello.com/b/Cq9dr1ZA/infotek) |
| 📖 Confluence | [Team Infotek](https://confluence.adeo.no/spaces/Infotek/pages/823662296/Team+Infotek) |
| 🚀 Nais Console (infotek) | [console.nav.cloud.nais.io/team/infotek](https://console.nav.cloud.nais.io/team/infotek) |
| 🚀 Nais Console (infotrygd) | [console.nav.cloud.nais.io/team/infotrygd](https://console.nav.cloud.nais.io/team/infotrygd) |
| 🚀 Nais Console (historisk) | [console.nav.cloud.nais.io/team/historisk](https://console.nav.cloud.nais.io/team/historisk) |

## Systemarkitektur

Diagrammet viser de viktigste koblingene mellom teamets 18 applikasjoner, fordelt på tre namespaces. Heltrukne piler er kall eller datatilgang vi har funnet i kildekoden. Stiplede piler er betinget eller bare konfigurert. Diagrammet viser ikke bekreftet driftsstatus.

```mermaid
flowchart LR
    USER["Nav-ansatt<br/>innlogging via Wonderwall / Entra ID"]

    subgraph NS_INFOTEK["namespace infotek"]
        PORT["infotekportalen"]
        CD["infotrygd-the-final-countdown"]
        KR["infotek-minimum-kontrollrammeverk"]
        STAT["infotek-statistikk"]
        GEN["genie"]
        GPDF["genie-pdfgen"]
    end

    subgraph NS_INFOTRYGD["namespace infotrygd"]
        DBF["infotrygd-databaseuttrekk-frontend"]
        DBB["infotrygd-databaseuttrekk-backend"]
        BOF["infotrygd-brukeroppslag-frontend"]
        BOB["infotrygd-brukeroppslag-backend"]
        HSL["infotrygd-hentsaksliste-backend"]
        REP["infotrygd-replikering"]
        FEED["infotrygd-feed-proxy-v2"]
    end

    subgraph NS_HISTORISK["namespace historisk"]
        PEN["historisk-pensjon"]
        REG["historisk-regnskap"]
        TU["historisk-tidsbegrenset-uforestonad"]
        EX["historisk-exodus"]
        EXH["historisk-exodus-helt"]
    end

    subgraph DATA["Databaser"]
        ORA[("Oracle / Infotrygd<br/>FSS")]
        PGKR[("PostgreSQL 18<br/>kontrollrammeverk")]
        PGSTAT[("PostgreSQL 18<br/>statistikk")]
        PGPEN[("PostgreSQL 14<br/>pensjon")]
        PGREG[("PostgreSQL 15<br/>regnskap")]
        PGTU[("PostgreSQL 16<br/>TU")]
        PGGEN[("PostgreSQL 18<br/>genie")]
    end

    subgraph EXT["Eksterne systemer"]
        PDLTM["PDL / Tilgangsmaskin"]
        KAFKA["Kafka<br/>Helved / Kabal / statistikk"]
        FEEDAPIS["BAKS / FPSAK / sykepenger /<br/>yrkesskade / Inst2 / Oppgave"]
    end

    USER --> PORT & CD & KR & STAT & GEN & DBF & BOF & PEN & REG & TU

    DBF -->|"REST / OBO"| DBB
    DBF -.->|"importutkast, betinget"| STAT
    BOF -->|"REST / OBO"| BOB
    PEN & REG & TU -->|"REST uttrekk"| EX
    GEN -->|"HTTP"| GPDF
    GEN <-->|"produce / consume"| KAFKA
    FEED -->|"REST"| FEEDAPIS

    DBB & BOB & HSL & REP & EX & EXH -->|"JDBC"| ORA
    KR --> PGKR
    STAT --> PGSTAT
    PEN --> PGPEN
    REG --> PGREG
    TU --> PGTU
    GEN --> PGGEN

    BOB & HSL & PEN & REG & TU & GEN -->|"GraphQL / REST"| PDLTM
```

Full dokumentasjon med kildebevis, avhengighetsmatrise og databaseoversikt:

- [docs/arkitektur/system-arkitektur.md](docs/arkitektur/system-arkitektur.md): systemarkitektur med kildebevis
- [docs/arkitektur/repository-inventory.md](docs/arkitektur/repository-inventory.md): alle 15 repoer og 18 workloads
- [Systemarkitektur i Confluence](https://confluence.adeo.no/spaces/Infotek/pages/823665788/Systemarkitektur)
- [Arkitekturdiagrammer per applikasjon i Confluence](https://confluence.adeo.no/spaces/Infotek/pages/823665777/Arkitekturdiagrammer+per+applikasjon)

Oppdater dokumentasjonen i samme PR når du endrer integrasjoner, databaser eller større versjoner i et team-repo.

## Kom i gang (ny maskin / ny utvikler)

```bash
gh repo clone navikt/infotek-parent
cd infotek-parent
make setup      # installer verktøy (brew, java, gh-cli, nais-cli)
make git-clone  # klon alle team-repos til ./repos/
```

> **Forutsetter** at `gh` er installert og autentisert (`gh auth login`).
> Alternativt hvis SSH er satt opp: `git clone git@github.com:navikt/infotek-parent.git`

`make setup` installerer:
- `yq`, `git`, `gh`, `maven`, `pnpm` — grunnverktøy
- `nais/tap/nais` — Nais CLI
- `temurin` — Java JDK
- `copilot-cli` — GitHub Copilot CLI
- `navikt/tap/cplt` — sandbox for GitHub Copilot CLI
- `navikt/tap/nav-pilot` — Nav Pilot AI-assistent

Setup kan også konfigurere cplt for Maven/Testcontainers, Docker Compose,
pnpm/Playwright og lokale utviklingstjenester. Maskinspesifikke tillatelser
legges i `~/.config/cplt/config.toml`, mens prosjektets `.cplt.toml` må
godkjennes med `cplt trust`. Les Linux-advarslene i
[`docs/onboarding.md`](docs/onboarding.md) før du godkjenner Docker eller
ubegrenset localhost.

For lokal Maven- og npm/pnpm-bruk mot GitHub Packages kjører du
`make setup-github-packages`. Kommandoen setter opp `~/.npmrc` og
`~/.m2/settings.xml` med miljøvariabelreferanser. Den varsler også hvis
`~/.npmrc`, `~/.m2/settings.xml` eller `~/.zshrc` har et token lagret direkte.
Maven krever at `MAVEN_USERNAME` er satt, og at `MAVEN_PASSWORD` er satt eller
at du bruker `GH_TOKEN=1` for å hente passordet fra GitHub CLI i nye
macOS/zsh-shell. `make setup` tilbyr begge valg. Se
[onboarding](docs/onboarding.md#5-autentisering-mot-github-packages)
for eksempler og krav til `read:packages`.

```
make help
```

### Repo-administrasjon

| Kommando | Beskrivelse |
|----------|-------------|
| `make git-clone` | Klon alle repos fra `repos.yaml` til `./repos/` (krever `make setup` først) |
| `make git-fetch` | `git fetch` på alle repos |
| `make git-pull` | `git pull` på alle repos |
| `make git-default` | Switch til default branch + pull alle repos |
| `make git-update` | Vis status og spør om trygg checkout til default branch og `pull --ff-only` for parent og managed repos |
| `make git-status` | Vis branch, status, merget/PR-ikoner og parent POM-versjon for alle repos |
| `make git-prune-merged [DRY_RUN=1]` | Bytt til default branch og slett lokale merged branches som ikke er foran upstream (skipper dirty repos) |
| `make mvn-versions` | Vis Maven-versjoner (Java, Kotlin, parent POM…) på tvers |
| `make pnpm-versions` | Vis frontend-versjoner (Node, pnpm, Aksel) på tvers |
| `make gh-add-repo ORG=navikt REPO=ny-app` | Registrer nytt repo i `repos.yaml` |
| `make idea-sync-maven` | Synk `.idea/misc.xml` slik at IntelliJ ser alle Maven-repos i `repos/` som moduler (kjøres automatisk av `make git-clone`) |
| `make setup-github-packages [GH_TOKEN=1]` | Sett opp GitHub Packages for npm/pnpm og Maven, og varsle om tokens som er lagret direkte |

> **IntelliJ:** Maven-modullisten i `.idea/misc.xml` synkes automatisk hver gang du kjører `make git-clone`. Kun `managed: true`-repos i `repos.yaml` med en `pom.xml` tas med. Åpne prosjektet i IntelliJ og trigg «Reload All Maven Projects» (Maven-panelet) om modulene ikke dukker opp automatisk.

### Logging-agent

`logging-agent` er en midlertidig arbeidsflyt. Den gjelder bare repoer med
`managed: true` og skal fjernes når alle repoene er ferdig gjennomgått.
Orchestratoren kjører repoets testkommando automatisk etter en vellykket
agentkjøring, og lagrer testkommando, exit-kode, branch, `HEAD` og diff-hash i
`docs/logging-agent-test-results.json`.

| Kommando | Beskrivelse |
|----------|-------------|
| `make logging-agent ALL=1 DRY_RUN=1` | Vis alle managed-repoer uten å endre dem |
| `make logging-agent REPO=navn APPLY=1` | Opprett branch og kjør agenten for ett repo |
| `make logging-agent ALL=1 APPLY=1` | Kjør agenten på alle managed-repoer etter eksplisitt valg |
| `make logging-agent REPO=navn APPLY=1 CREATE_PR=1` | Start PR-flyten bare for repoet som passerte kjøringen |

En full kjøring krever `ALL=1`. En eksisterende logging-branch blokkerer ny
kjøring til den er gjennomgått manuelt. Agent og tester har tidsavbrudd, og
statusrapporten skiller mellom agentfeil, testfeil og endringer klare for review.

Statusrapporten ligger i `docs/logging-agent-status.md`.

### Observability

`observability.py` sjekker alle repoer med `managed: true`. Den skiller mellom
GCP-frontender, FSS-frontender og Java-backender. FSS-frontender får ikke
browser-instrumentering.

Standarden følger historisk-pensjon og infotrygd-hentsaksliste. Migratoren gjør
dette automatisk:

- legger til `@nais/apm` i GCP-frontender, men nedgraderer aldri en nyere versjon
- setter `app` og `namespace` i `init()`, slik at telemetrien ikke havner på
  `unknown-app`. Appnavnet hentes fra Nais-manifestet
- godtar eksisterende `@nais/apm`-init i en annen modul enn `observability.ts`
- fjerner gammel frontend-logging med `loglevel-plugin-remote`, kallet i
  entrypoint og den ubeskyttede `/api/frontendLogger`-controlleren med tester
- aktiverer Nais auto-instrumentering for Java-workloads og fjerner Elastic som
  loggdestinasjon
- oppretter `alerts.yaml` (`PrometheusRule`) ved siden av Nais-manifestene med
  varsler for nedetid, restarter, 5xx-rate og feillogger, og legger fila til
  `RESOURCE` i prod-deploy (dev-deploy for repoer uten prod). Legg til
  `SKIP_ALERTS=1` på make-kommandoen, eller `--skip-alerts` på skriptet, for
  å la varsler være urørt

Disse funnene må vurderes manuelt: egen MDC- eller callId-kode, feilsvar med
`callId` eller `MDC.get("traceId")`, gamle `nais.io`-`Alert`-ressurser og
gammel logging som brukes på andre måter enn et enkelt kall. Spring Boot 4 uten
Micrometer Tracing-autokonfigurasjon gir tom `traceId` i MDC. Bruk derfor
`Span.current()` fra Nais-agenten i feilsvar. Auditlogg, forretningsmetrikker,
fallbacks og korrelasjonsheadere endres ikke automatisk.

Varslene går til Slack-kanalen som er satt for namespacet i Nais Console. For
`infotek` og `historisk` skal kanalen være `#infotek-sheriff`.

For frontender som bruker GitHub Packages, rapporterer migratoren workflow-steg
som installerer pakker (`install`, `ci`, `add` og lignende) uten `NODE_AUTH_TOKEN`.
`pnpm run` og andre script-kjøringer trenger ikke token.

`@nais/apm` ligger i GitHub Packages. Sett `NODE_AUTH_TOKEN` til et token
med `read:packages` før migratoren oppdaterer lockfiler.
Når skriptet oppretter en Vitest-test for observability, legger det også til
`vitest` i `devDependencies` og oppdaterer lockfilen. Kjør
`make observability-apply REPO=navn` på nytt fra en ren feature-branch hvis
testen allerede finnes, men avhengigheten mangler.
Kjør `make setup-github-packages` for å koble lokal npm/pnpm-bruk til
eksisterende GitHub CLI-innlogging. Kommandoen setter også opp Maven.
Automatiseringen støtter macOS med zsh. Andre shell og plattformer må sette
`NODE_AUTH_TOKEN` manuelt.

| Kommando | Beskrivelse |
|----------|-------------|
| `make observability-check` | Sjekk alle managed repoer uten å endre filer |
| `make observability-status` | Skriv status som JSON lines |
| `make observability-apply REPO=navn` | Oppdater ett eksisterende repo og lockfil |
| `make observability-init REPO=navn` | Klargjør observability i et nytt repo |

`observability-apply` og `observability-init` krever en ren feature-branch i
underrepoet. En feature-branch i parent-repoet er ikke nok. Skriptet blokkerer
default branch og detached HEAD før det endrer filer, og oppretter ikke branches.

Kjør først `make git-update` selv og avklar eventuelle avvik. Fra parent-mappen,
med underrepoet på oppdatert default branch og uten lokale endringer:

```bash
git -C repos/historisk-tidsbegrenset-uforestonad switch -c chore/observability
python3 scripts/observability.py --repo historisk-tidsbegrenset-uforestonad
make observability-apply REPO=historisk-tidsbegrenset-uforestonad
```

Bytt repo-navnet for andre repoer. Gjennomgå sjekkresultatet før du kjører apply,
og gjennomgå diffen og kjør relevante tester etterpå. Hvis branchen allerede
finnes, kontroller den før du bytter til den eller velger et annet branch-navn.

### Masseoppdateringer

| Kommando | Beskrivelse |
|----------|-------------|
| `make git-multi-commit MSG="chore: ..."` | Commit staged endringer i alle repos med samme melding |
| `make git-push-all` | Push alle repos som er foran remote |
| `make pr-lag BRANCH=navn` | Lag PRer for alle repos på feature-branch |
| `make mvn-update-kotlin VERSION=2.x.y` | Bump `kotlin.version` i alle repos + lager PRer |
| `make pnpm-update-npmrc` | Synkroniser `.npmrc` til teamstandard + lager PRer |
| `make pnpm-install` | Kjør `pnpm install` i alle frontend-mapper på tvers av repos |
| `make pnpm-detach-frontend-config` | Velg ett eller flere managed frontend-repoer og fjern avhengigheten til parent-konfigurasjonen lokalt |

`make pnpm-detach-frontend-config` viser en valgmeny og ber om bekreftelse før den
endrer filer. Bruk `REPO=<navn>` for ett repo uten valgmeny, `DRY_RUN=1` for
forhåndsvisning og `YES=1` for kjøring uten bekreftelse. Kommandoen legger
gjeldende Biome- og TypeScript-standard fra `platform/pnpm/` inn i frontend-appen,
bevarer lokale overstyringer og fjerner `@navikt/infotek-frontend-config` fra
konfigurasjonen. Den sletter eventuell `package-lock.json`, regenererer
`pnpm-lock.yaml` fra bunnen, flytter bort gammel `node_modules` og kjører
`pnpm install` og `pnpm run build`. Ved feil får du tilbake de gamle lockfilene
og `node_modules`. En ny lockfil kan oppdatere andre avhengigheter enn den
delte pakken, og parent-standarden kan endre lint- og TypeScript-regler.
Gjennomgå diffen og kjør appens tester før du publiserer selv. Kommandoen
endrer ikke `repos.yaml`, backend eller Git-branch og lager ikke commit,
push eller pull request.

### PR-behandling

| Kommando | Beskrivelse |
|----------|-------------|
| `make pr` | Behandle PRer interaktivt — velg modus ved oppstart (alle, dependabot, mine, andres…) |
| `make review` | PR-behandler med felles lagret/fersk PR-rapport, sheriff-lignende tabell, uten bot som standard og direkte filtre for forfatter eller titler med flere PR-er, samt eget sorteringsvalg for repo, forfatter, tittel eller branch |
| `make sheriff` | Prioritert, tilstandsbasert behandling av bot-PRer; bruker samme PR-rapport som review |
| `make sheriff-report` | Hent en samlet sårbarhetsrapport for alle managed-repoer til `tmp/sheriff-report.json` |
| `make sheriff-report-view` | Vis lagret sårbarhetsrapport uten nye API-kall |
| `make pr-lag` | Lag PRer interaktivt — velg repos, tittel og body |
| `make pr-rerun` | Rerun feilede CI-sjekker på åpne PRer |

Valg per PR: `[a]` Godkjenn · `[b]` Godkjenn+auto-merge (Dependabot) · `[m]` Merge · `[u]` Update-branch · `[r]` Rerun CI · `[p]` Artifakter · `[v]` Åpne · `[s]` Skip · `[n]` Neste repo

Ved oppstart av `make review` og `make sheriff` velges standard rapportvalg
automatisk etter 10 sekunder: lagret tabell når rapporten er yngre enn 15
minutter, ellers ny rapport.

Review- og sheriff-tabellene viser samme antall åpne GitHub-varsler med
kritisk og høy alvorlighetsgrad per repository som `GH C/H`, og Nais sin
workload-oppsummering som `Nais C/H`. Nais-sårbarheter er en separat kilde og
blandes ikke inn i GitHub-tallene. `-/-` betyr at Nais-data ikke var
tilgjengelige for repoet.

Hvis Nais krever innlogging, velg `[l] Logg inn i Nais nå`. Dette kjører
`nais login --nais` og prøver Nais-oppslagene igjen. Alternativt velger du
`[s] Fortsett uten Nais-oppslag`; da fortsetter rapporten med GitHub-data.
Hvis Nais CLI mangler, tilbys bare å fortsette uten Nais eller avslutte.

Sheriff viser først en kandidatabell med prioritert rekkefølge og antall åpne
kritiske og høye sikkerhetsvarsler per repository, før behandlingsrunden
starter. Tabellen avkorter titler for å holde én rad per kandidat i smale
terminaler.

Når en ny fellesrapport hentes, viser rapportvinduet ferdige repoer i en
tabell og alle kommandoer for aktivt repo. Kommandoene merkes med fremdrift,
for eksempel `Kommando 1/5`, og visningen tømmes når neste repo starter.
Etterpå viser `make sheriff` kandidatabellen og valget
`[s] Start review i prioritert rekkefølge`.

Begge PR-tabellene har `[o] Vis sammendragsrapport`. Den viser den lagrede
Nais-, GitHub- og repositoryoppsummeringen fra samme rapport og har
`[b] Tilbake` til gjeldende tabell.

Konfig i `config.json`: `diff_max_lines`, `merge_strategy`, `skip_repos`, `dependabot_skip_repos`, artifact-mønstre.

### Publisering

| Kommando | Beskrivelse |
|----------|-------------|
| `make mvn-release VERSION=1.0.0` | Publiser ny versjon av Maven parent POM |
| `make pnpm-release VERSION=1.0.0` | Publiser ny versjon av `@navikt/infotek-frontend-config` |

### Typisk arbeidsflyt for endringer på tvers

```bash
# 1. Sørg for kjent starttilstand
make git-update

# 2. Gjør endringen i berørte repos
# 3. Stage filene
git -C repos/mitt-repo add .github/dependabot.yml

# 4. Commit på tvers
make git-multi-commit MSG="chore: legg til dependabot.yml"

# 5. Push
make git-push-all

# 6. Lag PRer
make pr-lag
```

`make git-update` inkluderer parent-repoet og alle `managed: true`-repos. Den fetcher remote og viser lokale/utrackede endringer, divergens, lokale commits foran remote, detached HEAD eller manglende kloner med forslag til manuell håndtering. Den spør om brukeren vil bytte repoer til default branch og oppdatere med `pull --ff-only` når det er trygt. Den gjør aldri commit, push, merge, rebase eller overskriver lokale endringer, og er ikke en sperre for videre arbeid.

Før AI gjør endringer skal den sjekke status og spørre brukeren om `make git-update` skal kjøres. Brukeren kan avslå og fortsette med eksisterende branch- og repo-status.

## Struktur

```
infotek-parent/
├── repos.yaml              # kilde til sannhet — alle team-repos
├── Makefile                # alle kommandoer
├── config.json             # konfig for scripts (diff, merge-strategi, skip-repos)
├── ai/
│   └── AGENTS.md           # AI-oversikt over teamets repos og konvensjoner
├── .github/
│   ├── copilot-instructions.md
│   ├── copilot-review-instructions.md
│   ├── dependabot.yml
│   └── workflows/
│       ├── publish-parent-pom.yml
│       └── publish-frontend-config.yml
├── docs/
│   ├── onboarding.md
│   ├── arkitektur/          # systemarkitektur, Mermaid og repo-inventar
│   └── confluence/          # HTML og Gliffy for publisering i Confluence
├── platform/
│   ├── maven/
│   │   └── pom.xml         # Maven parent POM — arver spring-boot-starter-parent
│   ├── npm/
│   │   └── .npmrc          # teamstandard for npm/pnpm
│   └── pnpm/
│       ├── package.json    # @navikt/infotek-frontend-config
│       ├── tsconfig.base.json
│       └── biome.base.json
├── scripts/
│   ├── pr-behandle.py      # interaktiv PR-behandler på tvers av repos
│   ├── vis-artifakt.py     # last ned og vis CI-artifakter fra GitHub Actions
│   ├── gen-agents.py
│   ├── fmt-table.py
│   └── merge-npmrc.py
└── repos/                  # alle klonede team-repos (gitignored)
```

## Legg til et nytt repo

```bash
make gh-add-repo ORG=navikt REPO=min-app DESC="Beskrivelse av appen"
```

Dette oppdaterer `repos.yaml` og regenererer `ai/AGENTS.md` automatisk.

> **Merk:** Alle Makefile-targets (`git-fetch`, `git-pull`, `git-status`, `mvn-versions`, `git-clean-branches` osv.) kjøres kun på repos med `managed: true` i `repos.yaml`. Umanagede repos røres ikke.

<!-- AUTO-GENERATED:README-REPOS START -->

## Teamets repos

### 🟦 `infotek` — [Nais Console](https://console.nav.cloud.nais.io/team/infotek)

| Repo | Beskrivelse | Miljøer | Nais |
|------|-------------|---------|------|
| [infotek-minimum-kontrollrammeverk](https://github.com/navikt/infotek-minimum-kontrollrammeverk) | Infotek minimum kontrollrammeverk | dev-gcp, prod-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/infotek/app/dev-gcp/infotek-minimum-kontrollrammeverk) · [prod-gcp](https://console.nav.cloud.nais.io/team/infotek/app/prod-gcp/infotek-minimum-kontrollrammeverk) |
| [infotekportalen](https://github.com/navikt/infotekportalen) | Intern portal med lenker til Infotek-teamets applikasjoner | dev-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/infotek/app/dev-gcp/infotekportalen) |
| [infotek-statistikk](https://github.com/navikt/infotek-statistikk) | Infotrygd statistikk  faste uttrekk for å lage månedsrapport. | dev-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/infotek/app/dev-gcp/infotek-statistikk) |
| [infotrygd-the-final-countdown](https://github.com/navikt/infotrygd-the-final-countdown) | En nedtelling mot slutten av Infotrygd.  Infotrygd har fulgt oss i mange år, men nå nærmer systemets siste kapittel seg. Infotrygd – The Final Countdown viser hvor mye tid som gjenstår før systemet tas ut av drift.  Her kan vi følge nedtellingen dag for dag – helt til siste sekund. 🚀  It’s the final countdown… 🎶 | dev-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/infotek/app/dev-gcp/infotrygd-the-final-countdown) |
| [infotek-personkort](https://github.com/navikt/infotek-personkort) ⚠️ | Oppslagsløsning for IP_90 personkort | — | — |
| [genie](https://github.com/navikt/genie) | Genie er en saksbehandling app. | — | — |

### 🟧 `infotrygd` — [Nais Console](https://console.nav.cloud.nais.io/team/infotrygd)

| Repo | Beskrivelse | Miljøer | Nais |
|------|-------------|---------|------|
| [infotek-databaseuttrekk](https://github.com/navikt/infotek-databaseuttrekk) | Applikasjon for å hente ut bruksdata av infotrygdrutiner | prod-fss, prod-gcp | [prod-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-fss/infotek-databaseuttrekk) · [prod-gcp](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-gcp/infotek-databaseuttrekk) |
| [infotrygd-brukeroppslag](https://github.com/navikt/infotrygd-brukeroppslag) | Intern app for brukerstøtte | dev-fss, prod-fss, dev-gcp, prod-gcp | [dev-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/dev-fss/infotrygd-brukeroppslag) · [prod-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-fss/infotrygd-brukeroppslag) · [dev-gcp](https://console.nav.cloud.nais.io/team/infotrygd/app/dev-gcp/infotrygd-brukeroppslag) · [prod-gcp](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-gcp/infotrygd-brukeroppslag) |
| [infotrygd-feed-proxy-v2](https://github.com/navikt/infotrygd-feed-proxy-v2) | — | dev-fss, prod-fss | [dev-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/dev-fss/infotrygd-feed-proxy-v2) · [prod-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-fss/infotrygd-feed-proxy-v2) |
| [infotrygd-hentsaksliste](https://github.com/navikt/infotrygd-hentsaksliste) | Erstatter oppslag via bussen mot Infotrygd | dev-fss, prod-fss | [dev-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/dev-fss/infotrygd-hentsaksliste) · [prod-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-fss/infotrygd-hentsaksliste) |
| [infotrygd-replikering](https://github.com/navikt/infotrygd-replikering) | Grafana status for replikering av Infotrygd data | dev-fss, prod-fss | [dev-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/dev-fss/infotrygd-replikering) · [prod-fss](https://console.nav.cloud.nais.io/team/infotrygd/app/prod-fss/infotrygd-replikering) |
| [infotrygd-facade](https://github.com/navikt/infotrygd-facade) ⚠️ | — | — | — |

### 🟩 `historisk` — [Nais Console](https://console.nav.cloud.nais.io/team/historisk)

| Repo | Beskrivelse | Miljøer | Nais |
|------|-------------|---------|------|
| [historisk-avstandskalkulator](https://github.com/navikt/historisk-avstandskalkulator) ⚠️ | historisk-avstandskalkulator | — | — |
| [historisk-gravferdkalkulator](https://github.com/navikt/historisk-gravferdkalkulator) ⚠️ | Kalkulator for å regne ut stønad til gravferdsstønad og båretransport | — | — |
| [historisk-exodus](https://github.com/navikt/historisk-exodus) | — | dev-fss, prod-fss | [dev-fss](https://console.nav.cloud.nais.io/team/historisk/app/dev-fss/historisk-exodus) · [prod-fss](https://console.nav.cloud.nais.io/team/historisk/app/prod-fss/historisk-exodus) |
| [historisk-pensjon](https://github.com/navikt/historisk-pensjon) | Oppslag på historiske pensjonsdata fra Infotrygd | dev-gcp, prod-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/historisk/app/dev-gcp/historisk-pensjon) · [prod-gcp](https://console.nav.cloud.nais.io/team/historisk/app/prod-gcp/historisk-pensjon) |
| [historisk-regnskap](https://github.com/navikt/historisk-regnskap) | Oppslag på historiske regnskapsdata fra Infotrygd | dev-gcp, prod-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/historisk/app/dev-gcp/historisk-regnskap) · [prod-gcp](https://console.nav.cloud.nais.io/team/historisk/app/prod-gcp/historisk-regnskap) |
| [historisk-tidsbegrenset-uforestonad](https://github.com/navikt/historisk-tidsbegrenset-uforestonad) | Oppslag på historiske data fra Infotrygd for tidsbegrenset uførestønad, rehabiliteringspenger, attføring | dev-gcp, prod-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/historisk/app/dev-gcp/historisk-tidsbegrenset-uforestonad) · [prod-gcp](https://console.nav.cloud.nais.io/team/historisk/app/prod-gcp/historisk-tidsbegrenset-uforestonad) |
| [historisk-riddler](https://github.com/navikt/historisk-riddler) ⚠️ | historisk-riddler: Beregninger av gamle infotrygdytelser | — | — |
| [historisk-valutakalkulator](https://github.com/navikt/historisk-valutakalkulator) ⚠️ | Valutakalkulator som viser historiske vekslingskurser. | — | — |
| [historisk-avgiftssystem](https://github.com/navikt/historisk-avgiftssystem) ⚠️ | — | dev-gcp, prod-gcp | [dev-gcp](https://console.nav.cloud.nais.io/team/historisk/app/dev-gcp/historisk-avgiftssystem) · [prod-gcp](https://console.nav.cloud.nais.io/team/historisk/app/prod-gcp/historisk-avgiftssystem) |

<!-- AUTO-GENERATED:README-REPOS END -->
