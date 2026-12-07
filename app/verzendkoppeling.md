# Verzendkoppeling: mails versturen "namens" offerteaanvragen@

Opdracht voor IT en voor wie de koppeling bouwt. Achtergrond en beslissing: `beslissingen.md` › 2026-12-07 "Mails naar klanten vertrekken namens offerteaanvragen@". Nog niet gebouwd.

## Wat het moet doen

Fie klikt in de app op "Versturen" bij een conceptmail. De mail vertrekt dan:

- **vanuit** offerteaanvragen@de-clerck.be, **namens** de persoon die klikt. De klant ziet: "Fie … namens Offerteaanvragen De Clerck";
- als **antwoord in hetzelfde gesprek** als de mail van de klant (zodat de app en Outlook het antwoord bij de juiste aanvraag zetten);
- met een **kopie in Verzonden items van de gedeelde mailbox**, zodat ook Tine en wie zonder de app werkt, ziet wat vertrok.

Antwoordt de klant, dan komt dat in offerteaanvragen@ terecht.

## Waarom een eigen koppeling

De Microsoft 365-koppeling in claude.ai kan dit niet (nagegaan op 2026-12-07):

- ze heeft `Mail.Read.Shared` (lezen in de gedeelde mailbox), maar niet `Mail.Send.Shared` of `Mail.ReadWrite.Shared`;
- concepten komen in de eigen mailbox van wie aangemeld is;
- verzenden met een andere afzender of een ander antwoordadres dan de aangemelde persoon wordt geweigerd.

## Wat IT moet instellen

1. **Testmailbox:** offertes-test@de-clerck.be, aangemaakt door Bart op 2026-12-07. Testen gebeurt nooit op de live mailbox en enkel naar eigen testadressen.
   - Stand op 2026-12-07: "Verzenden namens" (punt 2) en de kopie in Verzonden items (punt 3) zijn nog **niet** ingesteld. Bart kan nog geen PowerShell met `Connect-ExchangeOnline` gebruiken; hij wacht op de IT-partner (volgens hem ontbreekt een geactiveerde Azure-licentie). Kristien antwoordde dezelfde dag: volgens haar is geen Azure-licentie nodig (gratis module ExchangeOnlineManagement, vanaf elke pc). Ze stuurde ook een korte uitleg over de app-registratie (punt 4 en 5) mee voor de IT-partner.
2. **Verzenden namens** (Exchange, *Send on Behalf*): voor Fie, Tine en de beheerders die testen, op de testmailbox en later op offerteaanvragen@. Enkel deze personen; dit recht bepaalt wie mag verzenden.
   - Voor een gedeelde mailbox kan dit **niet** in het Exchange-beheercentrum, enkel met PowerShell: `Set-Mailbox -Identity <mailbox> -GrantSendOnBehalfTo @{Add="<persoon>"}`. Met `@{Add=…}` worden personen toegevoegd zonder de bestaande te overschrijven.
   - Geef deze personen **geen "Verzenden als"** (*Send As*). Heeft iemand beide rechten, dan krijgt "Verzenden als" voorrang. De mail lijkt dan van de gedeelde mailbox te komen, zonder de naam van Fie.
   - Wat de klant ziet: "Fie … namens Offerteaanvragen De Clerck". Een antwoord gaat naar de gedeelde mailbox.
3. **Kopie in de gedeelde mailbox:** op de gedeelde mailbox de Exchange-instelling `MessageCopyForSendOnBehalfEnabled` aanzetten, zodat een verzonden mail ook in de Verzonden items van de gedeelde mailbox komt.
4. **App-registratie in Microsoft Entra** voor de koppeling, met **gedelegeerde** rechten (de koppeling handelt als de aangemelde persoon, niet als zichzelf): `Mail.Send.Shared`, `Mail.ReadWrite.Shared`, `User.Read`, `offline_access`. Geen toepassingsrechten ("application permissions"): die zouden in elke mailbox van De Clerck mogen verzenden.
5. Beheerderstoestemming ("admin consent") voor die app-registratie.

## Hoe de koppeling werkt (voor wie bouwt)

- Een kleine MCP-server, zoals de adres-MCP (bv. op Cloudflare Workers), toegevoegd als eigen connector in claude.ai. Voorstel naam: "Mail versturen" (claude.ai zet er "De-clerck MCP" voor).
- **Aanmelden per persoon** met het Microsoft-account van De Clerck (OAuth via de app-registratie hierboven). Zo staat elke verzonden mail op naam van wie klikte, en geldt het Exchange-recht "Verzenden namens".
- **Vaste afzender:** de koppeling verzendt enkel vanuit de gedeelde mailboxen in haar eigen instellingen (eerst de testmailbox, later offerteaanvragen@; de service-mailbox kan later volgen). De app kan geen ander adres opgeven.
- **Functies**, beperkt tot wat nodig is:
  - `antwoord_versturen`: antwoord op een mail in de gedeelde mailbox (mail-ID, tekst; eventueel aangepast onderwerp met het referentienummer). Maakt het antwoord in het gesprek en verstuurt het.
  - `mail_versturen`: nieuwe mail vanuit de gedeelde mailbox (aan, onderwerp, tekst), bv. doorsturen naar Maldex.
  - Beide eerst als **proef** (standaard): toont afzender, ontvangers, onderwerp en tekst zonder te verzenden. Pas na de klik van Fie dezelfde oproep zonder proef (harde regel 1).
- Geen bijlagen, geen verwijderen, geen regels of doorsturingen instellen.
- Duidelijke Nederlandstalige foutmeldingen, bv. "Je hebt geen recht om namens offerteaanvragen@ te verzenden. Vraag het aan IT."

Te testen bij het bouwen: dat het antwoord echt in hetzelfde gesprek komt, dat de klant "namens" ziet, en waar de verzonden mail terechtkomt (Verzonden items van de persoon en van de gedeelde mailbox).

## Voor de koppeling live gaat

- [ ] Akkoord van Fie en Frederik om vanuit de live mailbox te verzenden. Daarna harde regel 2 in `CLAUDE.md` aanpassen.
- [ ] Handtekeningen en toon bevestigd met Fie en Tine (`mailboxes/offertes/sjablonen.md`).
- [ ] Getest op de testmailbox, met een testadres als klant.
- [ ] Wie onderhoudt de koppeling na de overdracht [te bevestigen].
