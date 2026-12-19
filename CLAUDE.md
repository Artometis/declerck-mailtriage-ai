# CLAUDE.md

Deze map bevat de AI-assistent die mailboxen van De Clerck Ramen en Deuren helpt triëren. De eerste mailbox is **offertes** (offerteaanvragen); de **service**-mailbox volgt later met dezelfde opbouw.

Taal: alles in het **Nederlands (Vlaams)**, ook je antwoorden aan wie deze map beheert.

## Voor wie is dit

- **Fie** (onthaal) gebruikt de app. Zij werkt niet met Claude zelf, enkel met de app.
- **De interne beheerders** van De Clerck onderhouden deze map met jouw hulp. Het zijn geen ontwikkelaars. Leg dus uit in gewone taal, stel voor vóór je iets groots wijzigt, en bewaar wijzigingen als nieuwe versie (git commit) met een duidelijke Nederlandstalige boodschap wanneer ze dat vragen.
- **Artometis** zette het project op en draagt het over. Doel: De Clerck beheert dit zelf.

## Hoe de map in elkaar zit

| Map/bestand | Wat erin staat |
|---|---|
| `mailboxes/<naam>/instructies.md` | Wat de assistent met elke mail doet, stap voor stap |
| `mailboxes/<naam>/regels.md` | Volledigheid, prioriteit, regio's: de regels die Fie en Frederik bepalen |
| `mailboxes/<naam>/sjablonen.md` | Conceptmails (bv. vraag om extra info) |
| `mailboxes/<naam>/testmails/` | Voorbeeldmails met het verwachte resultaat, om wijzigingen te testen |
| `app/` | De app voor Fie (Claude-artifact). Nog niet gebouwd |
| `koppelingen/` | Externe koppelingen van De Clerck (bv. de adres-MCP): waar de code staat, de deployment van De Clerck, open punten. `admin2win-uitbreidingen.md`: wat de Admin2Win-MCP extra zou moeten kunnen |
| `handleiding/` | Werkwijze voor de beheerders: regel aanpassen, testen, terugdraaien, problemen |
| `beslissingen.md` | Logboek van genomen beslissingen en waarom |

Regels en teksten horen in de MD-bestanden, **niet** verstopt in de code van de app. De app leest ze in.

## Harde regels (gelden altijd, voor elke mailbox)

1. **Niets wordt automatisch uitgevoerd.** Een mail naar een klant versturen of een record in het ERP aanmaken gebeurt enkel na een klik van Fie.
2. **Live mailbox: enkel lezen, tot een use case vrijgegeven is.** Fie en Frederik lieten de live mailbox offerteaanvragen@ toe om te lezen op 2026-12-05. Verzenden en verplaatsen test je op de testmailbox **offertes-test@** (koppeling in de stand test: mails gaan enkel naar wie klikt). In de live mailbox pas per use case, na een geslaagde test en het akkoord van Fie en Frederik, genoteerd in `beslissingen.md`. Testen van regels gebeurt nog altijd op de voorbeeldmails.
3. **ERP: enkel de testomgeving** zolang we testen. Nooit schrijven in live.
4. **Verzin geen gegevens.** Ontbreekt iets, zeg dat en vraag het.
5. **Geen prijzen** berekenen of beloven.
6. **Klantgegevens zijn vertrouwelijk.** Enkel geanonimiseerde voorbeeldmails in git; echte mails in `testmails/_lokaal/` (staat in `.gitignore`).
7. Alles tussen **[te bevestigen]** is nog niet beslist. Vul het niet zelf in; vraag het.
8. Schrijf instructies **provider-neutraal** (geen Claude-specifieke trucs in `mailboxes/`), zodat een andere AI-aanbieder ze kan gebruiken.

## Werkwijze bij een wijziging

1. Pas het juiste MD-bestand aan (meestal `regels.md` of `sjablonen.md`).
2. Laat alle testmails van die mailbox opnieuw lopen en toon wat er veranderde tegenover het verwachte resultaat.
3. Noteer een beslissing in `beslissingen.md` als het om een keuze gaat (niet voor een tikfout).
4. Bewaar als nieuwe versie wanneer de beheerder dat vraagt.

## Nieuwe mailbox toevoegen

Kopieer `mailboxes/offertes/` naar `mailboxes/<naam>/`, maak de inhoud leeg waar die offerte-specifiek is, en vul samen met de beheerder in. Zie `handleiding/werkwijze.md`.
