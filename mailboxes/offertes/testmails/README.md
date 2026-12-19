# Testmails (offertes)

Voorbeeldmails om te controleren of de assistent doet wat we verwachten. Laat ze opnieuw lopen na elke wijziging aan instructies, regels of sjablonen.

## Opbouw

Per voorbeeld twee bestanden met hetzelfde nummer:

- `001-mail.md` (of `.eml`): de mail zelf, **geanonimiseerd**;
- `001-verwacht.md`: wat de assistent moet besluiten.

### Inhoud van `-verwacht.md`

```
Bakje: offerte particulier | aannemer / aanbesteding | accessoires | enkel poort | service | niet voor ons | onzeker
Compleet: ja | nee
Ontbreekt: gsm, werfadres
Adres: gevonden | voorstel | niet gevonden | geen adres
Regio: Waasland | buiten regio | onbekend
Bestaande klant: ja | doorverwezen | nee | onzeker
Grootte: aantal stuks + degelijk | klein
Let op: ...
Reden prioriteit: ...
Voorgestelde actie: ...
```

## Privacy

- In deze map (en dus in git) enkel **geanonimiseerde** mails: verzonnen namen, nummers en adressen in plaats van echte.
- Echte voorbeeldmails van Frederik gaan in `_lokaal/`. Die map wordt niet mee bewaard in git (zie `.gitignore`).

## Stand

001 tot 016: geanonimiseerde versies van de 16 voorbeeldmails van Frederik (december 2026). Namen, e-mails, telefoonnummers, straten en firma's zijn verzonnen; gemeenten, aantallen en de aard van de vraag zijn behouden omdat die de triage bepalen.

- 001 tot 006: offerteformulier website
- 007, 008, 010 tot 013: contactformulier website

017: verzonnen voorbeeld (niet van Frederik) voor het bakje "enkel poort" (Maldex), toegevoegd op 2026-12-07. Contactformulier website.
- 009, 014 tot 016: doorgestuurde vrije mails (particulier en aannemers)

018: geanonimiseerde volledige aanvraag die Fie volledig verwerkte (werkwijze van 2026-12-07), offerteformulier website. Het verwachte resultaat bevat ook het **ERP-voorstel** (klant- en projectfiche) en de manuele stappen daarna.
019: geanonimiseerde aanvraag van een bestaande klant met al een offerte op hetzelfde adres (voorbeeld van Fie, 2026-12-04). Test de melding van eerdere projecten en het concept "Zelfde aanvraag?". Het bakje is nog [te bevestigen met Frederik].

Waar het verwachte resultaat afhangt van een beslissing die nog niet genomen is, staat [te bevestigen].
