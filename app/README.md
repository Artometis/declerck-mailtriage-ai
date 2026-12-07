# App voor Fie

Nog niet gebouwd. Wordt een Claude-artifact (een webpagina binnen Claude, te installeren als desktop-app).

## Ontwerp (december 2026)

`ontwerp/index.html` is een klikbaar ontwerp met de geanonimiseerde testmails, om aan Fie en Frederik te tonen. Het is gepubliceerd als artifact "Offertetriage ontwerp" (privé). Er is geen koppeling met Outlook, ERP of Google. De adrescontrole toont de echte antwoorden van de adres-MCP voor de voorbeeldadressen (stand 2026-12-06): oordeel, wat de klant schreef naast het register (verschillen gemarkeerd), een keuze als er meerdere adressen passen, en een schetskaart van het werkgebied met de ligging. Een Google-kaart of Street View-foto kan niet in een artifact; die openen via een link. Omdat de voorbeeldadressen verzonnen zijn, vindt het register er veel niet terug. Twee kaarten zijn verzonnen om "via klant" en "niet voor ons" te tonen. Het ontwerp toont ook de statusgroepen (te behandelen / wacht op klant / afgehandeld), het label "In behandeling door …" (wissel bovenaan van persoon), de stappen bij "niet weerhouden" met "Toch weerhouden", en de knoppen volgens de huisstijl. De detailpagina is wit; de acties staan in een smalle balk onderaan die blijft staan tijdens het scrollen. Geen groene knop, omdat die volgens de huisstijl enkel op een blauw vlak mag. Wat je aanklikt, wordt niet bewaard: na vernieuwen staat alles terug zoals in het begin. Let op: in dit ontwerp staan de regels (Waasland-lijst, drempel 8 stuks) nog in de code; in de echte app komen ze uit `mailboxes/offertes/regels.md`.

## Live versie, enkel lezen (december 2026)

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
- Stand van de app (2026-12-07): de test-app bestaat nog niet, en de schakelaars staan nog niet in de code. De live app hierboven is de app van Fie en leest enkel.

## Wat de app moet doen

- **Overzicht:** alle mails gesorteerd op prioriteit, met status (zie `mailboxes/offertes/instructies.md` › Gewenste uitvoer).
- **Detail:** de originele mail naast de gevonden gegevens, met per veld: gevonden, ontbreekt of voorstel (bv. adrescorrectie).
- **Acties met knop:** conceptmail bekijken en versturen (namens offerteaanvragen@, met de handtekening van wie de aanvraag behandelt; via de verzendkoppeling), ERP-project aanmaken (testomgeving), doorsturen naar service. Niets gebeurt zonder klik van Fie.
- Leest regels en sjablonen uit `mailboxes/<naam>/`; die staan niet in de code.
- Duidelijke Nederlandstalige foutmeldingen (bv. "De verbinding met het ERP is verlopen").

## Vooraf na te gaan

- Is de MCP-server van de ERP-leverancier bereikbaar vanuit claude.ai, en zijn test en live strikt gescheiden?
- Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- Toegang tot de gedeelde mailbox (Outlook 365) via een connector.
- Verzenden vanuit de gedeelde mailbox kan niet met de Microsoft 365-koppeling van claude.ai (nagegaan op 2026-12-07). Daarvoor komt een eigen verzendkoppeling, gebouwd in de repo declerck-mcp-gedeelde-mailbox. Wat de app ervan gebruikt: zie `verzendkoppeling.md`.
