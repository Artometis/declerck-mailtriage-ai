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
| `leveringsbonnen_zoeken`, `leveringsbon_lezen` | leveringsbonnen van een klant: datum, project en regels (sinds 2026-12-19, voor de garantie) |
| `klant_aanmaken`, `project_schrijven` | klant en project aanmaken, standaard als proef |

De koppeling zelf kan veel meer (orders, leveringsbonnen, facturen, planning, tickets, interventies …). De test-app gebruikt enkel de functies hierboven. Kijk dus eerst of een bestaande functie volstaat, vóór je iets aan ETS vraagt.

## Gevraagde uitbreidingen

### 1. Plaatsingsdatum opvragen (garantie): kan al grotendeels, zie onder

*Toegevoegd op 2026-12-19, naar aanleiding van het antwoord van Frederik (2026-12-14) over rolluiken.*

**Waarom.** Frederik besliste: is iets stuk en valt het nog onder garantie, dan gaat het naar service; anders maken we een offerte om te vernieuwen (`beslissingen.md`, 2026-12-14). Voor rolluiken, screens en beslag is de garantie 2 jaar vanaf de oplevering (`mailboxes/offertes/garanties.md`). De app ziet nu enkel de **startdatum** van een project: de dag waarop het aangemaakt werd (meestal de offerteaanvraag), niet de plaatsing. Fie moet dat dus zelf opzoeken.

**Concreet voorbeeld** (testmail 019, echte aanvraag van 2026-12-03). Een bestaande klant in Belsele schrijft via het offerteformulier: "Rolluik is stuk en moet vervangen worden". De app vindt de klant en een project van maart voor een voorzetrolluik, maar dat was een **offerte**, geen plaatsing. Fie vroeg de klant of het om hetzelfde rolluik ging; het bleek een ander rolluik, en Fie maakte er een offerte van. Met een plaatsingsdatum had de app meteen kunnen tonen of en wanneer De Clerck dat rolluik plaatste: "rolluik geplaatst op …, mogelijk nog onder garantie" of "vermoedelijk buiten garantie".

**Wat we van de koppeling willen** (enkel lezen):

- per project de datum van plaatsing, levering of oplevering;
- aan de status zien of een project besteld en uitgevoerd is (niet enkel een offerte);
- zien **wat** er geplaatst werd (rolluik, screen, raam …), bv. uit de projectregels of de bestelling.

**Nagegaan in ts2 op 2026-12-19 (enkel lezen).** De koppeling kan dit al grotendeels **zonder uitbreiding**: ze heeft ook tools voor orders, leveringsbonnen en facturen, die de test-app nog niet gebruikt.

- **Of er iets geleverd werd:** per klant of project geven `orders_zoeken`, `leveringsbonnen_zoeken` en `facturen_zoeken` de documenten met hun datum. Een project dat enkel een offerte bleef, heeft er geen. Ook de projectstatus helpt: "GELEVERD" tegenover bv. "OFFERTE OPGEMAAKT", "UITGESTELD" of "NIET GEVOLGD".
- **Wat er geleverd werd:** `leveringsbon_lezen` geeft de regels met hun omschrijving, bv. "Voor het leveren en plaatsen van een voorzetrolluik op zonnecel."
- **Welke datum:** er is geen apart veld "plaatsingsdatum". Bij een afgewerkt project voor een voorzetrolluik (2025) stonden deze datums:

  | Datum | Waar | Voorbeeld |
  |---|---|---|
  | project aangemaakt | `startDate` van het project | 23 juni |
  | order | datum van de order | 2 juli |
  | ingepland | `projectPlanningDate` van het project | 8 juli |
  | leveringsbon en factuur | datum van de leveringsbon, gelijk aan `endDate` van het project | 22 september |

  Het veld "opgeleverd" (`signedOff`) wordt niet gebruikt (altijd nee). De projectagenda (`projectplanning_zoeken`) was leeg.

- **Testmail 019 (Belsele):** bij die klant staan geen orders, leveringsbonnen of facturen. De Clerck plaatste dus nooit iets bij die klant: er kan geen garantie zijn, en een offerte was de juiste keuze.

**Nog te bevestigen met Fie en Frederik:**

- Welke datum telt als plaatsing voor de garantie: de geplande datum, of de datum van de leveringsbon? In het voorbeeld liggen ze 2,5 maand uit elkaar. Bij 2 jaar garantie maakt dat enkel verschil vlak voor het einde.
- Maakt De Clerck altijd een leveringsbon of factuur bij een plaatsing? Zo ja, dan is "geen leveringsbon" een betrouwbaar teken dat er nooit iets geplaatst werd.

**In de test-app (sinds 2026-12-19):** bij een mail waarin iets stuk is, toont de app de leveringsbonnen van de klant (`leveringsbonnen_zoeken`, `leveringsbon_lezen`, `project_lezen`; enkel lezen, geen bedragen). Een uitbreiding van de koppeling bij ETS was daarvoor niet nodig. Orders (`orders_zoeken`) gebruikt de app niet: een order zonder leveringsbon is nog niet geplaatst.

De app beslist nooit zelf of iets onder garantie valt en belooft de klant niets: dat beslist de dienst-na-verkoop.

### 2. Zoeken op adres, in projecten en klanten

*Open punt sinds 2026-12-07 (zie `beslissingen.md`).*

**Waarom.** Fie zoekt een nieuw werfadres eerst op in de **projecten** van Admin2Win, daarna bij de klanten. Zo ziet ze of er al een project of offerte loopt op dat adres, ook op naam van iemand anders (bv. een aannemer), en vermijdt ze een dubbel project. De koppeling zoekt niet op straat (nagegaan op 2026-12-07 en 2026-12-13: 0 resultaten). De app vindt nu enkel projecten van een klant die ze al op e-mail of naam vond.

**Concreet voorbeeld.** Ook bij testmail 019 vond de app het eerdere project enkel omdat de klant al gekend was op e-mail. Had een aannemer die offerte op zijn naam gevraagd, dan had de app ze niet gevonden.

**Wat we van de koppeling willen** (enkel lezen): projecten en klanten zoeken op straat, huisnummer en postcode of gemeente.

### 3. Memo op projectniveau invullen

*Toegevoegd op 2026-12-19, naar aanleiding van het antwoord van Fie (2026-12-14) over een verwijzing door een aannemer.*

**Waarom.** Fie noteert in het **memo van het project** hoe de klant bij ons kwam (bv. via een aannemer of via via), en waarom een project buiten de radius toch aangemaakt werd (`beslissingen.md`, 2026-12-14). De app kent die informatie vaak al (vrije tekst of "Hoe heeft u De Clerck leren kennen?"), maar `project_schrijven` heeft geen memoveld. Fie moet het nu zelf intikken.

**Concreet voorbeeld** (testmail 018). De klant schrijft dat ze de gegevens kreeg van haar aannemer. De app kan als memo "Via aannemer Renovatiebedrijf X" voorstellen, maar het niet invullen.

**Wat we van de koppeling willen:** het memo van een project lezen en, als proef zoals de andere velden, invullen bij het aanmaken of wijzigen. Eerst nagaan of `project_lezen` het memo al toont [na te gaan].

### 4. Belastingscode van een klant invullen

*Toegevoegd op 2026-12-19, na een test in de test-app (klant 021703 in ts2).*

**Waarom.** Bij een particulier zet Fie de belastingscode op **Particulier** (`mailboxes/offertes/regels.md` › Klantfiche). `klant_aanmaken` en `klant_wijzigen` hebben geen veld voor de belastingscode: een klant die de koppeling aanmaakt, krijgt de standaardcode **B Belastingsplichtige**. Fie moet die nu zelf aanpassen (staat in de afvinklijst).

**Concreet voorbeeld.** Klant 021703 (BORMS Yani), aangemaakt via de test-app op 2026-12-19: naam, gsm (+32 475 92 37 30) en status KLANT kwamen juist binnen, de belastingscode stond op "B Belastingsplichtige".

**Wat we van de koppeling willen:** een veld belastingscode bij `klant_aanmaken` en `klant_wijzigen` (code of omschrijving, bv. Particulier), en een keuzelijst met de belastingcodes in `keuzelijst_lezen`. Daarna vult de app "Particulier" in voor een particuliere aanvraag en verdwijnt de stap uit de afvinklijst.

**Tot dan (beslist door de beheerder, 2026-12-19):** de app maakt Fie heel duidelijk dat ze na het aanmaken de klant zelf opzoekt in Admin2Win en de belastingscode op Particulier zet:
- in het formulier, vóór het aanmaken: een opvallende melding bij de klantfiche;
- na het aanmaken van de klant: de melding met het klantnummer ("Zoek klant 021703 op in Admin2Win en zet de belastingscode op Particulier");
- in de afvinklijst: de stap "Belastingscode Particulier op de klantfiche".

### 5. Btw-% van een project invullen

*Toegevoegd op 2026-12-19, uit de afvinklijst van de test-app (stap "Btw-% in het project").*

**Waarom.** Bij een renovatie van een woning ouder dan 10 jaar zet Fie het btw-% van het project op 6 % (`mailboxes/offertes/regels.md` › Projectfiche). `project_schrijven` heeft geen veld voor het btw-%: Fie moet het na het aanmaken zelf invullen.

**Wat we van de koppeling willen:** een veld btw-% bij `project_schrijven` (aanmaken en wijzigen), als proef zoals de andere velden. De app stelt enkel 6 % voor als de aanvraag de ouderdom vermeldt; anders kiest Fie, zoals nu.

### 6. Link (URL) van een project invullen

*Toegevoegd op 2026-12-19, uit de afvinklijst van de test-app (stap "Link van de OneNote in het project").*

**Waarom.** Fie zet de link naar de OneNote van het project in het veld URL (wereldbol) van het project. `project_schrijven` heeft geen veld URL.

**Wat we van de koppeling willen:** het veld URL van een project lezen (in `project_lezen`) en invullen bij `project_schrijven`. De OneNote zelf maakt Fie in SharePoint (Microsoft 365, niet via Admin2Win); de koppeling moet enkel de link in het project kunnen zetten.

### 7. Voorcalculatie: voorlopige opmeting. Kan mogelijk al, na te gaan

*Toegevoegd op 2026-12-19, uit de afvinklijst van de test-app.*

**Waarom.** Fie zet in de voorcalculatie een regel met uurcode 0008 en het aantal, bv. "VOORLOPIGE OPMETING: 4R/ 2SCHR". Zo weet Jessica hoeveel tijd ze moet voorzien. De app kent het aantal al uit de aanvraag.

**Wat de koppeling al lijkt te kunnen** (enkel gelezen in de beschrijving van de tool, nog niet getest): `project_schrijven` met actie `voorcalculatie` voegt een regel toe (soort uur, uurcode, aantal), en `voorcalculatie_wijzigen` past de omschrijving van een regel aan. `voorcalculatie_lezen` toont het resultaat.

**Na te gaan in ts2:** kan de regel in één keer de omschrijving "VOORLOPIGE OPMETING: 4R/ 2SCHR" krijgen, of moet dat in twee stappen? Welk aantal (uren) vult Fie in? [te bevestigen met Fie]. Lukt het, dan is er geen uitbreiding bij ETS nodig.

### 8. Aanvraagmail in Bestandsbeheer › prijsaanvraag. Kan mogelijk al, na te gaan

*Toegevoegd op 2026-12-19, uit de afvinklijst van de test-app.*

**Waarom.** Fie sleept de aanvraagmail in Bestandsbeheer van het project, in het mapje "prijsaanvraag".

**Wat de koppeling al lijkt te kunnen** (enkel gelezen in de beschrijving van de tool, nog niet getest): `document_opladen` zet een bestand (ook .msg of .eml) in de map van een project, in een submap naar keuze (bv. "prijsaanvraag"); `documenten_lijst` toont wat er staat.

**Vastgesteld op 2026-12-19:** in de testapplicatie van Admin2Win staat nergens "Bestandsbeheer". We weten dus nog niet waar Fie de aanvraagmail en het opmetingsdocument (punt 9) precies bewaart.

**Na te gaan, met Frederik:**
- waar staat Bestandsbeheer: in Admin2Win onder een andere naam (bv. de bijlagen of Docmaster van het project), enkel in de live omgeving, of buiten Admin2Win (bv. een netwerkmap of SharePoint)? [te bevestigen]
- is dat dezelfde map waarin `document_opladen` een bestand zet?
- kan de app de mail als .eml of .msg uit de mailbox halen? Dat hangt van de mailkoppeling af, niet van Admin2Win.

### 9. Opmetingsdocument maken

*Toegevoegd op 2026-12-19, uit de afvinklijst van de test-app.*

**Waarom.** Fie vult via Bestandsbeheer het Word-sjabloon voor de projectleider in, met het aantal in fluo (bv. "Renovatie 4R/ 2SCHR"), en zet het om naar pdf. Alle gegevens staan al op de klant- en projectfiche.

**Mogelijke wegen:**
- de koppeling vult het Word-sjabloon van Admin2Win in en bewaart de pdf (uitbreiding bij ETS);
- of de app maakt de pdf zelf uit hetzelfde sjabloon en laadt ze op met `document_opladen` (punt 8). Dan is geen uitbreiding nodig, maar moet het sjabloon in deze map komen.

Welke weg: te bespreken met Frederik, nadat we weten waar Bestandsbeheer staat (punt 8).

## Samenvatting voor het overleg met Frederik

| Nr | Wat | Nodig bij ETS? |
|---|---|---|
| 1 | Plaatsingsdatum (garantie) | nee, gebruikt in de test-app |
| 2 | Zoeken op adres (projecten en klanten) | ja |
| 3 | Memo van een project | ja |
| 4 | Belastingscode van een klant | ja |
| 5 | Btw-% van een project | ja |
| 6 | URL van een project (link naar de OneNote) | ja |
| 7 | Voorcalculatie voorlopige opmeting | mogelijk niet, na te gaan in ts2 |
| 8 | Aanvraagmail in Bestandsbeheer › prijsaanvraag | eerst met Frederik: waar staat Bestandsbeheer? (niet gevonden in de testapplicatie) |
| 9 | Opmetingsdocument | te bespreken, hangt af van punt 8 |
