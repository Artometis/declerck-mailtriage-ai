# App voor Fie

Nog niet gebouwd. Wordt een Claude-artifact (een webpagina binnen Claude, te installeren als desktop-app).

## Ontwerp (december 2026)

`ontwerp/index.html` is een klikbaar ontwerp met de geanonimiseerde testmails, om aan Fie en Frederik te tonen. **Afgewerkt:** het artifact "Offertetriage ontwerp" werd verwijderd op 2026-12-19; de code blijft hier en kan opnieuw gepubliceerd worden. Er is geen koppeling met Outlook, ERP of Google. De adrescontrole toont de echte antwoorden van de adres-MCP voor de voorbeeldadressen (stand 2026-12-06): oordeel, wat de klant schreef naast het register (verschillen gemarkeerd), een keuze als er meerdere adressen passen, en een schetskaart van het werkgebied met de ligging. Een Google-kaart of Street View-foto kan niet in een artifact; die openen via een link. Omdat de voorbeeldadressen verzonnen zijn, vindt het register er veel niet terug. Twee kaarten zijn verzonnen om "via klant" en "niet voor ons" te tonen. Het ontwerp toont ook de statusgroepen (te behandelen / wacht op klant / afgehandeld), het label "In behandeling door …" (wissel bovenaan van persoon), de stappen bij "niet weerhouden" met "Toch weerhouden", en de knoppen volgens de huisstijl. De detailpagina is wit; de acties staan in een smalle balk onderaan die blijft staan tijdens het scrollen. Geen groene knop, omdat die volgens de huisstijl enkel op een blauw vlak mag. Wat je aanklikt, wordt niet bewaard: na vernieuwen staat alles terug zoals in het begin. Let op: in dit ontwerp staan de regels (Waasland-lijst, drempel 8 stuks) nog in de code; in de echte app komen ze uit `mailboxes/offertes/regels.md`.

## Live versie, enkel lezen (december 2026)

**Niet meer bijgewerkt sinds 2026-12-13** (zie `beslissingen.md`). Fie gebruikt ze nog niet. We bouwen verder in de test-app op offertes-test@; bij de eerste vrijgave komt de geteste versie in de plaats van deze. Ze leest de nieuwe velden van het websiteformulier (werfadres, postcode) niet.

`live/index.html` leest de echte mailbox offerteaanvragen@ via de Microsoft 365-koppeling van wie de pagina opent. Gepubliceerd als artifact "Offertetriage live" (privé). De pagina mag enkel twee leesfuncties van Outlook gebruiken (`outlook_email_search`, `read_resource`) en de adrescontrole: ze kan niets versturen, verplaatsen of wijzigen. Er staan geen klantgegevens in de pagina zelf; die worden telkens opnieuw opgehaald.

- Toont de 25 nieuwste mails uit de Postvak IN, met "oudere mails laden".
- Haalt naam, e-mail, gsm, adres en aantal uit de websiteformulieren.
- Bakje, regio en "mogelijk niet voor ons" zijn een eenvoudige herkenning op trefwoorden, nog geen AI. Ze volgen `mailboxes/offertes/regels.md` nog niet volledig en de regels staan voorlopig in de code.
- Ongelezen in Outlook = blauw vierkantje. Outlook-categorieën worden getoond.
- Adrescontrole (sinds 2026-12-06): elk adres uit een websiteformulier wordt opgezocht via de connector **"De-clerck MCP Vlaams adressenregister"** (functie `adres_controleren`), met hetzelfde adresblok als in het ontwerp, maar enkel lezen (geen knoppen "Dit klopt" of "Vraag het de klant"). Werkt pas als die connector in claude.ai gekoppeld is, met exact die naam. Anders toont de app een melding.
- Klant opzoeken (sinds 2026-12-07): voor elke mail zoekt de app de klant in Admin2Win via de connector **"Admin2Win (ETS Informatics)"** (functie `klanten_zoeken`, dossier **ts2**, de testomgeving). Eerst op e-mail (enkel een exact gelijk e-mailadres telt), daarna op naam. Uitkomst: gekend in ERP (één fiche met hetzelfde e-mailadres, met klantcode en status), onzeker (meerdere fiches, of enkel een treffer op naam; alle kandidaten worden getoond) of niet in ERP. Enkel lezen: de pagina mag geen andere Admin2Win-functies gebruiken. Admin2Win zoekt niet op straat. Doorgestuurde mails van een @de-clerck.be-adres worden niet opgezocht. Een gekende klant met status klant (K) komt bovenaan in de lijst; prospects niet [te bevestigen].
- Nog niet: ERP schrijven, conceptmails, statussen en "in behandeling door".

Wie de pagina gebruikt, heeft een Claude-account in de De Clerck-organisatie nodig, de Microsoft 365-koppeling en toegang tot de mailbox offerteaanvragen@.

## Testfase en vrijgeven per use case (vanaf december 2026)

Waarom: `beslissingen.md` › 2026-12-07 "Testfase op de testmailbox offertes-test@".

| | Offertetriage test (beheerder) | Offertetriage (Fie) |
|---|---|---|
| Mailbox | offertes-test@ (kopie van elke mail van offerteaanvragen@) | offerteaanvragen@ |
| Verzenden en verplaatsen | aan; koppeling in de stand test: mails gaan naar wie klikt | enkel de vrijgegeven functies |
| ERP (Admin2Win) | dossier ts2, lezen en schrijven | nu lezen in ts2; het live dossier lezen en schrijven pas na akkoord (harde regel 3) |
| Adressenregister | live | live |

- Mailbox, ERP-dossier en de schakelaars per functie staan **op één plaats bovenaan** in de code van de app, niet verspreid. Een vrijgave is: de geteste versie overzetten naar de app van Fie, met enkel de vrijgegeven functies aan.
- De keuze test of live wijzigt enkel een beheerder, niet Fie.
- De test-app toont bovenaan een duidelijke balk: "TESTMODUS: mails gaan naar jou, niet naar de klant".
- Wie de test-app gebruikt, heeft Full Access op offertes-test@ nodig (lezen via de Microsoft 365-koppeling, verplaatsen via de verzendkoppeling).
- Stand van de app (2026-12-13): de kopie van elke mail naar offertes-test@ werkt sinds 2026-12-10. Fie gebruikt nog geen app; eerst voeden we de regels met echte mails uit offertes-test@ in de test-app hieronder.

## Test-app (sinds 2026-12-13)

`test/index.html`, gepubliceerd als artifact **"Offertetriage test"** (privé). Gebouwd op de live versie, met:

- **Instellingen bovenaan in de code:** `BOX` (mailbox, nu offertes-test@), `DOSSIER` (Admin2Win, nu ts2) en `FUNCTIES` (`erpProef` aan, `erpAanmaken` uit). Een gele balk "TESTMODUS" bovenaan.
- **Het nieuwe websiteformulier:** de app leest de velden uit de opmaak van de mail (elk vetgedrukt label met de waarde eronder), dus ook werfadres, postcode, poorten en "Hoe heeft u De Clerck leren kennen?". Oudere aanvragen zonder werfvelden werken nog.
- **De hele Postvak IN** wordt geladen (per 25, tot 500 mails), zonder knop "oudere mails laden" en zonder grens in de tijd. De Postvak IN is de werklijst: een mail blijft erin zolang ze niet afgehandeld is (ook als Fie op vakantie is of op de klant wacht), en wordt verplaatst zodra het project in Admin2Win staat. Staan er meer dan 500 mails in, dan toont de app een melding.
- **Naamregel** (sinds 2026-12-14): bij maar één naam kiest Fie met een knop: "Dit is de familienaam" (naam volledig, geen voornaam nodig) of "Achternaam vragen". Zolang ze niet kiest, staat de vraag om extra info klaar. Staat er in het e-mailadres een mogelijke familienaam, dan toont de app die als hint met een knop "Gebruik … als familienaam"; de app vult nooit zelf in. De keuze wordt bewaard in het dossier van de aanvraag (zie Historiek).
- **Zoeken** (sinds 2026-12-19): een zoekveld onder de tabbladen zoekt in alle bakjes tegelijk op naam, e-mail, onderwerp en referentienummer (bv. "OF-26-0042" of "0042"). Elk woord moet voorkomen; hoofdletters en accenten tellen niet. Bij elk resultaat staat het bakje. Esc of een klik op een tabblad maakt het veld leeg. Het zoekt enkel in de mails die al geladen zijn uit de Postvak IN, niet in het tabblad "Niet weerhouden".
- **Bakje "Enkel poort"** als het formulier enkel poorten telt.
- **Iets stuk via het offerteformulier** (sinds 2026-12-19, regel van Frederik): zo'n mail blijft "Nog te bepalen", met het label "Onder garantie? Service, anders offerte" en in het detail het blok **Service of offerte?**: binnen garantie naar service, anders een offerte om te vernieuwen. De app kent de plaatsingsdatum niet; Fie kijkt die na in Admin2Win (zie `koppelingen/admin2win-uitbreidingen.md`).
  - **Leveringen van de klant** (sinds 2026-12-19): is de klant met zekerheid gevonden, dan toont dat blok zijn 5 nieuwste leveringsbonnen (`leveringsbonnen_zoeken`, `leveringsbon_lezen`) met datum, de regels (wat er geleverd werd), het project met de geplande datum (`project_lezen`) en of het minder of meer dan 2 jaar geleden is. Geen bedragen. Geen enkele leveringsbon: de app meldt dat De Clerck de klant nog niets leverde. De app beslist niet zelf over de garantie.
- **Klant en project in Admin2Win** (`regels.md` › ERP-project aanmaken): bij een volledige particuliere aanvraag een voorstel om aan te passen (ACHTERNAAM Voornaam met een knop om te wisselen, adres uit het adressenregister, gsm als +32 …, projecttype en projectstatus). Een bestaande klant wordt gebruikt, er komt geen nieuwe. De knop **"Proef in Admin2Win (ts2)"** toont wat Admin2Win zou aanmaken (met het klantnummer), zonder iets aan te maken. Echt aanmaken staat uit.
- **Afvinklijst "Na het aanmaken: wat je nog zelf doet"** (`regels.md` › Wat Fie nog zelf doet), bewaard per aanvraag in de database van de pagina. Ook btw-% en belastingscode staan erin: die kan de koppeling niet invullen.
- **Eerdere projecten:** is de klant gevonden in Admin2Win, dan toont de app zijn projecten (zonder bedragen). Een project op hetzelfde werfadres krijgt een melding. Admin2Win zoekt niet op adres, dus de app vergelijkt het adres van de projecten van de klant zelf.
- **Conceptmail** (`sjablonen.md`) bij een particuliere aanvraag:
  - Staat er op het werfadres al een **offerte**, dan staat **Zelfde aanvraag?** bovenaan (Fie's tekst, met de vertegenwoordiger, de maand en de omschrijving uit Admin2Win).
  - Ligt het werfadres **buiten de regio**, dan staat de conceptmail **Buiten radius** bovenaan: Fie vraagt eerst hoe de klant bij ons terechtkwam (met het antwoord uit "Hoe heeft u De Clerck leren kennen?" erbij, als dat ingevuld is). Dit gaat voor op de andere concepten.
  - Ontbreekt er iets (familienaam, gsm, adres), dan staat de **vraag om extra info** bovenaan, met Fie's inleiding bij renovatie/verbouwing en haar handtekening.
  - Is alles compleet, dan staat de **ontvangstbevestiging** onderaan, na de afvinklijst. Er is enkel een tekst voor renovatie/verbouwing; voor andere types meldt de app dat de tekst nog niet beslist is.
  - Fie kan de tekst aanpassen. Versturen gebeurt altijd vanuit de app, via de verzendkoppeling (zie hieronder). Er zijn bewust geen knoppen om te kopiëren.
  - De tekst bevat geen groet en geen handtekening: de koppeling zet "Met vriendelijke groeten," en de handtekening van wie klikt eronder.
- **Versturen** (sinds 2026-12-14, `FUNCTIES.versturen`): de knop Versturen doet eerst een proef bij de verzendkoppeling en toont wat die teruggeeft (stand, afzender, aan, echte ontvanger, onderwerp, tekst met handtekening). Pas na **Bevestigen en versturen** vertrekt de mail, met de bevestigingscode uit de proef. Wie de tekst wijzigt, moet een nieuwe proef doen.
  - Gewoonlijk een antwoord in hetzelfde gesprek (`antwoord_versturen`). Zou dat antwoord niet naar het e-mailadres van de klant gaan (bv. een websiteformulier dat van de website komt), dan wordt het een nieuwe mail aan het adres uit het formulier (`mail_versturen`); de proef meldt dat.
  - Wat verstuurd werd (soort, tijdstip, stand, afzender; geen klantgegevens) wordt per aanvraag bewaard in de database van de pagina en getoond als "Verstuurd op …".
  - **Referentienummer** (sinds 2026-12-14, `regels.md` › Referentienummer): bij de eerste proef krijgt de aanvraag een nummer OF-26-0001, OF-26-0002 … (teller per jaar in de database van de pagina). Het staat achteraan in het onderwerp tussen haken en onderaan in de tekst ("Uw referentie: …"). Zolang er geen nummer is, staat er "(volgt bij de proef)". Haalt iemand de regel weg, dan zet de app ze er weer onder. De teller van de test-app staat los van die van de app van Fie.
- **Historiek** (sinds 2026-12-14): onderaan elke aanvraag, wie wat deed en wanneer: naamkeuze, familienaam uit een antwoord, adresvoorstel gekozen, mail verstuurd, proef in Admin2Win, stap afgevinkt, niet weerhouden, toch weerhouden, antwoord ontvangen. Mails verstuurd vóór 2026-12-14 staan erbij als "wie: onbekend".
  - Database: `dossier/<id>` (referentienummer en keuzes, ook de familienaam uit een antwoord en het gekozen adresvoorstel), `historiek/<id>/regels/…` (de regels), `teller/OF-<jaar>`. Van personen enkel een id; de naam komt bij het tonen uit claude.ai (capability `user` met `profile`). Geen mailteksten.
  - **Bekijk mail** zoekt een verstuurde mail op in Verzonden items van de mailbox (zelfde onderwerp, enkele minuten rond het tijdstip). **Deze tekst opnieuw gebruiken** zet ze in de conceptmail; daar verstuur je opnieuw, eerst als proef.
- **Stand van een aanvraag** (sinds 2026-12-14): stuurden we een vraag (extra info, buiten radius, zelfde aanvraag?), dan staat de aanvraag op **Wacht op klant** (met het aantal dagen) in de lijst en bovenaan het detail, en is die conceptmail ingeklapt met "Al verstuurd op …". Opnieuw versturen (bv. als herinnering) kan via het uitklapmenu. Na **5 dagen** zonder antwoord (instelling `HERINNERING_DAGEN`, voorlopig: nog te bevestigen met Fie) wordt het **Herinnering sturen**: oranje in de lijst, hoger in de volgorde, en de conceptmail staat open om dezelfde mail opnieuw te versturen. Daarna begint de teller opnieuw. Komt er een antwoord, dan wordt het **Antwoord ontvangen** en komt de aanvraag bovenaan; na het verwerken (bv. familienaam overgenomen) verdwijnt de melding. Elke kaart in de lijst toont de laatste actie (wat, wanneer, wie).
- **Woonplaats** (sinds 2026-12-14): bij een nieuwe klant een keuzelijst met de woonplaatsen voor de postcode uit Admin2Win (tool `keuzelijst_lezen`, enkel lezen), met een voorstel aangeduid. Andere postcode = nieuwe lijst. Zonder woonplaats geen proef. Voorlopige regel; postnaam of fusiegemeente nog te bevestigen met Frederik.
- **Schermindeling** (sinds 2026-12-14): de lijst links blijft staan als je rechts naar beneden scrollt. In het detail: gegevens uit het formulier met de adrescontrole van het werfadres eronder (de schets van het werkgebied enkel op vraag), dan de historiek (enkel als er al iets gebeurde), het antwoord van de klant, klant, concepten en de rest. Knoppen zijn compacter.
- **Bekijk mail** toont de verstuurde mail met haar witregels en opmaak (opgekuist met DOMPurify, zonder het geciteerde origineel en zonder afbeeldingen). "Deze tekst opnieuw gebruiken" behoudt de witregels; groet en handtekening zet de koppeling er opnieuw onder.
- **Antwoord van de klant** (sinds 2026-12-14): een mail in de Postvak IN met het referentienummer van een andere aanvraag staat niet meer apart in de lijst, maar onder die aanvraag, met het bericht zonder het geciteerde deel. De aanvraag krijgt "Antwoord ontvangen" en komt bovenaan. Ontbrak de familienaam, dan herkent de app ze in het antwoord (bv. "Mijn familienaam is de Bock" → De Bock; eenvoudige herkenning, nog geen AI) en zet ze als voorstel in het veld. Fie kijkt na, past aan waar nodig en klikt **Overnemen als familienaam**; die gaat naar de klantfiche (ACHTERNAAM Voornaam). Is de aanvraag zelf niet meer in de Postvak IN, dan blijft het antwoord apart staan met een melding. Nog niet: koppelen via de Outlook-conversatie of het e-mailadres.
- **Niet weerhouden** (sinds 2026-12-14, `FUNCTIES.nietWeerhouden`, `regels.md` › Niet weerhouden): bij elke mail onder Acties. (1) Reden kiezen (voorstel van de app: enkel glas of buiten regio). (2) Antwoord aan de klant volgens `sjablonen.md` › Niet weerhouden, met het referentienummer; mag overgeslagen worden. (3) Verplaatsen naar **Inbox/Niet weerhouden**: proef, dan klik. Het nieuwe mail-ID en de internetMessageId worden met de reden bewaard in de database van de pagina; zonder database kan je niet verplaatsen. De mail verdwijnt uit de lijst en staat in het tabblad **Niet weerhouden**, met de knop **Toch weerhouden** (terug naar de Inbox, ook eerst een proef).
- Connectors: Microsoft 365 (`outlook_email_search`, `read_resource`), het adressenregister (`adres_controleren`) en Admin2Win (`klanten_zoeken`, `projecten_zoeken`, `project_lezen`, `keuzelijst_lezen`, `leveringsbonnen_zoeken`, `leveringsbon_lezen`, `klant_aanmaken`, `project_schrijven`) en de verzendkoppeling **"De-clerck MCP Gedeelde mailbox"** (`antwoord_versturen`, `mail_versturen`, `mail_verplaatsen`). Admin2Win doet bij `klant_aanmaken` en `project_schrijven` standaard een proef; de pagina vraagt nooit iets anders zolang `erpAanmaken` uit staat.
- Let op: de regels (codes, stappen, Waasland-lijst) staan nog in de code. Wie `regels.md` aanpast, laat ook de app bijwerken.

## Wat de app moet doen

- **Overzicht:** alle mails gesorteerd op prioriteit, met status (zie `mailboxes/offertes/instructies.md` › Gewenste uitvoer).
- **Detail:** de originele mail naast de gevonden gegevens, met per veld: gevonden, ontbreekt of voorstel (bv. adrescorrectie).
- **Acties met knop:** conceptmail bekijken en versturen (namens offerteaanvragen@, met de handtekening van wie de aanvraag behandelt; via de verzendkoppeling), klant en project aanmaken in het ERP (testomgeving), doorsturen naar service. Niets gebeurt zonder klik van Fie.
- **Manuele stappen:** na het aanmaken in het ERP toont de app bij de aanvraag een lijst om af te vinken met wat Fie nog zelf doet (voorcalculatie, opmetingsdocument, OneNote, mail in Bestandsbeheer, …). De lijst komt uit `mailboxes/offertes/regels.md` › Wat Fie nog zelf doet, niet uit de code. Afvinken komt in het logboek.
- Leest regels en sjablonen uit `mailboxes/<naam>/`; die staan niet in de code.
- Duidelijke Nederlandstalige foutmeldingen (bv. "De verbinding met het ERP is verlopen").

## Vooraf na te gaan

- Is de MCP-server van de ERP-leverancier bereikbaar vanuit claude.ai, en zijn test en live strikt gescheiden?
- Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- Toegang tot de gedeelde mailbox (Outlook 365) via een connector.
- Verzenden vanuit de gedeelde mailbox kan niet met de Microsoft 365-koppeling van claude.ai (nagegaan op 2026-12-07). Daarvoor komt een eigen verzendkoppeling, gebouwd in de repo declerck-mcp-gedeelde-mailbox. Wat de app ervan gebruikt: zie `verzendkoppeling.md`.
