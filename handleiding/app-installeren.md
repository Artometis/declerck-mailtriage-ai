# De app installeren bij Fie (of een collega)

De app is een Claude-artifact: een pagina binnen Claude. Ze staat niet op de pc van Fie. Bij elke start haalt de app de laatst gepubliceerde versie op.

> **Nog te beslissen** (Kristien en Frederik): krijgt Fie een **snelkoppeling in haar browser** of een **geïnstalleerde app (Windows) op haar pc**? Zie de open punten in `beslissingen.md`. Hieronder staan beide manieren.

## 1. Vooraf (eenmalig, door een beheerder)

1. **Claude-account:** Fie heeft een account in de De Clerck-organisatie.
2. **Groep:** Fie zit in de groep die toegang krijgt tot de app (voorstel: **Onthaal**). Een vervanger of de collega van woensdag voeg je later gewoon aan de groep toe.
3. **Delen:** open de artifact "Offertetriage live" in claude.ai › **Delen** › kies de groep (niet "iedereen in de organisatie", nooit "iedereen met de link").
4. **Mailbox:** Fie heeft in Outlook toegang tot de gedeelde mailbox offerteaanvragen@.

## 2. Koppelingen in het account van Fie (eenmalig, samen met Fie)

In claude.ai › Instellingen › Connectors, aangemeld als Fie:

1. **Microsoft 365** koppelen en aanmelden met haar De Clerck-account.
2. Controleren dat **"De-clerck MCP Vlaams adressenregister"** er staat, met exact die naam.

## 3. De app op haar pc zetten

**Manier A: geïnstalleerde app (Windows)**
1. Open de link van de app in claude.ai, aangemeld als Fie.
2. Kies in het menu van de app de optie om ze als Windows-app te installeren.
3. Maak het icoon vast aan de taakbalk.

Voordeel: eigen venster en eigen icoon, geen chat of rest van claude.ai in beeld.

**Manier B: snelkoppeling in de browser**
1. Open de link van de app in de browser van Fie, aangemeld in claude.ai.
2. Maak een bladwijzer in de bladwijzerbalk (en eventueel een snelkoppeling op het bureaublad).

Voordeel: niets te installeren. Nadeel: de app opent als tabblad in claude.ai en Fie kan in de rest van claude.ai verdwalen.

## 4. Eerste start (samen met Fie)

1. Start de app via het icoon of de bladwijzer.
2. Klik **eenmalig** op "Toestaan" als claude.ai toestemming vraagt voor Outlook en de adrescontrole.
3. Controleer dat de mails laden en dat bij een websiteformulier de adrescontrole verschijnt.
4. Sluit de app, herstart de pc en start opnieuw. Fie mag dan niets meer hoeven te doen.

## Nieuwe versies

- Fie hoeft niets opnieuw te installeren. Bij de volgende start, of op een rustig moment terwijl de app open staat, krijgt ze de nieuwe versie.
- Een `git commit`/`push` alleen verandert niets voor Fie. Pas wanneer de artifact opnieuw **gepubliceerd** wordt, ziet ze de wijziging.
- Gebruikt een nieuwe versie een extra koppeling (bv. het ERP), dan moet Fie de eerste keer opnieuw op "Toestaan" klikken.
- Is de app met Fie gedeeld op een vaste versie, dan blijft ze op die versie tot een beheerder in claude.ai › Delen de gedeelde versie vooruitzet. Nog te testen in de praktijk.
- Fie krijgt enkel geteste versies; uitproberen gebeurt in de testversie. Zie [werkwijze.md](werkwijze.md) › Testversie en versie van Fie.

## Problemen

| Melding in de app | Wat doen |
|---|---|
| "Microsoft 365 is niet gekoppeld" | Stap 2 opnieuw. |
| "De verbinding met Microsoft 365 is verlopen" | claude.ai › Instellingen › Connectors › opnieuw verbinden. |
| "Heb je toegang tot de mailbox offerteaanvragen@?" | IT vragen om Fie toegang te geven tot de gedeelde mailbox. |
| Adrescontrole werkt niet | Nagaan of de connector "De-clerck MCP Vlaams adressenregister" gekoppeld is en online staat. |
| Fie ziet de app niet | Zit ze in de juiste groep, en is de app met die groep gedeeld? |
