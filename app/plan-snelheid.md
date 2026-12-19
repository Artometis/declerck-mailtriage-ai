# Plan van aanpak: sneller laden van de app

Opgesteld 2026-12-19 op vraag van Kristien, na tests in de test-app "Offertetriage test". Geldt eerst voor de test-app; de app van Fie volgt dezelfde opbouw.

## Hoe het nu werkt (en waarom het traag is)

| Stap | Wanneer | Voor welke mails | Aantal oproepen |
|---|---|---|---|
| Lijst Postvak IN (Microsoft 365) | bij openen en bij elke Vernieuwen | alle | 1 per 25 mails |
| Volledige tekst van de mail (Microsoft 365) | meteen na elke pagina van 25 | alle | 1 per mail |
| Adresregister | pas als **alle** mails gelezen zijn | elke mail met een straat, ook service, aannemer, spam | 1 per mail, één tegelijk, 0,7 s pauze |
| Klant in Admin2Win | pas als **alle** mails gelezen zijn | elke mail met e-mail of naam | 1 à 2 per mail; bestaande klant: + projecten (tot 4); garantievraag: + leveringen (tot ±10) |

Problemen:
1. Niets start vóór de hele Postvak IN gelezen is.
2. De geopende mail wacht op haar beurt in de rij.
3. Ook mails die geen controle nodig hebben, worden gecontroleerd.
4. Vernieuwen doet alles opnieuw, en niets wordt onthouden tussen twee bezoeken. Daardoor raakten we aan de limiet van Microsoft 365 (zie `beslissingen.md` › Open punten › Beperking van Microsoft 365).

## Wat de database nu al bewaart

**Niet** bewaard: welke mails gelezen zijn, de mailteksten, de uitkomst van de adrescontrole en van het opzoeken in Admin2Win. Bij elk bezoek wordt dat dus opnieuw opgevraagd.

Wel bewaard, per aanvraag (`dossier/<id>`), en enkel zodra iemand iets doet met de aanvraag:
- referentienummer, naamkeuze, familienaam uit een antwoord;
- het gekozen adresvoorstel (`adresKeuze`), maar dat spaart vandaag geen oproep naar het register uit;
- wat in Admin2Win aangemaakt werd (klant- en projectnummer);
- verder: historiek, afgevinkte stappen, verstuurde mails (zonder tekst), niet weerhouden, de teller van de referentienummers.

Het id van een aanvraag is afgeleid van de unieke code van de mail (internetMessageId). Die code komt mee met de volledige tekst van de mail; de app moet de mail dus eerst lezen voor ze weet welk dossier erbij hoort.

## Aanpak, in volgorde

### Stap 1. De geopende mail eerst
Klik je op een mail, dan worden haar adres en klant meteen opgezocht, vóór de rest van de rij. De rest loopt daarna verder.
**Winst:** wie een mail opent, wacht enkel op die ene mail.

### Stap 2. Niet wachten op de hele Postvak IN
Zodra een mail gelezen is, mag haar controle starten. Lijst en controles lopen door elkaar, in de volgorde van de lijst (nieuwste eerst).
**Winst:** de eerste mails zijn klaar na enkele seconden.

### Stap 3. Enkel controleren waar het nodig is
Automatisch, op de achtergrond, enkel voor de bakjes **Offerte particulier** en **Nog te bepalen**, en enkel als dat nog niet gebeurd is (stap 4 en 5). De andere bakjes (service, aannemer, enkel poort, mogelijk niet voor ons) pas als je de mail opent.
**Winst:** minder oproepen, vooral bij veel service- en spammails.

### Stap 4. Adres bevestigen en bewaren (voorstel Kristien)
- In het blok Adres komt een knop **Adres bevestigen**. Fie kijkt het voorstel van het register na (of past het aan) en klikt.
- Bewaard in `dossier/<id>`: het bevestigde adres (straat en nr, postcode, gemeente), wie en wanneer. Komt in de historiek.
- Is het adres bevestigd, dan doet de app **geen oproep meer** naar het adresregister voor die aanvraag, ook niet na herladen of door een collega.
- De knop **Opnieuw controleren** blijft, voor als er toch iets moet veranderen.
- Het bevestigde adres vult ook het voorstel voor de klantfiche in Admin2Win in.

### Stap 5. Uitkomst van het opzoeken in Admin2Win bewaren (voorstel Kristien)
- Na het opzoeken bewaart de app in `dossier/<id>`: gevonden of niet, de klantcode(s) en **wanneer laatst gecontroleerd**.
- Bij het openen toont de app die uitkomst met "gecontroleerd op …" en een knop **Opnieuw controleren** (iemand anders kan de klant intussen aangemaakt hebben).
- Geen automatische vervaldatum (beslist 2026-12-19): de app toont duidelijk **wanneer laatst gecontroleerd** ("vandaag om 10:12", "3 dagen geleden"). De kans dat iemand intussen de klant aanmaakt is klein, en vóór het aanmaken wordt toch altijd opnieuw gecontroleerd.
- **Altijd opnieuw controleren net vóór het aanmaken:** de proef zoekt eerst opnieuw op e-mail en naam. Bestaat de klant intussen, dan meldt de app dat en wordt er geen nieuwe klant aangemaakt.
- Projecten en leveringen van een bestaande klant worden niet bewaard; die haalt de app enkel op als je de mail opent.

### Stap 6. Vernieuwen haalt enkel nieuwe mails op
- Wat al gelezen en gecontroleerd is, blijft in het geheugen van de pagina.
- Vernieuwen vraagt de lijst van de Postvak IN op en leest enkel de **volledige tekst van nieuwe mails**. Mails die niet meer in de Postvak IN staan (verplaatst, gearchiveerd), gaan uit de lijst.
- Na het sluiten van de pagina begint alles opnieuw. De mailteksten worden niet in de database bewaard (klantgegevens, harde regel 6). Dankzij stap 4 en 5 hoeven adres en klant dan wel niet opnieuw opgezocht te worden.

### Stap 7. Bij de eerste keer lezen de koppeling mail → dossier bewaren (voorstel Kristien)
De lijst van de Postvak IN geeft per mail een id van Outlook, maar niet de unieke code waaraan het dossier hangt; die komt pas mee met de volledige tekst. Daarom:
- **De allereerste keer** dat de app een mail volledig leest, bewaart ze in de database de koppeling **id van Outlook → dossier**, met de uitkomst van de herkenning: bakje, bron (formulier of vrije mail), labels, wat ontbreekt, en wanneer gelezen.
- **Bij een volgend bezoek** weet de app meteen bij welk dossier een mail hoort. Ze toont de mail in het juiste bakje met de bewaarde labels, en haalt bevestigd adres en klant (stap 4 en 5) uit het dossier, **zonder de mail opnieuw te lezen**.
- De volledige tekst wordt enkel nog gelezen voor **nieuwe mails** en voor de mail die je **opent** (om ze te tonen, en voor het voorstel van de klantfiche).
- De naam op de kaart komt uit het onderwerp ("Nieuwe offerteaanvraag van …"), dat al in de lijst zit.
- Het id van Outlook blijft gelijk zolang de mail in de Postvak IN staat. Verplaatst iemand ze en zet hij ze terug, dan krijgt ze een nieuw id; de app leest ze dan één keer opnieuw en vindt via de unieke code hetzelfde dossier terug.
- **Herkenning gewijzigd** (bv. een nieuwe regel in `regels.md`): de app bewaart welke versie van de herkenning gebruikt werd. Bij een nieuwe versie leest ze de mails opnieuw, één keer.
- **Geen mailteksten en geen formuliervelden in de database**, enkel de uitkomst van de herkenning.

**Winst:** bij een tweede bezoek gaan er bijna geen oproepen meer naar Microsoft 365 (één per 25 mails voor de lijst), naar het register of naar Admin2Win. Dit is de grootste winst, en de beste bescherming tegen de limiet van Microsoft 365.

## Wat er niet verandert
- Niets wordt automatisch aangemaakt of verstuurd (harde regel 1).
- Geen mailteksten in de database.

## Beslist (Kristien, 2026-12-19)
- Stap 4 en 5 mogen een adres en een klantcode per aanvraag in de database bewaren.
- Een controle in Admin2Win vervalt niet vanzelf; de app toont wanneer ze laatst gebeurde, en controleert altijd opnieuw vóór het aanmaken.
- Iedereen die de app gebruikt, mag een adres bevestigen.
- Uitvoeren: 1, 2, 3, 6, 4, 5.

## Te beslissen
- **Labels in de database** (stap 7): de uitkomst van de herkenning (bakje, labels, wat ontbreekt) wordt per aanvraag bewaard. Geen mailtekst, wel bv. "familienaam ontbreekt". Akkoord? [te bevestigen door de beheerder]
