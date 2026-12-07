# Beslissingen en open punten

## Beslissingen

### 2026-12-07: "Verzenden namens" getest op offertes-test@; we houden "namens"

Bart zette op offertes-test@ "Verzenden namens" en `MessageCopyForSendOnBehalfEnabled` voor Kristien (PowerShell). Getest door de beheerder op 2026-12-07:

- **Outlook op het web:** verzenden vanuit offertes-test@ werkt. De kopie komt in Verzonden items van offertes-test@ (niet in de eigen Verzonden items), maar verschijnt pas na enkele minuten in de zoekresultaten.
- **Outlook op de pc (exe):** nog geweigerd ("Undeliverable", SendAsDenied). Vermoedelijk heeft Outlook op de pc het nieuwe recht nog niet opgehaald (adresboek, tot 24 uur). Morgen opnieuw testen.
- **Wat de klant ziet:** Gmail (web) en de Outlook-app op de gsm tonen enkel "offertes-test", zonder "namens". Outlook op de pc en op het web zouden "Kristien namens offertes-test" tonen; nog niet getest.

**Beslist (door de beheerder):** we houden "Verzenden namens", zoals in de beslissing hieronder. Wie Outlook gebruikt, ziet dat de mail van Fie komt; voor de rest verandert er niets tegenover "Verzenden als".
**Waarom niet "Verzenden als":** dat lost het Gmail-probleem niet op (de naam van Fie valt dan overal weg) en zou nieuwe rechten bij Bart en een aanpassing van de verzendkoppeling vragen.
**Gevolg:** veel klanten gebruiken Gmail of een gsm en zien de naam van Fie dus niet als afzender. Het persoonlijke contact moet vooral uit de **handtekening** en de toon van de sjablonen komen. Fie en Frederik op de hoogte brengen.

### 2026-12-07: Testfase op de testmailbox offertes-test@, daarna vrijgeven per use case

Voorstel van de beheerder. We testen de echte app, met de echte koppelingen, op de testmailbox **offertes-test@de-clerck.be**. Bij de go-live wijzen we enkel naar de echte mailbox en het echte ERP-dossier; aan de koppelingen verandert dan niets meer.

- **Twee apps.** "Offertetriage test" voor de beheerder: testmailbox, ERP-dossier ts2 (lezen en schrijven) en het adressenregister (live). "Offertetriage" voor Fie: offerteaanvragen@. Fie werkt intussen verder zoals nu, in Outlook.
- **Echte mails in de testmailbox.** Een regel in Exchange stuurt van elke mail die op offerteaanvragen@ binnenkomt een kopie naar offertes-test@. Zo testen we met echte aanvragen zonder iets te doen in de live mailbox. De klantgegevens blijven binnen Microsoft 365. Bij de go-live gaat de regel uit. Gevraagd aan Bart op 2026-12-07, samen met Full Access voor Kristien op offertes-test@.
- **Stand test of live in de verzendkoppeling.** In de eigen instellingen van de koppeling staan beide mailboxen, elk met een stand. In de stand **test** stuurt de koppeling een mail naar wie aangemeld is (wie klikt) in plaats van naar de echte ontvanger, zet ze "[TEST → echte ontvanger]" voor het onderwerp en weigert ze elk adres dat niet op @de-clerck.be eindigt. De proef toont dat vóór de klik. In de stand **live** gaat de mail naar de klant. De omleiding zit in de koppeling en niet in de app, zodat een fout in de app nooit een klant kan bereiken. Beide mailboxen beginnen in de stand test. Uitwerking: repo declerck-mcp-gedeelde-mailbox (`opdracht.md`).
- **"Verzenden namens" eerst enkel op de testmailbox.** Bart zet de rechten in Exchange eerst op offertes-test@. Pas als dat daar werkt (namens zichtbaar, antwoord in hetzelfde gesprek, kopie in Verzonden items), zet hij hetzelfde op offerteaanvragen@, vóór de eerste use case met verzenden voor Fie.
- **Vrijgeven per use case.** Elke functie (bv. ontvangstbevestiging versturen, verplaatsen naar "Niet weerhouden") heeft een schakelaar in de app. In de app van Fie staat een functie pas aan als ze in de test-app goed werkt en Fie en Frederik akkoord gaven; elke vrijgave wordt hier genoteerd. Schrijft een functie in de live mailbox (verzenden, verplaatsen), dan zet de beheerder bij die vrijgave offerteaanvragen@ in de koppeling op live.
- **ERP.** De test-app leest en schrijft in ts2. In de app van Fie wordt pas in het ERP geschreven als het live dossier gebruikt mag worden (harde regel 3).

**Waarom:** zo testen we wat Fie echt zal gebruiken, met echte mails, zonder risico voor klanten. Fie krijgt sneller iets bruikbaars, en een go-live is telkens één kleine, geteste stap.
**Gevolg:** harde regel 2 in `CLAUDE.md` aangepast. Verzenden en verplaatsen in de live mailbox gebeurt nog altijd pas na akkoord van Fie en Frederik, maar dan per use case.
**Nog te bevestigen:** de volgorde van de use cases die we vrijgeven [te bevestigen met Fie en Frederik].

### 2026-12-07: De verzendkoppeling wordt beschreven in haar eigen repo, niet hier

De koppeling wordt gebouwd in een aparte repo, declerck-mcp-gedeelde-mailbox (https://github.com/Artometis/declerck-mcp-gedeelde-mailbox). Wat IT moet instellen, hoe ze gebouwd en getest wordt en hoe ver het staat, wordt **enkel daar** bijgehouden (`opdracht.md`). `app/verzendkoppeling.md` hier is ingekort tot wat de app van de koppeling verwacht.
**Waarom:** twee volledige beschrijvingen lopen vroeg of laat uit elkaar. Hier blijven de beslissingen (waarom) en de regels (wanneer verzenden of verplaatsen); daar de techniek.

### 2026-12-07: De verzendkoppeling kan ook mails verplaatsen naar afgesproken submappen

Voorstel van de beheerder: behandelde mails (bv. niet weerhouden) gaan naar een submap van de gedeelde mailbox, zodat de inbox enkel onbehandelde mails toont en de rest toch bewaard blijft. Dat kan met dezelfde koppeling en hetzelfde recht (`Mail.ReadWrite.Shared`); er is geen extra recht van IT nodig. Enkel naar een vaste lijst van mappen, eerst als proef en pas na een klik van Fie, nooit verwijderen. Uitwerking: repo declerck-mcp-gedeelde-mailbox (`opdracht.md`) › `mail_verplaatsen`.
**Gevolg:** welke submappen en hoe ze heten [te bevestigen met Fie]. Verplaatsen in de live mailbox valt onder hetzelfde akkoord van Fie en Frederik als verzenden (harde regel 2).

### 2026-12-07: Mails naar klanten vertrekken "namens" offerteaanvragen@, via een eigen verzendkoppeling

Fie stuurt nu soms mails vanuit haar persoonlijke account, omdat dat persoonlijker is. Dat persoonlijke contact willen we behouden. Beslist (door de beheerder): mails die Fie vanuit de app verstuurt, vertrekken **vanuit de gedeelde mailbox met haar naam erbij**. De klant ziet als afzender "Fie … namens Offerteaanvragen De Clerck", en het antwoord van de klant komt terug in offerteaanvragen@. Daarbij een handtekening per persoon (wie de aanvraag behandelt; op woensdag Tine) en een persoonlijke toon in de sjablonen.
**Waarom niet vanuit haar eigen account:** dan komt het antwoord van de klant in Fie's eigen mailbox. De app ziet het niet, de status klopt niet meer, en op woensdag kan Tine niet verder.
**Waarom een eigen koppeling:** de Microsoft 365-koppeling in claude.ai kan de gedeelde mailbox lezen, maar niet vanuit die mailbox verzenden. Nagegaan op 2026-12-07: het recht `Mail.Send.Shared` ontbreekt, concepten komen in de eigen mailbox van wie aangemeld is, en een andere afzender of een ander antwoordadres wordt geweigerd. Zonder eigen koppeling zou de app dus vanuit Fie's persoonlijke adres verzenden. Daarom komt er een eigen verzendkoppeling (MCP), zoals voor het adressenregister. Uitwerking: repo declerck-mcp-gedeelde-mailbox (`opdracht.md`); wat de app ervan gebruikt: `app/verzendkoppeling.md`.
**Gevolg:** werk voor IT (rechten in Microsoft 365 en Exchange) en voor wie de koppeling bouwt [te bevestigen: Artometis of IT]. Tot de koppeling er is, verstuurt de app niets. Verzenden vanuit de live mailbox wijzigt harde regel 2 ("enkel lezen") en vraagt eerst het akkoord van Fie en Frederik. Bouwen en testen gebeurt met een testmailbox.
**Afgewezen:** de app maakt de tekst en Fie verzendt in Outlook (werkt, maar elke keer overschakelen naar Outlook); verzenden vanuit Fie's eigen account met een kopie naar offerteaanvragen@ (antwoorden komen enkel bij Fie).

### 2026-12-07: Fie's Outlook-categorieën worden statussen, bakjes en een logboek in de database van de app

Fie legde uit wat haar Outlook-categorieën betekenen. Ze worden in de app geen losse vlaggen meer, maar drie soorten gegevens (zie `mailboxes/offertes/regels.md` › Statussen, › Bakjes, › Doorsturen en › Logboek):

- **status**, precies één per aanvraag: Wachten op feedback → extra info gevraagd; Doorgestuurd FDC → navraag bij Frederik; AFWACHTEN! → geparkeerd na navraag; TZ → uitgenodigd in toonzaal; Carlos Maldex → doorgestuurd naar Maldex; Acc. → doorgestuurd naar accessoires; Buiten radius! → niet weerhouden (reden buiten regio);
- **bakje**: twee nieuwe bakjes, "accessoires" (enkel rolluiken, screens, muggenramen) en "enkel poort" (enkel een sectionaalpoort, voor Maldex);
- **logboek**: wat gebeurde, wanneer en door wie. "Opgebeld" wordt een gebeurtenis, want het kan meermaals. "DLM" (doorgemaild naar de collega van woensdag) valt weg: daarvoor dienen "In behandeling door …" en het logboek.

**Waarom:** in Outlook kan een mail meerdere categorieën tegelijk krijgen, en dan is niet duidelijk waar een aanvraag staat. Een soort aanvraag (accessoires) of een gebeurtenis (gebeld) is geen stap in de opvolging.
**Wijzigt de beslissing van 2026-12-05 (Opvolging per mail):** de status staat niet langer in de eerste plaats als categorie in Outlook, maar in de database van de app. Of de app ze ook als categorie in Outlook zet, hangt af van de test met de gedeelde mailbox (open punt). Bij de start zet de app de bestaande categorieën om naar statussen, na bevestiging van Fie.
**Nog te bevestigen met Fie:** het verschil tussen FDC en AFWACHTEN!, de opvolging bij Maldex, aanvragen met ramen én accessoires, en wat de accessoires-box precies is.

### 2026-12-07: Referentienummer per aanvraag, in elke mail naar de klant

Elke aanvraag krijgt een referentienummer (voorstel: OF-26-0042) dat in het onderwerp en de body staat van elke mail die we sturen, ook naar Frederik of Maldex. De app herkent een antwoord eerst aan de Outlook-conversatie, dan aan het referentienummer, en pas als laatste aan het e-mailadres (dat laatste enkel als voorstel aan Fie). Zie `mailboxes/offertes/regels.md` › Referentienummer.
**Waarom:** een klant antwoordt soms met een nieuwe mail, stuurt door of heeft twee aanvragen lopen. Met het nummer komt zijn antwoord toch bij de juiste aanvraag. Het helpt ook aan de telefoon en tussen Fie en de collega van woensdag.
**Nog te bevestigen:** de vorm van het nummer.

### 2026-12-07: Elke klant krijgt een ontvangstbevestiging

Fie laat elke klant weten dat zijn aanvraag verwerkt is, ook als er geen extra info nodig is. Dat wordt een sjabloon in `mailboxes/offertes/sjablonen.md`; de app zet het klaar, Fie verstuurt (harde regel 1).
**Nog te bevestigen met Fie:** de tekst, voor welke aanvragen, en of een vraag om extra info de bevestiging vervangt of er een tweede mail bij komt.

### 2026-12-07: "Openen in Outlook" opent de mail in de gedeelde mailbox, op het web

De link die Outlook bij een mail meegeeft, bevat de gedeelde mailbox niet. Outlook op het web zocht de mail dan in de eigen mailbox en meldde "Dit bericht is mogelijk verplaatst of verwijderd". De app zet nu `offerteaanvragen@de-clerck.be` in de link (`https://outlook.office365.com/owa/offerteaanvragen@de-clerck.be/?ItemID=…`). Getest door de beheerder: werkt. De nieuwere vorm (`outlook.office.com/mail/…/deeplink/read/…`) gaf een fout (MailboxUnavailableException).
**Gevolg:** de link opent altijd Outlook op het web. De klassieke Outlook kan geen weblinks openen. De nieuwe Outlook kan dat wel, en in de geïnstalleerde app (exe) moet Windows de keuze van programma onthouden ("Always"), anders gebeurt er niets.

### 2026-12-07: Klant opzoeken in Admin2Win, testdossier ts2

De Admin2Win-koppeling (MCP van ETS Informatics) werkt. Het dossier **ts2** is de **testomgeving**: daar mag gelezen en geschreven worden (bevestigd door de beheerder op 2026-12-07). Het live dossier blijft verboden voor schrijven (harde regel 3).
De triage zoekt bij elke mail de klant op in Admin2Win, enkel lezen: eerst op e-mail, dan op naam, dan op adres (zie `mailboxes/offertes/regels.md` › Klant).
**Waarom:** "bestaande klant" weegt het zwaarst in de prioriteit en moet nagekeken worden, niet geraden. Een eerste test toonde meteen waarom Fie moet kunnen kiezen: één e-mailadres stond op twee fiches.
**In de live app (2026-12-07):** connector "Admin2Win (ETS Informatics)", enkel de functie `klanten_zoeken`. Admin2Win zoekt niet op straat; de app zoekt dus op e-mail en daarna op naam.
**Nog te bevestigen met Fie en Frederik:** de zoekvolgorde, of een prospect telt als bestaande klant, en of het live dossier gelezen mag worden zodra de app in gebruik gaat (anders vindt de app enkel klanten die ook in ts2 staan).

### 2026-12-06: Tussenoplossing: de offerte-app bewaart haar gegevens in de database van de app, klaar om te migreren

Tot de CRM-keuze met Frederik gemaakt is, bewaart de offerte-app haar gegevens in de eigen database van de app (gedeeld door wie triëert), niet lokaal op een pc.
**Waarom:** een lokale database is niet gedeeld; de collega van woensdag moet zien wat Fie al deed. Voor de offerte-app alleen spelen rechten per team nog niet.
**Zo blijft migreren eenvoudig:**
- de opslag zit op één plaats in de code (een klein blok met vaste acties); bij een overstap wordt enkel dat blok aangepast;
- het gegevensmodel staat beschreven in `app/gegevensmodel.md` [nog te maken];
- vaste sleutels: de mail-ID uit Outlook en, zodra gekend, het ERP-klantnummer;
- de database kan altijd volledig geëxporteerd worden (JSON) als basis voor de overzetting.
**Gevolg:** de triagestatus (welke mail, welke stap, wie) kan in de app blijven; enkel contactmomenten en opvolging per klant gaan later naar het CRM. Klantgegevens staan tot dan in claude.ai: app enkel delen met wie triëert, bewaartermijn vastleggen.

### 2026-12-05: Rechten per team; een klein CRM komt niet in de database van een app

Frederik wil een klein CRM: het ERP (admin2win) heeft geen CRM-module. Ook de service-mailbox komt erbij. Beslist: **niet iedereen mag alles**, bv. Fie mag geen service-zaken behandelen.
**Waarom geen CRM in de app:** elke app (artifact) heeft haar eigen database en kan die van een andere app niet lezen. Binnen één database gaan rechten enkel per rol (lezer, bijdrager, bewerker), niet per persoon of team. Tabbladen verbergen is een afspraak, geen beveiliging.
**Gevolg:** elke mailbox krijgt een eigen triage-app (offertes voor Fie, service voor het serviceteam), wat aansluit bij "Eén opbouw per mailbox". Klantgegevens (naam, adres, klantnummer) blijven in het ERP; het CRM bewaart enkel contactmomenten en opvolging, gekoppeld via het ERP-klantnummer.
**[te bevestigen] met Frederik:** waar het CRM komt:
- **A.** Een bestaand CRM-pakket (bv. Teamleader, Pipedrive, HubSpot) met rechten per team. Voorstel.
- **B.** CRM-gegevens in de eigen SharePoint van De Clerck, met de Microsoft-rechten per map; elk contactmoment een apart bestand. Gratis, maar eerst testen of de koppeling vanuit een app goed genoeg werkt. SharePoint is geen echte database (de connector werkt met bestanden, niet met lijsten); hooguit een snelle proef.
- **C.** Een eigen database (bv. Cloudflare D1 of Supabase, gehost in de EU) met een eigen MCP-connector, naast de adres-MCP op Cloudflare. Goedkoop en licht, maar login per gebruiker (bv. via het De Clerck Microsoft-account) en de rechten per team moeten zelf gebouwd en onderhouden worden.
- **D.** Een open-source CRM, zelf gehost (bv. EspoCRM, SuiteCRM, Odoo Community). Gratis licentie; gebruikers, teams, rechten en schermen zitten erin. Kost hosting en onderhoud; de apps koppelen via de API of een kleine MCP.

Bij B, C en D: wie onderhoudt het na de overdracht (zelf, IT of Artometis)? Dat botst met "de beheerders zijn geen ontwikkelaars" en moet mee beslist worden.

### 2026-12-06: Regio bepalen met een Waasland-polygoon

Ligt een adres in het Waasland? De app kijkt naar de ligging uit het adressenregister en test of die binnen een polygoon valt (`mailboxes/offertes/waasland.geojson`). Die polygoon is gemaakt uit de officiële gemeentegrenzen van 2025 (Digitaal Vlaanderen) van de 7 gemeenten uit de voorgestelde lijst in `regels.md`. Zonder ligging valt de app terug op de plaatsnaam.
**Waarom:** de plaatsnaam die een klant typt is onbetrouwbaar ("Sint Gillis Waas" werd als buiten regio geklasseerd). De ligging uit het register is dat niet, en een kaart is makkelijker te bespreken dan een lijst namen.
**Gevolg:** de lijst gemeenten blijft [te bevestigen met Frederik] (open punt voor de volgende meeting). De polygoon staat als kopie in de code van de app (een artifact kan de map niet lezen); wie `waasland.geojson` aanpast, laat Claude de app bijwerken.

### 2026-12-05: Adrescontrole via een eigen MCP op het Vlaamse adressenregister

De adrescontrole gebeurt met een eigen MCP-server die het officiële Vlaamse adressenregister bevraagt (repo `Artometis/MCP-Vlaams-Adressenregister`, lokaal `C:\ReposPrive\mcp-vlaams-adressenregister`), online gezet op Cloudflare Workers. De app krijgt per adres: gevonden / voorstel / enkel straat / niet gevonden, de officiële schrijfwijze met postcode, en een link naar Google Maps en Street View.
**Waarom:** het register controleert officieel of een huisnummer bestaat en is gratis, zonder sleutel. Google Maps (ook de MCP van Google) vraagt betaalgegevens, controleert het huisnummer niet en verbiedt het bewaren van resultaten. TomTom is betalend. Een artifact kan het register niet rechtstreeks bevragen, vandaar de MCP.
**Gevolg:** er is een klein programma om te onderhouden en een Cloudflare-account nodig. Geen Street View-foto in de app, enkel een link. Adressen buiten Vlaanderen worden niet gevonden. Dit vervangt de Google Cloud-sleutel uit de beslissing "Adrescontrole hoort bij de triage".
**Sleutel van onze eigen MCP (2026-12-06):** de MCP vraagt een eigen sleutel achteraan het adres. Die staat nooit in git: `.mcp.json` verwijst naar de omgevingsvariabele `ADRESSENREGISTER_MCP_SLEUTEL`, die elke beheerder op de eigen pc instelt.
**Connector in claude.ai (2026-12-06):** de live app gebruikt de connector "De-clerck MCP Vlaams adressenregister" (claude.ai zet zelf "De-clerck MCP" voor de opgegeven naam). De naam moet exact zo blijven, anders vindt de app hem niet. De sleutel werd op 2026-12-06 vernieuwd en staat ook in RoboForm van de beheerder. Toon nooit de connectorpagina in een schermafbeelding: de sleutel staat in het adres.

### 2026-12-05: Live mailbox offerteaanvragen@ toegelaten (enkel lezen)

Fie en Frederik gaven akkoord om met de live mailbox te werken (gemeld door de beheerder op 2026-12-05). Eerste stap: een app die de echte mails **enkel leest** en toont. Er wordt niets verstuurd, verplaatst, gemarkeerd of verwijderd; harde regel 1 blijft gelden. Adrescontrole volgt later. Het ERP blijft beperkt tot de testomgeving.

### 2026-12-05: Opvolging per mail: Outlook-categorie + database bij de app + "in behandeling door"

*Gewijzigd op 2026-12-07: de status staat voortaan in de database van de app (zie de beslissing over Fie's Outlook-categorieën).*

Per mail wordt bijgehouden wat ermee gebeurde:

- de **status** komt als categorie op de mail in Outlook (zichtbaar voor iedereen in de gedeelde mailbox, ook zonder de app);
- de **rest** (gevonden gegevens, bevestigd adres, beslissingen van Fie, datum vraag verstuurd) komt in een database bij de app, gedeeld door iedereen die triëert;
- wie een mail behandelt, zet er automatisch een naam op: **"In behandeling door …"**.

**Waarom:** Fie werkt elke werkdag behalve woensdag; op woensdag neemt een collega over. Die moet in één oogopslag zien wat al gebeurd is en door wie. Dat twee mensen tegelijk aan dezelfde mail werken, is normaal niet het geval; het label is vooral voor de overdracht.
**Gevolg:** de collega van woensdag heeft ook een Claude-account en schrijfrechten op de app nodig. Klantgegevens staan dan ook in de database in claude.ai: de app enkel delen met wie triëert.
**Nog na te gaan:** of de app vanuit claude.ai categorieën kan zetten in de gedeelde mailbox, en of verstuurde antwoorden in de gedeelde mailbox zichtbaar zijn (Exchange-instelling, zie open punten).

### 2026-12-05: Sorteren in bakjes, dan op prioriteit; volledigheid stuurt de actie

Mails komen eerst in een bakje (offerte particulier, aannemer / aanbesteding, service, niet voor ons, onzeker). Binnen "offerte particulier" wordt gesorteerd op klant, regio en grootte. Of een aanvraag volledig is, bepaalt de voorgestelde actie (conceptmail of ERP), niet de plaats in de lijst. **Waarom:** zo zakt een groot project in het Waasland niet weg omdat er een gsm ontbreekt. Aannemers en service vragen een andere opvolging dan particulieren. De exacte rangorde blijft te bevestigen met Fie en Frederik.

### 2026-12-05: Adrescontrole hoort bij de triage

De assistent zoekt elk adres op, zoals Fie dat nu manueel in Google Maps doet, en toont gevonden / voorstel / niet gevonden. De app toont een kaart en, waar mogelijk, een Street View-foto. **Waarom:** klanten maken typfouten en het offerteformulier vraagt geen postcode. **Gevolg:** een Google Cloud-sleutel is nodig; tot die er is, toont de app een link naar Google Maps.

### 2026-12-05: Voorbeeldmails van Frederik verwerkt

16 voorbeeldmails, echt in `testmails/_lokaal/` (niet in git), geanonimiseerd als testmails 001 tot 016. Bespreekpunten voor Frederik (o.a. aanpassingen aan de websiteformulieren) staan in een apart document.

### 2026-12-04: Fie werkt met een app, niet met Claude zelf

Fie krijgt een eenvoudige app met overzicht, detail en knoppen, geen chat. **Waarom:** Fie is geen AI-gebruiker; de app leidt haar door de stappen en de goedkeuringsregels zitten in de knoppen.

### 2026-12-04: De app wordt een Claude-artifact, geen eigen maatwerk-app

**Waarom:** de interne beheerders zijn geen ontwikkelaars. Een artifact vraagt geen servers of programmeerwerk en is via Claude aan te passen. Een eigen app zou De Clerck afhankelijk houden van een ontwikkelaar.
**Gevolg:** de app werkt enkel binnen Claude (Claude-account nodig voor Fie). Om dat op te vangen blijven instructies, regels, sjablonen en testmails provider-neutraal in `mailboxes/`; bij een overstap moet enkel het scherm opnieuw.

### 2026-12-04: Eén opbouw per mailbox

Elke mailbox krijgt een eigen map met instructies, regels, sjablonen en testmails. **Waarom:** de service-mailbox volgt, en de beheerders moeten die zelf kunnen opzetten.

## Open punten

- [ ] **Volgende meeting met Frederik:** Waasland-polygoon bekijken (kaart in de live app of `mailboxes/offertes/waasland.geojson`). Kloppen de 7 gemeenten? Hoort Hamme erbij? Moeten er stukken van buurgemeenten bij (bv. Antwerpen Linkeroever, Zele) of net delen weg? Daarna de lijst in `regels.md` als bevestigd markeren.
- [ ] **Kristien bespreekt met Frederik:** hoe start Fie de app: een **snelkoppeling in haar browser** of een **geïnstalleerde app (Windows) op haar pc**? Beide manieren staan in `handleiding/app-installeren.md`. Voorkeur Kristien: geïnstalleerde app (eigen icoon en venster, geen chat in beeld). Kristien test eerst zelf: installeren, pc herstarten, opnieuw starten.
- [ ] **Kristien:** bepalen welke groepen we in de Claude-organisatie aanmaken om de app mee te delen. Voorstel: **Onthaal** (Fie, de collega van woensdag, vervangers), met **leesrechten** op de app, en **Claude admin** (de interne beheerders, bv. Frederik), met **bewerkrechten**. Delen met groepen in plaats van met personen, zodat een nieuwe collega enkel aan de groep moet worden toegevoegd.
- [ ] **Eigenaar van de app bij oplevering:** de artifacts staan nu op het account van Kristien. Valt dat account weg, dan kan de app stoppen voor Fie. Bespreken met Frederik: krijgt de groep Claude admin bewerkrechten, en kan het eigenaarschap overgedragen worden naar een beheerder of een algemeen De Clerck-account? (Na te gaan in claude.ai: is overdragen van eigenaar mogelijk, of enkel bewerkrechten geven?)
- [ ] **GitHub-repository bij oplevering:** de map staat nu op GitHub onder het account van Artometis (`Artometis/declerck-mailtriage-ai`). Bij de overdracht verhuist ze naar een GitHub-account of -organisatie van De Clerck, zodat De Clerck eigenaar is van de regels, de geschiedenis en de app. Bespreken met Frederik: welk account (algemeen De Clerck-adres, niet persoonlijk), wie er beheerder van wordt (groep Claude admin?), en of Artometis daarna nog leestoegang houdt voor ondersteuning.
- [ ] Testen: ziet wie de app gedeeld kreeg automatisch de nieuwste gepubliceerde versie, zonder opnieuw te delen?
- [ ] Fie: Word-overzicht van mailtypes en haar triageflow (week van 7 december).
- [x] Frederik: voorbeeldmails (formulier en vrije mails, alle types). Ontvangen 2026-12-05.
- [x] ~~MCP-login van de ERP-leverancier~~: werkt in Claude Code, dossier ts2 (2026-12-07).
- [ ] Nagaan of de ERP-MCP bereikbaar is vanuit claude.ai en of test en live strikt gescheiden zijn (Frederik testte al in Claude Cowork).
- [ ] Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- [ ] Beslissen wat in de eerste versie zit (overzichtsscherm, versturen van concepten, ERP-project aanmaken).
- [ ] Rangorde prioriteit en lijst Waasland-gemeenten (Fie en Frederik).
- [ ] Criteria service-mails (Fie).
- [ ] Wie zijn de interne beheerders?
- [ ] Frederik: aanpassingen websiteformulieren (postcode: veld ontbreekt in het offerteformulier, het onderwerp toont nu letterlijk `{Postcode:9}`; werfadres, "hoe leerde u ons kennen", soort vraag in contactformulier, spamfout herstelformulier, teller rolluiken).
- [ ] Drempel "degelijk project" (voorstel: 8 ramen en deuren) en tellen rolluiken mee?
- [ ] Wie volgt aannemers en aanbestedingen op?
- [ ] Is het adres in het offerteformulier het klantadres of het werfadres?
- [ ] Is een voornaam vereist voor een volledige aanvraag?
- [x] ~~Google Cloud-sleutel voor adrescontrole~~: vervangen door eigen MCP op het adressenregister (2026-12-05).
- [ ] Cloudflare-account voor de adres-MCP (algemeen De Clerck-adres) en eerste keer online zetten.
- [x] ~~Adres-MCP als eigen connector toevoegen in claude.ai en koppelen aan de live app~~: gedaan op 2026-12-06, connector "De-clerck MCP Vlaams adressenregister".
- [ ] Antwoorden aan anderstalige klanten in hun eigen taal?
- [ ] Bereikt de Outlook-koppeling in claude.ai de gedeelde mailbox offerteaanvragen@? Kan ze categorieën zetten? (eerste test, anders werkt de app niet)
- [ ] Komen antwoorden die Fie verstuurt in de gedeelde mailbox terecht of enkel in haar eigen Verzonden items? (Fie vragen hoe het nu is; anders IT: Exchange-instelling). Voor de verzendkoppeling: zie repo declerck-mcp-gedeelde-mailbox (`opdracht.md`) › Wat IT moet instellen.
- [ ] **Verzendkoppeling:** wie bouwt ze (Artometis of IT) en wie onderhoudt ze na de overdracht? Wat IT moet doen en de stand ervan: zie repo declerck-mcp-gedeelde-mailbox (`opdracht.md`). Fie en Frederik: akkoord per use case om vanuit de live mailbox te verzenden of er mails te verplaatsen (zie beslissing "Testfase op de testmailbox"). Fie: welke submappen en hoe ze heten.
- [ ] **Bart (gevraagd op 2026-12-07):** Exchange-regel met een kopie van elke mail van offerteaanvragen@ naar offertes-test@, en Full Access voor Kristien op offertes-test@. Full Access werkt (2026-12-07). De kopieregel nog niet: op 2026-12-07 kwam er geen enkele kopie binnen. Bart vragen om na te kijken.
- [ ] **Kristien, test "Verzenden namens" afwerken op offertes-test@:** (1) vanuit Outlook op de pc opnieuw verzenden (vandaag geweigerd); (2) een mail naar een collega van De Clerck en in Outlook op de pc nakijken of "namens" zichtbaar is; (3) vanuit Gmail antwoorden op "test vanuit web" en nakijken of het antwoord in offertes-test@ komt, in hetzelfde gesprek. Werkt het op de pc ook na een dag niet, dan Bart vragen.
- [ ] **"Verzenden namens" op offerteaanvragen@:** pas laten instellen als het op offertes-test@ werkt, vóór de eerste use case met verzenden voor Fie.
- [ ] **Bij de go-live:** de Exchange-regel met de kopie naar offertes-test@ uitzetten.
- [ ] Volgorde van de use cases die we aan Fie vrijgeven (Fie en Frederik).
- [ ] **Handtekening (Fie en Tine):** voornaam of voor- en familienaam, functie, rechtstreeks nummer? U of je, ik- of wij-vorm? Enkele mails van Fie als voorbeeld voor de toon.
- [ ] Collega die op woensdag triëert: Martine (Tine), gekend sinds 2026-12-07. Nog te doen: Claude-account en toegang tot de app voorzien.
- [ ] Na hoeveel dagen zonder antwoord stelt de app een herinnering voor?
- [x] ~~Namen van de Outlook-categorieën afspreken met Fie~~: Fie legde ze uit op 2026-12-07; ze worden statussen, bakjes en logboek in de app (zie beslissing van 2026-12-07).
- [ ] **Vragen aan Fie over haar categorieën:** verschil tussen "Doorgestuurd FDC" en "AFWACHTEN!"; Maldex: e-mailadres van Carlos, tekst van de doorsturing, afgehandeld of opvolgen (na hoeveel dagen?), krijgt de klant bericht?; wat is de accessoires-box en is de aanvraag daarna afgehandeld?; ramen én rolluiken samen: offerte of accessoires?; na hoeveel keer bellen zonder antwoord iets anders voorstellen?
- [ ] **Ontvangstbevestiging (Fie):** de tekst die ze nu gebruikt (body volgt), voor welke aanvragen, en één of twee mails als er ook extra info gevraagd wordt?
- [ ] Vorm van het referentienummer (voorstel OF-26-0042).
- [ ] CRM: bestaand pakket (A), SharePoint (B), eigen database met MCP (C) of open-source CRM zelf gehost (D)? Volledig te bespreken met Frederik, ook wie het onderhoudt.
- [ ] Wie behandelt de service-mails, en wie mag wat zien in het CRM (rechten per team)?
