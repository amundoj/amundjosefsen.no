# Roadmap — amundjosefsen.no

Målet er å lansere en liten, profesjonell portefølje og bygge videre på den med faktisk dokumentert læring. Dette er prioriterte forslag, ikke løfter om datoer, ferdigheter eller studiestart.

## Nåværende utgangspunkt

Gjennomgang av `main` på commit `210079f`: Next.js App Router, TypeScript, React, Tailwind og Framer Motion. Det finnes forside, om-side, portefølje, blogg, kontakt og en felles navigasjon. Dagens kode har neonfarger, Inter og norsk innhold uten et fullstendig språk- eller temasystem. Ingen appkode er endret i dokumentasjons-PR-en.

Før lansering bør eksisterende biografiske påstander gjennomgås med Amund, plassholder-e-post og manglende CV-lenke fjernes eller erstattes, dokumentets språk korrigeres, og GitHub-listingen få robust feilhåndtering eller erstattes av kuraterte prosjekter. Tailwind 4-oppsettet og den sporede, men ignorerte npm-lockfilen bør gjennomgås separat.

## v0.1 — Fundament

- [x] Kartlegg eksisterende filstruktur og avhengigheter.
- [x] Utarbeid forslag til agentregler, design, roadmap og README.
- [ ] Gjennomgå og godkjenn dokumentasjons-PR-en.
- [ ] Avklar eksisterende utdanning/erfaring, offentlig kontaktinformasjon og tekst før publisering.
- [ ] Avklar språk- og temaimplementering samt hostingvalg.

**Ferdig når:** dokumentene er gjennomgått og det er enighet om omfanget for v1.0.

## v1.0 — Personlig nettside (første prioritet)

- [ ] Behold Next.js, TypeScript og Tailwind; rydd opp i stilgrunnlaget og innfør semantiske farger og Geist.
- [ ] Bygg felles responsivt layout og navigasjon basert på DESIGN.md.
- [ ] Implementer norske og engelske ruter, oversatte meldinger og fungerende språkbytte. Vurder next-intl.
- [ ] Implementer lys/mørk/system og vedvarende valg. Vurder next-themes.
- [ ] Lag forside, om-meg, kuratert prosjektbeskrivelse av selve nettsiden, og kontakt med godkjente lenker.
- [ ] Håndter eksisterende ruter og fjern plassholdere fra offentlig navigasjon.
- [ ] Test lenker, begge språk og temaer, mobil, tastatur og reduced motion. Kjør lint, TypeScript-sjekk og produksjonsbygg.

**Ferdig når:** siden oppfyller kriteriene i DESIGN.md, og den faktiske kildekoden kan forhåndsvises og gjennomgås i en PR.

## v1.1 — Publisering og drift

- [ ] Gjennomgå støttede Node-/Next.js-versjoner, låste avhengigheter og kjente sikkerhetsoppdateringer; oppgrader i egen PR ved behov.
- [ ] Velg hosting (Vercel er foreløpig forslag), koble GitHub og verifiser preview og produksjonsbygg.
- [ ] Avklar eksisterende DNS og e-postoppsett før domenet endres; ikke fjern MX/TXT-poster ukritisk.
- [ ] Koble amundjosefsen.no, velg kanonisk vertsnavn, verifiser HTTPS og riktige omdirigeringer.
- [ ] Legg inn språkspesifikke metadata, favicon, sitemap og robots-regler. Test kontrast, tilgjengelighet og ytelse.
- [ ] Dokumenter deploy, rollback og enkelt vedlikehold i README når oppsettet er verifisert.

**Ferdig når:** faktisk domenetilkobling, HTTPS, navigasjon og begge språk/temaer er kontrollert i produksjon av Amund eller implementerende agent. Ingen antakelser om nåværende hosting.

## v1.2 — Praktisk portefølje

- [ ] Publiser nye prosjektbeskrivelser når de har reelt innhold og kan deles trygt.
- [ ] Mulige læringsprosjekter (ikke gjennomførte meritter): isolert homelab, Linux-administrasjon, nettverksgrunnlag, backup og gjenoppretting, sikkerhetsovervåking og automatisering.
- [ ] Start med et lite fysisk homelab basert på Raspberry Pi og gjenbruk av stasjonær maskinvare: kartlegg maskiner, lagring og strømbehov; installer et egnet Linux-system; dokumenter trygg lokal tilgang, oppdateringer og backup. Utvid først når det er behov for mer kapasitet.
- [ ] Vurder senere virtualisering på en egnet stasjonær PC, selvhosting av tjenester og overvåking av systemstatus. Hold øvingsmiljøer isolert og ikke eksponer tjenester på internett før tilgang, oppdateringer og sikkerhet er gjennomgått.
- [ ] Bruk prosjektmal: mål, utgangspunkt, fremgangsmåte, teknologier, resultat, lærdom, status og kilde/dokumentasjon. Oppgi hva AI bidro med når det er relevant.
- [ ] Fjern nøkler, personopplysninger, sensitive logger og detaljer om private systemer. Del kun øvingsmateriale som det er tillatt å publisere.

**Ferdig når:** minst ett nytt reelt prosjekt er dokumentert, godkjent for offentlig deling og tilgjengelig på begge språk.

## v2.0 — Videre utvikling

- [ ] Tekniske artikler og homelab-notater når det finnes relevant innhold.
- [ ] CV, utdanning og sertifiseringer etter faktakontroll og eierens godkjenning.
- [ ] Vurder analyse, CMS eller andre funksjoner kun ved et konkret behov, med personvern og vedlikehold i tankene.

## Arbeidsform

Én avgrenset oppgave per branch, tydelig PR med omfang og testresultater, ingen automatisk merge. Prioriter publiserbar kvalitet fremfor mange tomme funksjoner. Juster roadmap når målene endrer seg; marker aldri læringsmål som oppnådd bare fordi de er foreslått.
