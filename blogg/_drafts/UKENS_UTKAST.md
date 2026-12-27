# Ukens utkast – mandag 28. desember 2026

**Status:** Klargjort for publisering 26. desember 2026. Ligger i /blogg/, indekser og sitemap er oppdatert. Gjenstår kun commit + push i GitHub Desktop.

## Tittel
- **NO:** Frikort 2027: slik sjekker du egenandelene dine på Helsenorge – og hva som skjer ved nyttår
- **EN:** Frikort 2027: how Norway's healthcare exemption card works – and how to check your fees

## Målgruppe og SEO
- Primær 1 og 2 (byttekandidater og folk som googler praktiske helsespørsmål), sekundær: engelsktalende innflyttere i Drammen.
- Tema 5 – Digital hverdag.
- Nøkkelord NO: frikort 2027, egenandelstak 2027, egenandel fastlege, frikort Helsenorge, sjekk egenandeler, frikort nyttår.
- Nøkkelord EN: frikort 2027, exemption card Norway, egenandel meaning, patient fees Norway, cost of GP visit Norway.

## Sammendrag (5 linjer)
1. Frikortet følger kalenderåret: det utløper 31. desember, og egenandelene telles fra null 1. januar.
2. Egenandelstaket er 3 278 kr i 2027, uendret fra 2026 (regjeringen foreslo 3 406 kr).
3. Hva som teller med (lege, blå resept, prøver, reiser) og ikke (attester, materiell, influensavaksine, private uten avtale).
4. Steg for steg på Helsenorge: sjekk egenandeler, kontonummer og varsling – og hva du gjør hvis noe mangler (3 uker / 6 måneder).
5. Hvem som er fritatt (alle under 18 år fra 1. august 2026); soft CTA mot Hotvet i Rosenkrantzgata 75.

## Filer
- NO: `/blogg/frikort-2027-sjekk-egenandeler-helsenorge.html`
- EN: `/blogg/frikort-exemption-card-2027-norway-en.html`
- Arkivkopier: `/blogg/_drafts/` (samme filnavn)
- Endret i tillegg: `/blogg/index.html`, `/blogg/index_en.html` (nytt kort øverst + BlogPosting), `/sitemap.xml` (2 nye <url>, nå 111 URL-er), `TOPIC_QUEUE.md`.
- Validert: sitemap parser som XML, all JSON-LD parser, alle interne lenker peker til eksisterende filer.

## Kilder sitert
- Helfo – Egenandelstak for helsetjenester (faglig endret 22.12.2026): https://www.helfo.no/regelverk/egenandeler-for-helsetjenester
- Helsenorge – Frikort for helsetjenester: https://www.helsenorge.no/betaling-for-helsetjenester/frikort-for-helsetjenester/
- Helsenorge – Exemption card (EN): https://www.helsenorge.no/en/payment-for-health-services/exemption-card-for-public-health-services/
- Helsenorge – Egenandeler for helsetjenester: https://www.helsenorge.no/betaling-for-helsetjenester/egenandeler-for-helsetjenester/
- Helsedirektoratet – Mer om egenandelsordningen: https://www.helsedirektoratet.no/rundskriv/folketrygdloven-kap-5/rundskriv-til-folketrygdloven--5-3--egenandelstak/mer-om-egenandelsordningen
- Helsedirektoratet – Generelle kommentarer (frister): https://www.helsedirektoratet.no/rundskriv/folketrygdloven-kap-5/rundskriv-til-folketrygdloven--5-3--egenandelstak/generelle-kommentarer
- Regjeringen – Prop. 1 S (2026–2027): https://www.regjeringen.no/contentassets/a3f3b731f8fe42408c1eedb031003a98/no/pdfs/prp202620270001guldddpdfs.pdf

## Bør sjekkes før push
- **Feil frikortgrense på nettsiden (IKKE endret av Claude):** `priser.html`, `priser_en.html`, `index.html` og `index_en.html` oppgir frikortgrensen som 3 115 kr. Riktig er 3 278 kr for både 2026 og 2027. Artikkelen motsier altså prissiden til dette er rettet.
- **Vaksinesatsene** på `priser.html` / `priser_en.html` er oppgitt å gjelde til 31. desember 2026 og må sjekkes for 2027.
- **BankID-artikkelen** (19. oktober) ligger bare i `/blogg/_drafts/` og er ikke publisert, så den er ikke lenket fra denne artikkelen.
- Fristene (3 uker / 6 måneder) er hentet fra søkeutdrag av Helsedirektoratets side, fordi selve siden ikke lot seg lese i sin helhet.
- Helsenorges norske og engelske frikortside viste fortsatt bare 2026-beløpet; 2027-beløpet er hentet fra Helfo.
- At et 2026-frikort kan komme først i januar, er utledet av treukersfristen, ikke sitert.
