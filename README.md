# amundjosefsen.no

Amund Josefsens personlige portefølje og læringsprosjekt. Målet er å etablere en profesjonell digital tilstedeværelse på eget domene og over tid dokumentere praktisk læring innen IT-systemdrift, infrastruktur og cybersikkerhet.

*Personal portfolio and learning project by Amund Josefsen, focused on the journey into IT operations, infrastructure and cybersecurity. The planned website supports Norwegian Bokmål and English.*

## Status

Prosjektet er under utvikling. Eksisterende kode beholdes mens et minimalistisk, skandinavisk design med norsk/engelsk innhold og lys/mørk modus planlegges. Ferdig utdanning, sertifiseringer og erfaring skal ikke oppgis uten godkjenning. Domenet `amundjosefsen.no` er målet for publisering; hosting og produksjonsstatus er ikke verifisert i denne gjennomgangen.

## Teknologi

| Eksisterende (package.json) | Versjon |
| --- | --- |
| Next.js (App Router) | 15.5.4 |
| React / React DOM | 19.1.0 |
| TypeScript | ^5 |
| Tailwind CSS | ^4 |
| Framer Motion | ^12.23.22 |
| ESLint | ^9 |
| Pakkehåndtering | npm |

Dagens layout bruker Inter. Geist Sans/Mono er måltypografi for redesign. `next-intl` (språk) og `next-themes` (tema) er foreslåtte avhengigheter, ikke installert i dokumentasjonsendringen. Vercel er et foreløpig hostingforslag; ingen database eller analyseverktøy er nødvendig for v1.0.

## Kom i gang lokalt

Forutsetter Git, npm og en Node.js-versjon som støttes av prosjektets Next.js-versjon. For eksempel kan Node.js 22 brukes som utgangspunkt; avklar en fast versjon i en senere vedlikeholdsoppgave.

```bash
git clone https://github.com/amundoj/amundjosefsen.no.git
cd amundjosefsen.no
npm ci
npm run dev
```

Åpne [http://localhost:3000](http://localhost:3000). Den eksisterende `package-lock.json` er sporet i Git, selv om den også står i `.gitignore`. Ved installasjonsproblemer: undersøk lockfil og npm/Node-versjon før du regenererer noe; ta eventuelle konfigurasjonsendringer i en egen PR.

| Kommando | Formål |
| --- | --- |
| `npm run dev` | Lokal utviklingsserver |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | TypeScript-sjekk |
| `npm run build` | Produksjonsbygg med eksisterende script |
| `npm start` | Kjør produksjonsbygg lokalt etter build |

Next.js-fontlasting kan kreve nettverkstilgang ved bygg. Ingen miljøvariabler er deklarert som nødvendige i den gjennomgåtte appkoden. Porteføljesiden gjør i dag et klientkall til GitHubs offentlige API.

## Dagens filstruktur

```text
src/app/
├── blog/page.tsx             # Blogg (plassholder)
├── components/NavBar.tsx     # Felles navigasjon
├── kontakt/page.tsx          # Kontaktside (eksisterende plassholder)
├── om/page.tsx               # Om meg (må faktagodkjennes)
├── portfolio/page.tsx        # GitHub-repositorier
├── globals.css               # Nåværende globale stiler
├── layout.tsx                # Rotlayout, Inter og metadata
└── page.tsx                  # Forside
public/                       # Statiske ressurser
```

Fremtidig språkstruktur: `/no` og `/en`, med tilsvarende oversatte undersider. Se DESIGN.md for foreslåtte ruter og håndtering av eksisterende lenker. Disse rutene er ikke implementert ennå.

## Prosjektdokumentasjon

- [AGENTS.md](AGENTS.md) – felles arbeidsregler for AI-assistenter og utvikling.
- [DESIGN.md](DESIGN.md) – målbildet for visuell identitet, innhold, språk, tema og tilgjengelighet.
- [ROADMAP.md](ROADMAP.md) – prioriterte milepæler og godkjenningskriterier.

## Utviklingsflyt

Opprett en egen gren fra `main` for en avgrenset endring. Les dokumentene, bygg og test lokalt, og opprett en pull request med beskrivelse og verifiserte testresultater. For visuelle endringer er skjermbilder nyttige. Ikke merge eller publiser før eieren har gjennomgått endringen.

For dokumentasjonsendringer er gjennomgang av Markdown, lenker og endringslisten normalt tilstrekkelig. For appendringer, kjør lint, typetest og bygg samt relevante manuelle tester. Ikke lagre hemmeligheter, tokens, private profiler eller upubliserte CV-detaljer i dette offentlige repositoriet.

## Publisering

Hosting, DNS og HTTPS konfigureres og verifiseres i en senere milepæl etter at førsteversjonen er klar. Se [ROADMAP.md](ROADMAP.md). Ingen produksjonsinnstillinger endres gjennom dokumentasjonsarbeidet.

GitHub: [amundoj](https://github.com/amundoj) · [Kildekode](https://github.com/amundoj/amundjosefsen.no)
