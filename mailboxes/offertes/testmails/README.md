# Testmails (offertes)

Voorbeeldmails om te controleren of de assistent doet wat we verwachten. Laat ze opnieuw lopen na elke wijziging aan instructies, regels of sjablonen.

## Opbouw

Per voorbeeld twee bestanden met hetzelfde nummer:

- `001-mail.md` (of `.eml`): de mail zelf, **geanonimiseerd**;
- `001-verwacht.md`: wat de assistent moet besluiten.

### Inhoud van `-verwacht.md`

```
Soort: offerteaanvraag | service | onzeker
Compleet: ja | nee
Ontbreekt: gsm, werfadres
Prioriteit: [niveau]
Reden prioriteit: ...
Bestaande klant: ja | nee | onzeker
Voorgestelde actie: ...
```

## Privacy

- In deze map (en dus in git) enkel **geanonimiseerde** mails: verzonnen namen, nummers en adressen in plaats van echte.
- Echte voorbeeldmails van Frederik gaan in `_lokaal/`. Die map wordt niet mee bewaard in git (zie `.gitignore`).

## Stand

Nog leeg: wacht op de voorbeeldmails van Frederik (formulier en vrije mails, alle types).
