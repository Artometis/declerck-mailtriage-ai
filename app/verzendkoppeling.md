# Verzendkoppeling: wat de app ervan verwacht

De koppeling zelf (wat IT moet instellen, hoe ze gebouwd en getest wordt, de stand van zaken) staat **enkel** in de repo **declerck-mcp-gedeelde-mailbox** (`opdracht.md`), op GitHub: https://github.com/Artometis/declerck-mcp-gedeelde-mailbox. Pas het daar aan, niet hier.

Waarom er een koppeling is: `beslissingen.md` › 2026-12-07 "Mails naar klanten vertrekken namens offerteaanvragen@" en "De verzendkoppeling kan ook mails verplaatsen naar afgesproken submappen".

## Wat de app gebruikt

- Connector in claude.ai: **"De-clerck MCP Gedeelde mailbox"** (sinds 2026-12-14). De naam moet exact zo blijven, anders vindt de app hem niet.
- `antwoord_versturen`: antwoord op een mail van de klant, in hetzelfde gesprek, namens wie klikt.
- `mail_versturen`: nieuwe mail vanuit de gedeelde mailbox, bv. doorsturen naar Maldex.
- `mail_verplaatsen`: een behandelde mail naar een afgesproken submap, of terug naar de inbox ("Toch weerhouden"). Wanneer: zie `mailboxes/offertes/regels.md` › Niet weerhouden.

Toegelaten mappen voor `mail_verplaatsen`: **"Inbox"** en **"Inbox/Niet weerhouden"**.

## Afspraken voor de app

- Elke actie eerst als **proef** (de standaard); die geeft een **bevestigingscode** terug. Pas na de klik van Fie volgt dezelfde oproep met `proef=false` en die code (harde regel 1). Een echte oproep wordt nooit automatisch herhaald.
- De app stuurt enkel de **tekst**, zonder groet of handtekening: de koppeling zet "Met vriendelijke groeten," en de handtekening van wie klikt eronder.
- Na verplaatsen het **nieuwe mail-ID** (`nieuwMailId`) bewaren dat de koppeling teruggeeft, en de vaste `internetMessageId` als tweede sleutel. Anders vindt de app de mail niet meer terug.
- De koppeling heeft per mailbox een **stand test of live**, in haar eigen instellingen (niet in de app). In de stand test gaat een mail naar wie klikt, met "[TEST → echte ontvanger]" in het onderwerp, en enkel naar adressen op @de-clerck.be. De app hoeft daarvoor niets te doen; ze toont wat de proef teruggeeft. offertes-test@ blijft altijd op test; offerteaanvragen@ gaat pas op live bij de vrijgave van de eerste functie die verzendt.
- De test-app werkt op offertes-test@ en gebruikt de koppeling sinds 2026-12-14 voor Versturen en Niet weerhouden (zie `README.md` › Test-app). In de live mailbox verstuurt en verplaatst de app pas iets voor een functie die vrijgegeven is, na een geslaagde test en het akkoord van Fie en Frederik (harde regel 2).
