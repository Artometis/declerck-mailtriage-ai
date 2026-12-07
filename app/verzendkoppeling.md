# Verzendkoppeling: wat de app ervan verwacht

De koppeling zelf (wat IT moet instellen, hoe ze gebouwd en getest wordt, de stand van zaken) staat **enkel** in de repo **declerck-mcp-gedeelde-mailbox** (`opdracht.md`), op GitHub: https://github.com/Artometis/declerck-mcp-gedeelde-mailbox. Pas het daar aan, niet hier.

Waarom er een koppeling is: `beslissingen.md` › 2026-12-07 "Mails naar klanten vertrekken namens offerteaanvragen@" en "De verzendkoppeling kan ook mails verplaatsen naar afgesproken submappen".

## Wat de app gebruikt

- Connector in claude.ai: "Gedeelde mailbox" [naam te bevestigen].
- `antwoord_versturen`: antwoord op een mail van de klant, in hetzelfde gesprek, namens wie klikt.
- `mail_versturen`: nieuwe mail vanuit de gedeelde mailbox, bv. doorsturen naar Maldex.
- `mail_verplaatsen`: een behandelde mail naar een afgesproken submap, of terug naar de inbox ("Toch weerhouden"). Wanneer: zie `mailboxes/offertes/regels.md` › Niet weerhouden.

## Afspraken voor de app

- Elke actie eerst als **proef**; pas na de klik van Fie echt uitvoeren (harde regel 1).
- Na verplaatsen het **nieuwe mail-ID** bewaren dat de koppeling teruggeeft (en de `internetMessageId` als tweede sleutel). Anders vindt de app de mail niet meer terug.
- Tot de koppeling er is en Fie en Frederik akkoord gaven, verstuurt en verplaatst de app niets in de live mailbox (harde regel 2).
