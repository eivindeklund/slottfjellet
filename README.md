<!-- markdownlint-disable -->
# Om hvordan endre disse sidene

Merk: Sidene er satt opp for å være lette å jobbe med, inkludert at vi har
versjonskontroll som gjør at flere av oss kan jobbe med dem samtidig uten å
tråkke hverandre på tærne.  Det er derfor viktig at ikke noen bare går inn og
endrer på siten uten å bruke alt dette; endringene deres vil bli overskrevet av
de som bruker dette.

## Om eleventy (bruk og opplasting)

Vi bruker eleventy for å slippe repetere biter med meny etc.  Den lager en
statisk site, men har templating for å gjøre det lett for oss å utvikle uten å
repetere mye overalt. Her er hvordan gjøre ting med siten for å
installere/bygge/laste opp; template-system og struktur er dokumentert nedenfor.


## Utviklings-kommandoene

**Førstegangs oppsett**

1. Installer `npm` og `git` hvis du ikke har dem.
2. Hvis du ikke gjør utvikling på ting som er lagret på Github allerede:
    1. Installer [github cli](https://github.com/cli/cli#installation)
    2. Følg instruksjonene  [om hvordan sette opp github-autentisering via `gh cli`](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git#github-cli).  De skal si noe a la 
       * In the command line, enter `gh auth login`, then follow the prompts.
       * When prompted for your preferred protocol for Git operations, select HTTPS.
       * When asked if you would like to authenticate to Git with your GitHub credentials, enter Y
       * For more information about authenticating with GitHub CLI, see [`gh auth login`](https://cli.github.com/manual/gh_auth_login).

3. Installer [eleventy](http://11ty.dev):

```shell
npm install @11ty/eleventy
```

**Oppsett for hvert "workspace" (du kan ha fler på en maskin)**

Lag et workspace med koden:

```sh
# Sjekk ut koden
$ git clone https://github.com/eivindeklund/slottfjellet
$ cd slottfjellet
$ cp dotenv.example .env
# .env inneholder passord etc.  Du må få dem fra noen som vet hva de er;
# ihvertfall Daniel og Eivind har dem.
$ $EDITOR .env
```

Hvis du har gjort oppsettet ovenfor kan du hente endringer andre har gjort siden sist ved å
kjøre 

```sh
$ git pull
```

Hent andres endringer før hver gang du skal gjøre endringer!

Sett igang server for å kunne teste endringer:

```sh
$ npx @11ty/eleventy --serve --port=8080
```

Gå til http://localhost:8080/; når du endrer noe i kildefilene vil det stort
sett øyeblikkelig dukke opp her.  Det kan noen ganger være noe caching i veien;
hvis endringer ikke dukker opp, press Ctrl-Shift-R (på Linux/Windows) eller
⌘-Shift-R (på Mac).

> Hvis du skal ha flere kopier av siten oppe samtidig (fra forskjellige
> workspaces) må du bruke forskjellig port til hver av dem.

Se nedenfor for hvor de forskjellige filene du kan endre er (oftest `src/*.html`
og `src/_include/*.html`).

Når du er ferdig med å gjøre endring trenger du lagre dem i git lokalt, sende
dem til github, og kjøre et script for å legge dem ut.  Jeg foretrekker å bruke
den integrerte git-støtten i [VS Code](https://code.visualstudio.com/download)
(gratis, lett å installere på Linux, Mac og Windows).  Hvis du bruker den får du
en greie du kan klikke på på venstre side som ser ca sånn ut:

![The VSCode git button](docs/vscode-git-button.png)

Deretter skriver du beskrivelse og trykker "⬆Commit & Push".  Dette kan også
gjøres fra kommandolinje men er litt fumlete; kommandoene du leter etter er som
regel `git add`, `git commit` og `git push`, med `git mv` og `git rm` for
flytting og fjerning.

Når du er ferdig med å endre og commit'e og pushe, kan du legge ut websiden.

Da må du først bygge den:

```sh
$ npx @11ty/eleventy
```

Dette skriver hele siten til  `_site`, akkurat som det skal lastes opp (som
`bin/deploy.sh` gjør.)

Deretter kan du sende den til å bli aktiv:

```sh
# Hent andres endringer, så du sikrer at du ikke sletter noen endringer.
$ git pull
$ ./bin/deploy.sh
```

NOTE: Hvis du får en feil fra dette om manglende "hostkey", prøv å gjøre ssh til
brukeren/hosten først.  Skriv ```ssh USER@HOST``` fra SLOTTSFJELLET_URL (se på
`.env` og `dotenv.example`); når du får spørsmål om å koble deg til svar "yes",
og press Ctrl-C når du blir spurt om passord.

Deploy vil sjekke at alt er bygd riktig og at alt er riktig med git,
ta en datert backup av den live siten lokalt (til `_backup/`), laste backupen
opp til `slottsfjellet-backups` på hosting, og til slutt laste opp selve siten.

Deploy har en del kommandolinje-switcher som kan brukes til å droppe sjekker eller
kjøre gjennom alt "som test" etc.  For å se hva som er av switcher kjør

```sh
$ ./bin/deploy.sh --help
```

## Filstruktur og includes

Alt som skal ut på websiden kommer fra `src/` - det som ikke er i `src/` er
infrastruktur.

Fil eller dir | Innhold
---|---
`bin/` | For små-programmer/scripts som hjelper oss vedlikeholde.
`bin/deploy.sh` | For å kopiere hele siten til FTP.  Kjør `./bin/deploy.sh --help` for å se mer muligheter.
`.env` | Sett variabler som trengs for å kunne laste opp.  Du må få disse fra noen som har tilgang.
`.eleventyignore` | For å [sette opp filer som ikke skal kopieres/prosesseres](https://www.11ty.dev/docs/ignores/).  Per idag brukes den bare så vi kan legge README.md filer rundt hvor som helst uten at de gjøres om til `README.html`
`.gitignore` | Liste av filer som ikke skal med i versjonskontroll (`git`).
`dotenv.example` | Eksempel for `.env` med kommentarer.
`eleventy.config.js` | Oppsett for kopiering av filer etc.
`README.md` | Denne filen.  Dokumentasjon på struktur, hvordan oppdatere, etc.
`src/` | Input-data for å bygge websiten.  **Alt som skal kopieres herfra må settes opp i `eleventy.config.js`!**
`src/*.md` | Der websidene våre kommer fra :-) (Markdown med container-syntaks, se nedenfor)
`src/_data/` | Greier for eleventy.  Det eneste jeg vet om bruk av er `permalink.js` men jeg antar det finnes mer en kna legge her.
`src/_data/permalink.js` | Eleventy config for hvordan sette opp filnavn.  Per default kopierer eleventy foo.html til foo/index.html så foo.html kan kommes til som slottsfjellet.org/foo, men vi har allerede slottsfjellet.org/foo.html i bruk, så vi må gjøre noe mer oppsett før vi kan skifte format.
`src/_extra_for_root` | Filer som skal kopieres til `/`, utenom `*.html`.  Separert ut for å ha minst mulig rot når en endrer HTML-filene.  `src/_includes` | Filer som inkluderes i de andre filene for å bygge websiten.
`src/_includes/content_body_*.html` | div's med grå bokser som settes inn i forskjellige andre sider.
`src/_includes/head.html` | Innhold til `<head>` i sidene våre.  Tar parameter `title` via `{% render "head.html", title: "En Tittel Her" }` der `En Tittel Her` vanligvis er `Slottsfjellet Spillforening`.
`src/_includes/header.html` | Topp-header på siden, med logo og "Slottsfjellet Spillforening"
`src/_includes/footer.html` | Det som kommer på slutten av siden.  For øyeblikket reklamen med Tabletopbattle, Outland, og Togbutikken.
`src/_includes/nav.html` | Nav-bar.  Kommer så langt alltid sammen med `header.html` så burde inkluderes derfra. Se TODO
`src/_includes/infobox_om_oss.html` | Om oss-box, med HTML-struktur som er litt annerledes enn i `content_body_*.html`.  Burde gjøres om til å ha samme strukture.  TODO
`src/css/brand.css` | Designsystemet: farger, fonter, comic-paneler, knapper, header-navigasjon og skjemafelt.  Lastes før `style.css` på alle sidene.  **Påmeldingsboten (paamelding.slottsfjellet.org) laster også denne filen direkte fra slottsfjellet.org**, så sjekk den før du endrer navn på eller fjerner klasser her.
`src/css/style.css` | Sidelayout (hero, grid, tabeller, karusell) og det gamle temaet.  Lastes etter `brand.css`.

## Markdown og innholdssidene

Innholdssidene er Markdown-filer i `src/*.md`.  De bruker [markdown-it](https://github.com/markdown-it/markdown-it) med følgende utvidelser:

- **[markdown-it-attrs](https://github.com/arve0/markdown-it-attrs)**: legger til HTML-attributter på Markdown-elementer med `{.klasse}`, `{#id}`, `{style="..."}` etc.
- **[markdown-it-bracketed-spans](https://github.com/mb21/markdown-it-bracketed-spans)**: inline `<span>` med attributter: `[tekst]{.klasse}`
- **[markdown-it-container](https://github.com/markdown-it/markdown-it-container)**: navngitte fence-blokker (se nedenfor)

### Container-syntaks og nøsting

Alle sidestrukturene lages med fence-blokker:

```
::: container-navn {valgfrie attributter}
innhold
:::
```

Bruk **flere kolon for ytre containere** enn for indre.  Tomme linjer med bare kolon lukker den innerste åpne containeren med like mange eller færre kolon.  Eksempel på nøsting:

```
::::: ytre
:::: midtre
::: indre
innhold
:::
::::
:::::
```

### Navngitte layout-containere

#### `page-hero` – sidens hero-seksjon

```
::::: page-hero {.ekstra-klasse}   ← eller {style="border-color: ..."}

:::: hero-content
[Kicker-tekst]{.kicker}

# Sidetittel {.page-hero__title}

Ingress-tekst her.{.page-hero__lead}

::: cta-row
[Knapp 1](url.html){.btn-primary}
[Knapp 2](url.html){.btn-secondary}
:::
::::

:::: hero-image
![Alt-tekst](/images/...){style="display: block; width: 100%"}
::::

:::::
```

Elementer:
- `page-hero` → `<section class="comic-panel page-hero [ekstra-klasse]">`
- `hero-content` → `<div>` (tekstkolonnen)
- `hero-image` → `<div class="comic-panel" style="margin: 0">` (bildekolonnen)
- `cta-row` → `<div class="cta-row">` (knapperad)

#### `page-grid` – innholdsområde under hero

```
:::: page-grid                                   ← enkel layout
:::: page-grid {.page-grid--sidebar style="..."}  ← sidebar-layout
```

Renders som `<section class="page-grid [ekstra-klasse]" style="margin-top: 28px">`.
Bruk `{.page-grid--sidebar}` for tokolonne-layout med sidebar.

#### `panel` – innholdsboks

```
::: panel
## Overskrift

Innhold her.
:::

::: panel {style="background: var(--accent-yellow)"}
Gul variant.
:::
```

Renders som `<article class="comic-panel"><div class="panel-body [attrs]">`.
Attributter (f.eks. bakgrunnsfarge) settes på `panel-body`.

#### `highlight-box` – uthevet boks

```
:::: highlight-box
**Viktig tekst** her.
::::
```

Renders som `<div class="highlight-box">`.

#### `split-callout` – kolonnegrid med kort

```
:::: split-callout

::: detail-card
### Korttittel
Innhold.
:::

::: detail-card
### Korttittel
Innhold.
:::

::::
```

`split-callout` → `<div class="split-callout">`, `detail-card` → `<div class="detail-card">`.

#### `rule-note` – regelnotat

```
:::: rule-note
Regelforklaring eller notat som skiller seg ut.
::::
```

Renders som `<div class="rule-note">`.

#### `number-grid` – grid med numre

```
:::: number-grid

::: detail-card
### Tittel
**Verdi**
:::

::::
```

Renders som `<div class="number-grid">`.

#### `library-entry` – spillbibliotek-oppføring

```
::: library-entry Spilltittel
Beskrivelse av spillet.

2-4 spillere · 30-60 minutter · kompleksitet 2/5{.library-meta}
:::

::: library-entry Åpen oppføring {open}
Denne er åpen som standard (details open-attributt).
:::
```

Renders som `<details class="comic-panel library-entry"><summary>Spilltittel</summary><div class="panel-body">`.
`{open}` i info-strengen legger til `open`-attributtet på `<details>`.

### Generiske HTML-element-containere

Bruk disse som fallback når ingen navngitt container passer:

| Syntax | Output |
|--------|--------|
| `::: div {.klasse}` | `<div class="klasse">` |
| `::: section {.klasse}` | `<section class="klasse">` |
| `::: article {.klasse}` | `<article class="klasse">` |
| `::: aside` | `<aside>` |

Attributter fra `{...}` settes direkte på elementet.

### Tips for attributter

- **Klasse på avsnitt**: `tekst her.{.klasse}` (direkte på slutten, uten linjeskift)
- **Klasse på liste**: skriv `{.klasse}` på egen linje rett etter listen (uten blanklinje)
- **Klasse på overskrift**: `## Tittel {.klasse}`
- **Inline span**: `[tekst]{.klasse}` → `<span class="klasse">tekst</span>`

Includes brukes som følger:

1. Putt en fil for inkludering i `src/_includes/et_navn.html`.  Dette kan være
   en straight fil, eller den kan includere mer ting for inkludering eller
   ekspandering.  (Teknisk sett er dette en template i liquid-format.)
2. Putt `{% render "et_navn.html" }` eller `{% render "et_navn.html", en_variabel: "en verdi" }` der du vil inkludere.
3. Putt `{{ en_variabel }}` der du vil legge inn verdien.



## Nav-meny og hvordan legge til sider i den

Nav-menyen viser hvilken side som er aktiv via CSS; "linken" til den aktive
siden blir bold, svart og kan ikke klikkes på.

Dette fungerer via tre ting tilsammen:

* Hver side har en CSS-klasse `<side>-page` på `body` som sier hvilken side en er i.  For `ttt.html` (Tønsberg TableTop) er det `<body class="ttt-page">`, etc.
* Hver link i nav'en har en CSS-classe `<side>-link` som sier hvilken side den hører til.  For linken til `ttt.html` er det `<div class="nav-item gray-box ttt-link">`
* I `style.css` er det en CSS-selektor som velger kombinasjonen `.<blah>-page .<blah>-link` og skifter stilen.

Alle disse må endres sammen hvis en skal legge til en ny side.

Bakgrunn:

> Vi prøver unngå for mye Javascript for å ikke måtte vedlikeholde noe komplisert.
>
> Per oktober 2025 har ikke ren CSS noe som lar oss gjøre dette med mindre
> repetisjon enn det ovenfor. `:local-link` er i draft men ikke implementert noe
> sted, og det er ingen måte å gjøre prefix match mellom to css-regler (så vi
> kan ikke matche foo-page og foo-link uten å liste det for hånd.)
>
> Vi kunne brukt eleventy til å gjøre dette i det HTML blir skrevet om, men det ville
> gjøre det mye vanskeligere å gå tilbake til manuell endring hvis vi skulle
> måtte gjøre det.


## Tidssensitive elementer

Vi har Javascript-basert støtte for å få elementer til å dukke opp og forsvinne
ved å tagge dem med `data-show-after` og `data-hide-after`.  Hvis det av en
eller annen grunn skulle trenges en annen tidssone en `Europe/Oslo`, legg til en
`data-timezone`.

Eksempel på bruk:

```html
    <li data-hide-after="2025-12-02T22:00">
      <span class="only-in-index">Tirsdag på Solhaug (juleavslutning): </span
      ><span class="datetime">2. des kl 17:30</span>
    </li>
```

### Debugging av tidssensitive elementer

Skriptet har støtte for å overstyre `now` når du
trenger å feilsøke visning som avhenger av tid ved å sende `&debug_time=en-iso-lignende-tidsstreng`.
Den tolker i tidssonen Europe/Oslo.

Eksempel: `http://slottsfjellet.org/tirsdag.html?debug_time=2025-11-01T15:00:00`

Format: `YYYY-MM-DD` eller `YYYY-MM-DDTHH:mm` (sekunder er valgfrie). Hvis
strengen inneholder en tidssone (Z eller +/-hh:mm) brukes den i stedet.
Elementer som har `data-debug` vil logge synlighetsinformasjon (`time-visibility`)
til konsollen slik at det er lett å se hvilken «now» som ble brukt.

# TODOs

Mulig vi skal endre `./bin/deploy.sh` til å gjøre bygging også istedenfor å bare
sjekke build, og å sette permissions så folk ikke kan endre feil sted.

## Referanser

For mer avansert eleventy-struktur:
https://www.njfamirm.ir/en/blog/eleventy-folder-structure-guide/

# Diverse kommandoer

## png til webp (For Google Forms)

Konverter bilder fra PNG til WebP, passende for tegneseriestil, m/skalering (men vi skal ikke alltid ha skalering, denne var for header til Google Forms):

```shell
magick frivillig-form-header.png -resize 1600x400\^ -gravity center -extent 1600x400 -quality 85 -define webp:lossless=false frivillig-form-header.webp
```

Konverter en haug med bilder til webp:

```shell
for i in *.png; do if [ -f "${i%.png}.webp" ]; then echo "Skipping $i"; else magick "$i" -quality 85 "${i%.png}.webp"; fi; done
```
