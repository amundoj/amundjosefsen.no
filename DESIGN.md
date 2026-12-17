# Design — amundjosefsen.no

Dette er målbildet for neste versjon, ikke en beskrivelse av dagens neonpregede grensesnitt. Designet skal være minimalistisk, skandinavisk, personlig og tidløst. Porteføljen skal kunne utvides uten å skifte identitet.

## Visuell identitet

- Lys, nøytral flate, tydelig typografi og generøse mellomrom. Mørk modus er like gjennomarbeidet.
- Navnet «Amund Josefsen» er merkevaren. En enkel tekstlogo som «amund.» er et mulig forslag, ikke et krav.
- Bruk blått som diskret funksjonell aksent, ikke som dekorativ neon. Unngå glassmorfisme, hacker-effekter, glød, store gradienter, overflødige kort og stockbilder uten kontekst.
- Ingen tomme seksjoner, kunstige kompetanseprosenter, fiktive tall, sertifiseringsmerker eller dekorative statusindikatorer.

### Semantiske fargetokens

| Token | Lys | Mørk |
| --- | --- | --- |
| Canvas | `#FAFAFA` | `#111111` |
| Surface | `#FFFFFF` | `#1C1C1C` |
| Text | `#171717` | `#FAFAFA` |
| Muted text | `#737373` | `#A3A3A3` |
| Divider (dekorativ) | `#E5E5E5` | `#333333` |
| Accent / focus | `#2563EB` | `#93C5FD` |

Implementer som semantiske CSS-variabler som deles av komponentene. Svake skillelinjer er ikke tilstrekkelig som eneste indikator for et inputfelt eller fokus. Kontroller kontrast i faktiske kombinasjoner før lansering (WCAG 2.2 AA som mål: 4,5:1 for vanlig tekst og 3:1 for stor tekst og nødvendige ikke-tekstlige kontroller). Bruk underlinje eller annet tydelig signal på lenker; farge skal ikke være eneste informasjonsbærer.

### Typografi og layout

- Geist Sans: overskrifter, navigasjon og brødtekst. Geist Mono: kode og relevante tekniske metadata. Begge med trygge systemfont-fallbacks.
- H1: ca. 40–64 px, responsiv; H2: 24–32 px; brødtekst: 16–18 px med linjehøyde 1,6. Metadata minst 14 px der den er nødvendig.
- 4/8-punkts avstandssystem (4, 8, 16, 24, 32, 48, 64, 96 px). Sidepadding 20–24 px på mobil og 32–48 px på større skjermer.
- Maksimal innholdsbredde ca. 960 px; tekstspalter ca. 65–75 tegn. Venstrejustert som standard. Små hjørner (6–8 px), diskrete linjer, minimalt med skygger.
- Mobile first: ingen vannrett scrolling ved 320 px. Navigasjon kan brytes eller samles i tilgjengelig meny; tema- og språkvalg må være synlige og brukbare.
- Interaksjoner: diskrete overganger rundt 150–200 ms. Ingen essensielt innhold skjules av animasjoner; respekter `prefers-reduced-motion`.

## Informasjonsarkitektur

| Norsk (mål) | English (target) | v1.0 |
| --- | --- | --- |
| `/no` | `/en` | Forside med navn, kort introduksjon og prosjektlenke |
| `/no/om-meg` | `/en/about` | Bakgrunn og bekreftede ambisjoner |
| `/no/prosjekter` | `/en/projects` | Egen nettside som første prosjekt |
| `/no/kontakt` | `/en/contact` | Bekreftet GitHub-lenke; andre kanaler kun ved godkjenning |

Blogg, CV og homelab skal være skjult i navigasjonen til det finnes reelt innhold. I implementeringsfasen må eksisterende adresser `/`, `/om`, `/portfolio`, `/blog` og `/kontakt` håndteres bevisst: rotadresse til standardspråk, gamle relevante sider via omdirigering til nye ekvivalenter, og ikke-promoterte sider får en avklart håndtering uten ødelagte lenker. Ingen ruter endres av dette dokumentet.

## Innholdsretning

**Forslag til norsk introduksjon:**

> Amund Josefsen  
> Nysgjerrig på teknologi.  
> Jeg er på vei inn i IT, med interesse for systemdrift, infrastruktur og cybersikkerhet. Her deler jeg prosjekter, praktisk læring og nye ideer etter hvert som jeg utvikler meg.

**English equivalent:**

> Amund Josefsen  
> Curious about technology.  
> I'm working towards a career in IT, with an interest in IT operations, infrastructure and cybersecurity. This is where I share projects, hands-on learning and new ideas as I develop my skills.

Inkluder en lenke til [GitHub-profilen](https://github.com/amundoj) og en kort, ærlig beskrivelse av nettsiden som pågående læringsprosjekt med lenke til kildekoden. Utdanning, erfaring og sertifiseringer publiseres først når Amund har godkjent faktagrunnlaget. Planlagt fagskolesøknad er ikke gjennomført eller påbegynt utdanning.

## Språk, tema og tilgjengelighet

- Norsk Bokmål er foreslått standardspråk. Synlig språkvelger med «Norsk» og «English»; behold tilgjengelig ekvivalent side. Direkte lenker med eksplisitt språk skal respekteres.
- `/no` er rutekode; `lang="nb"` beskriver innholdsspråket. Bruk `lang="en"` for engelsk, og oversett metadata og tilgjengelighetstekster.
- Tema: lys, mørk og system. Første besøk følger systemet, eksplisitt valg lagres lokalt; unngå synlig temablink og hydreringsfeil. Husk brukerens språkvalg, uten å overstyre en eksplisitt språklenke.
- Semantisk navigasjon, hopp-til-innhold-lenke, logisk overskriftshierarki, synlig tastaturfokus, aktive navigasjonslenker og beskrivende etiketter. Ikonknapper får tilgjengelige navn.
- Metadata per språk, meningsfulle titler, beskrivelse og korrekt kanonisk URL/alternativspråk ved publisering. Test ved zoom, tastaturbruk, smal skjerm og begge temaer.

## Godkjenningskriterier

- Forsiden forklarer hvem Amund er og retningen hans uten oppdiktede meritter.
- Norsk og engelsk er fullstendige og konsistente; språk- og temavalg fungerer også etter omlasting.
- Navigasjonen inneholder bare fungerende, verdifulle destinasjoner. Ingen falske lenker eller «kommer snart»-fyll.
- Siden er lesbar, rolig, responsiv, rask og visuelt konsistent på mobil og desktop.
