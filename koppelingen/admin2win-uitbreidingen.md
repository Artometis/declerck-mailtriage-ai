# Admin2Win-MCP: mogelijke uitbreidingen

Wat de Admin2Win-koppeling (MCP van ETS Informatics) extra zou moeten kunnen voor de mailtriage. Nog niets hiervan is beslist of gevraagd aan ETS. We overlopen deze lijst samen met Frederik en kiezen dan wat we aan ETS vragen.

Wordt een punt gekozen, dan komt het als beslissing in `beslissingen.md`. Is het gebouwd, dan vinken we het hier af met de datum.

## Wat de koppeling nu al kan (stand 2026-12-19)

Gebruikt door de test-app, in het testdossier ts2:

| Functie | Wat ze doet |
|---|---|
| `klanten_zoeken` | klant zoeken op e-mail, naam of gemeente (niet op straat) |
| `projecten_zoeken` | projecten van een klant: nummer, omschrijving, adres, status, projectstatus, startdatum |
| `project_lezen` | één project, o.a. vertegenwoordiger en projecttype |
| `keuzelijst_lezen` | keuzelijsten, bv. de woonplaatsen voor een postcode |
| `klant_aanmaken`, `project_schrijven` | klant en project aanmaken, standaard als proef |

## Gevraagde uitbreidingen

### 1. Plaatsingsdatum opvragen (garantie)

*Toegevoegd op 2026-12-19, naar aanleiding van het antwoord van Frederik (2026-12-14) over rolluiken.*

**Waarom.** Frederik besliste: is iets stuk en valt het nog onder garantie, dan gaat het naar service; anders maken we een offerte om te vernieuwen (`beslissingen.md`, 2026-12-14). Voor rolluiken, screens en beslag is de garantie 2 jaar vanaf de oplevering (`mailboxes/offertes/garanties.md`). De app ziet nu enkel de **startdatum** van een project: de dag waarop het aangemaakt werd (meestal de offerteaanvraag), niet de plaatsing. Fie moet dat dus zelf opzoeken.

**Concreet voorbeeld** (testmail 019, echte aanvraag van 2026-12-03). Een bestaande klant in Belsele schrijft via het offerteformulier: "Rolluik is stuk en moet vervangen worden". De app vindt de klant en een project van maart voor een voorzetrolluik, maar dat was een **offerte**, geen plaatsing. Fie vroeg de klant of het om hetzelfde rolluik ging; het bleek een ander rolluik, en Fie maakte er een offerte van. Met een plaatsingsdatum had de app meteen kunnen tonen of en wanneer De Clerck dat rolluik plaatste: "rolluik geplaatst op …, mogelijk nog onder garantie" of "vermoedelijk buiten garantie".

**Wat we van de koppeling willen** (enkel lezen):

- per project de datum van plaatsing, levering of oplevering;
- aan de status zien of een project besteld en uitgevoerd is (niet enkel een offerte);
- zien **wat** er geplaatst werd (rolluik, screen, raam …), bv. uit de projectregels of de bestelling.

**Nog uit te zoeken:** staat die datum ergens in Admin2Win, en welk veld is het? Eerst nagaan of `project_lezen` ze nu al teruggeeft (testen in ts2 op een afgewerkt project met rolluiken); anders vragen aan ETS.

De app beslist nooit zelf of iets onder garantie valt en belooft de klant niets: dat beslist de dienst-na-verkoop.

### 2. Zoeken op adres, in projecten en klanten

*Open punt sinds 2026-12-07 (zie `beslissingen.md`).*

**Waarom.** Fie zoekt een nieuw werfadres eerst op in de **projecten** van Admin2Win, daarna bij de klanten. Zo ziet ze of er al een project of offerte loopt op dat adres, ook op naam van iemand anders (bv. een aannemer), en vermijdt ze een dubbel project. De koppeling zoekt niet op straat (nagegaan op 2026-12-07 en 2026-12-13: 0 resultaten). De app vindt nu enkel projecten van een klant die ze al op e-mail of naam vond.

**Concreet voorbeeld.** Ook bij testmail 019 vond de app het eerdere project enkel omdat de klant al gekend was op e-mail. Had een aannemer die offerte op zijn naam gevraagd, dan had de app ze niet gevonden.

**Wat we van de koppeling willen** (enkel lezen): projecten en klanten zoeken op straat, huisnummer en postcode of gemeente.
