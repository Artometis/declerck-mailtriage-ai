# Beslissingen en open punten

## Beslissingen

### 2026-12-04: Fie werkt met een app, niet met Claude zelf

Fie krijgt een eenvoudige app met overzicht, detail en knoppen, geen chat. **Waarom:** Fie is geen AI-gebruiker; de app leidt haar door de stappen en de goedkeuringsregels zitten in de knoppen.

### 2026-12-04: De app wordt een Claude-artifact, geen eigen maatwerk-app

**Waarom:** de interne beheerders zijn geen ontwikkelaars. Een artifact vraagt geen servers of programmeerwerk en is via Claude aan te passen. Een eigen app zou De Clerck afhankelijk houden van een ontwikkelaar.
**Gevolg:** de app werkt enkel binnen Claude (Claude-account nodig voor Fie). Om dat op te vangen blijven instructies, regels, sjablonen en testmails provider-neutraal in `mailboxes/`; bij een overstap moet enkel het scherm opnieuw.

### 2026-12-04: Eén opbouw per mailbox

Elke mailbox krijgt een eigen map met instructies, regels, sjablonen en testmails. **Waarom:** de service-mailbox volgt, en de beheerders moeten die zelf kunnen opzetten.

## Open punten

- [ ] Fie: Word-overzicht van mailtypes en haar triageflow (week van 7 december).
- [ ] Frederik: voorbeeldmails (formulier en vrije mails, alle types).
- [ ] MCP-login van de ERP-leverancier.
- [ ] Nagaan of de ERP-MCP bereikbaar is vanuit claude.ai en of test en live strikt gescheiden zijn (Frederik testte al in Claude Cowork).
- [ ] Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- [ ] Beslissen wat in de eerste versie zit (overzichtsscherm, versturen van concepten, ERP-project aanmaken).
- [ ] Rangorde prioriteit en lijst Waasland-gemeenten (Fie en Frederik).
- [ ] Criteria service-mails (Fie).
- [ ] Wie zijn de interne beheerders?
