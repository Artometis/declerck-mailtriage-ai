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

## Testversie en versie van Fie

Er zijn twee aparte artifacts (zie ook `app/README.md` › Testfase en vrijgeven per use case):

| | Testversie | Versie van Fie |
|---|---|---|
| Artifact | "Offertetriage test" | de app van Fie |
| Wie | de beheerders | Fie (en wie haar vervangt) |
| Mailbox | offertes-test@ | offerteaanvragen@ |
| Bijgewerkt | bij elke wijziging | enkel na een geslaagde test en akkoord |

Zo kan je iets uitproberen zonder dat Fie het merkt.

**Een wijziging tot bij Fie brengen:**

1. Laat het juiste MD-bestand of de app aanpassen.
2. Laat alle testmails opnieuw lopen (zie Testen hierboven).
3. Vraag: *"Publiceer de testversie."* Probeer de wijziging uit in de testversie, op offertes-test@.
4. Vraag akkoord aan Fie en Frederik.
5. Vraag: *"Zet de geteste versie over naar de app van Fie."* Enkel de vrijgegeven functies staan daar aan.
6. Laat de vrijgave noteren in `beslissingen.md` en bewaar als nieuwe versie.

**Goed om te weten:**

- Een wijziging in deze map verandert niets in de app. Pas wanneer het artifact opnieuw **gepubliceerd** wordt, krijgt wie de app opent de nieuwe versie (bij de volgende start, of op een rustig moment terwijl de app openstaat). Fie hoeft niets opnieuw te installeren.
- Is het artifact met Fie gedeeld **op een vaste versie**, dan blijft zij op die versie tot een beheerder in claude.ai › Delen de gedeelde versie vooruitzet. Kijk dat na bij elke vrijgave.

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
