# App voor Fie

Nog niet gebouwd. Wordt een Claude-artifact (een webpagina binnen Claude, te installeren als desktop-app).

## Wat de app moet doen

- **Overzicht:** alle mails gesorteerd op prioriteit, met status (zie `mailboxes/offertes/instructies.md` › Gewenste uitvoer).
- **Detail:** de originele mail naast de gevonden gegevens, met per veld: gevonden, ontbreekt of voorstel (bv. adrescorrectie).
- **Acties met knop:** conceptmail bekijken en versturen, ERP-project aanmaken (testomgeving), doorsturen naar service. Niets gebeurt zonder klik van Fie.
- Leest regels en sjablonen uit `mailboxes/<naam>/`; die staan niet in de code.
- Duidelijke Nederlandstalige foutmeldingen (bv. "De verbinding met het ERP is verlopen").

## Vooraf na te gaan

- Is de MCP-server van de ERP-leverancier bereikbaar vanuit claude.ai, en zijn test en live strikt gescheiden?
- Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- Toegang tot de gedeelde mailbox (Outlook 365) via een connector.
