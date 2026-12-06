# Handleiding voor de beheerders

Voor wie deze assistent onderhoudt bij De Clerck. Je hoeft niet te programmeren: je werkt via Claude (desktop-app, Code) en vraagt in gewone taal wat je wil.

De app op de pc van Fie of een collega zetten: zie [app-installeren.md](app-installeren.md).

## Een regel aanpassen

Voorbeeld: Fie wil dat ook "rolluiken" als product herkend wordt.

1. Open deze map in Claude.
2. Vraag: *"Voeg in de offertes-mailbox rolluiken toe aan de producten."*
3. Claude past `mailboxes/offertes/regels.md` aan en toont wat er veranderde. Lees na.
4. Vraag: *"Laat alle testmails opnieuw lopen."* Kijk of er onverwachte verschillen zijn.
5. Vraag: *"Bewaar dit als nieuwe versie."* Claude maakt een commit met een korte uitleg.

## Testen

Vraag: *"Laat alle testmails van offertes lopen en vergelijk met het verwachte resultaat."*

Claude toont per testmail of het resultaat klopt. Wijkt iets af:

- is de nieuwe uitkomst juist, laat dan `-verwacht.md` aanpassen;
- is ze fout, laat de wijziging terugdraaien of de regel verduidelijken.

## Terugdraaien

Vraag: *"Toon de laatste versies"* en daarna *"Zet `regels.md` terug zoals het was vóór [datum of beschrijving]."*

## Een nieuwe mailbox (bv. service)

1. Vraag: *"Maak een nieuwe mailbox service op basis van offertes."*
2. Overloop samen met Fie: welke soorten mails, welke velden, wat is volledig, wat is dringend.
3. Vul `instructies.md`, `regels.md` en `sjablonen.md` in. Laat [te bevestigen] staan waar je het nog niet weet.
4. Verzamel geanonimiseerde testmails met het verwachte resultaat.
5. Test, en noteer keuzes in `beslissingen.md`.

## Als er iets misloopt

| Probleem | Wat doen |
|---|---|
| De app meldt dat de verbinding met het ERP of Outlook verlopen is | [Stappen te beschrijven zodra de app en connectors bestaan] |
| De assistent doet iets vreemds bij een mail | Bewaar de mail (geanonimiseerd) als nieuwe testmail en vraag Claude waarom |
| Niets werkt | Fie werkt gewoon verder in Outlook: de mailbox blijft altijd manueel te behandelen |

## Afspraken

- Enkel de beheerders wijzigen deze map. Gebruikers geven verbeterpunten door aan de beheerders.
- Geen echte klantgegevens in git, enkel in `testmails/_lokaal/`.
- Grote keuzes noteren in `beslissingen.md`.
