# Beslissingen en open punten

## Beslissingen

### 2026-12-19: De app stelt het adres uit het antwoord van de klant voor

Na een test van Kristien (OF-26-0003: adres gevraagd, de klant antwoordde "Mijn adres is kerkstraat 50 vrasene") bleek dat de app enkel een familienaam uit een antwoord haalde; het adres bleef ontbreken. Beslist door de beheerder (Kristien):
- Ontbreekt het adres, is het onvolledig of vond het adressenregister het niet, dan zoekt de app in het antwoord een adres (straat, huisnummer, eventueel bus, postcode, gemeente) en zet het als voorstel in het veld **Adres uit het antwoord**. Zie `mailboxes/offertes/regels.md` › Volledigheid.
- Pas na de klik **Overnemen als werfadres** wordt het het werfadres. Het gaat dan naar het adressenregister, en Fie bevestigt het zoals een adres uit het formulier. Gemeente en regio worden opnieuw bepaald.
- Het overgenomen adres wordt bewaard bij de aanvraag (ook na herladen en voor collega's) en komt in de historiek. Met **Ander adres overnemen** kan Fie het nog wijzigen.

**Waarom:** minder overtypen; het adres komt toch niet zonder controle in Admin2Win (harde regel 4: het voorstel komt letterlijk uit het antwoord).
**Nog niet:** een AI die vrije antwoorden begrijpt. Nu herkent de app vaste zinnen (adres/werfadres is …, ik woon in …) en een regel met een straatnaam of postcode en een huisnummer, ook verspreid over twee regels.

### 2026-12-19: Lege bakjes niet tonen

Beslist door de beheerder (Kristien): een bakje zonder mails (aantal 0) krijgt geen knop in de app; dat houdt de balk overzichtelijk. Ook het tabblad "Niet weerhouden" verdwijnt als het leeg is.
- Het bakje dat open staat, blijft zichtbaar, ook als het net leeg werd.
- Is het open bakje leeg na het laden, dan opent de app het eerste bakje met mails.

Aangepast in de test-app.

### 2026-12-19: Soort werk ook uit de omschrijving

Beslist door de beheerder (Kristien), na een aanvraag via het contactformulier ("het plaatsen van een nieuwe achterdeur"): dat formulier heeft geen veld "Type", dus zag de app het niet als renovatie.
- Eerst telt het veld "Type". Ontbreekt het of zegt het niets, dan kijkt de assistent naar wat de klant schrijft: nieuwbouw ("nieuwbouw", "nieuw te bouwen", "in aanbouw") of renovatie (werk aan een bestaande woning, vervangen, een nieuwe deur, raam of poort plaatsen).
- Uit de omschrijving is het een **voorstel**: de app toont waarop het steunt en vraagt Fie het na te kijken. Niets herkend: Fie kiest.
- Het soort werk bepaalt de ontvangstbevestiging en de voorstellen voor omschrijving, projecttype en projectstatus.

Aangepast in `mailboxes/offertes/regels.md` › Soort werk uit de omschrijving en de test-app.
**Waarom:** veel particuliere aanvragen komen via het contactformulier; een nieuwe deur in een bestaande woning is renovatie.

### 2026-12-19: Vraag om extra info: één tekst voor elk type

Beslist door de beheerder (Kristien), op basis van een mail van Fie aan een klant die geen familienaam gaf. De app toonde bij een ander type dan renovatie een voorlopige tekst ("hebben we nog de volgende gegevens nodig:"), wat niet was afgesproken.
- Voor **elk type** dezelfde tekst: dank, "komen wij graag ter plaatse om een opmeting uit te voeren. Op basis daarvan zal u een vrijblijvende offerte ontvangen.", "Is het mogelijk om mij {wat ontbreekt} door te sturen zodat ik de klantenfiche correct kan aanmaken?", en "Mijn collega Jessica neemt daarna zo spoedig mogelijk contact op met een voorstel van opmetingsdatum." "Alvast bedankt." valt weg.
- Wat ontbreekt staat in één zin ("uw achternaam en uw adresgegevens"; bij een ontbrekend adres "uw adresgegevens", zoals Fie schrijft), niet als lijstje.
- De ontvangstbevestiging bij renovatie is gelijkgetrokken: ook daar "Op basis daarvan zal u een vrijblijvende offerte ontvangen."

Aangepast in `mailboxes/offertes/sjablonen.md` › Vraag om extra info, de test-app en testmail 003.
**Waarom:** zo schrijft Fie het zelf; de tijdelijke zin was niet met haar afgesproken.

### 2026-12-19: Eén knop om klant en project aan te maken, geen aparte proefknop

Beslist door de beheerder (Kristien): de knop "Proef in Admin2Win" was overhead. Fie wil een formulier dat ze nakijkt, en één knop om aan te maken.
- De knop heet "Klant en project aanmaken" (bestaande klant: "Project aanmaken"). Na de klik kijkt de app het formulier na, zoekt de klant opnieuw op, laat Admin2Win een proef doen en maakt pas aan als die proef zonder meldingen is.
- Geeft Admin2Win een melding (mogelijke dubbele klant, onbekende woonplaats), dan stopt de app zonder iets aan te maken en toont de melding. Bij een dubbele klant kan Fie daarna bewust "Toch aanmaken".
- Harde regel 1 blijft: niets gebeurt zonder klik van Fie. Het nagekeken formulier geldt als wat ze bevestigt.

### 2026-12-19: Sneller laden: adres en klant per aanvraag bewaren

Beslist door de beheerder (Kristien), plan in `app/plan-snelheid.md`:
- De app bewaart per aanvraag het **bevestigde adres** (iedereen die de app gebruikt mag bevestigen) en de **uitkomst van het opzoeken in Admin2Win** (gevonden of niet, klantcode, wanneer). Dan hoeft ze die niet bij elk bezoek opnieuw op te vragen.
- Een controle in Admin2Win vervalt niet vanzelf: de app toont wanneer ze laatst gebeurde, met een knop om opnieuw te controleren. Vóór het aanmaken van een klant controleert de app altijd opnieuw.
- Verder: de geopende mail eerst, controles starten zodra een mail gelezen is, automatisch enkel voor "Offerte particulier" en "Nog te bepalen", en Vernieuwen leest enkel nieuwe mails.
**Waarom:** het laden werd traag bij een gevulde Postvak IN, en Microsoft 365 weigerde tijdelijk na te veel aanvragen.

### 2026-12-19: In de test-app echt aanmaken in Admin2Win (ts2)

Beslist door de beheerder (Kristien): de test-app werkt altijd op de testmailbox en het testdossier ts2, dus de knoppen staan er zoals ze later in de app van Fie moeten staan. Versturen en niet weerhouden stonden al aan; nu ook **klant en project aanmaken in ts2**.
- Aanmaken kan enkel na een geslaagde proef met dezelfde gegevens; elke wijziging wist de proef (harde regel 1).
- Nieuwe klant: eerst de klant aanmaken. Admin2Win kan een project pas nakijken als de klant bestaat, dus daarna volgt de proef voor het project en een tweede klik.
- Wat aangemaakt werd (klantnummer, projectnummer) wordt bewaard bij de aanvraag en staat in de historiek, zodat niemand het twee keer aanmaakt.
- De app van Fie (live) schrijft nog altijd niets in Admin2Win (harde regel 3).

### 2026-12-19: "Via klant" heet voortaan "doorverwezen", ook via een aannemer of architect

Beslist door de beheerder (Kristien), zonder het verder aan Fie te vragen: een klant die De Clerck kent via een **aannemer** telt mee zoals een klant die via een bestaande klant, familie of buren kwam. Omdat het dus niet meer enkel om klanten gaat, heet de uitkomst voortaan **doorverwezen**, met van wie erachter: "doorverwezen: aannemer Renovatiebedrijf X", "doorverwezen: buren". Ook een architect telt mee.

Gevolgen:
- De uitkomst geldt enkel als de klant niet in het ERP staat. Staat hij er al, dan blijft het "bestaande klant", met de verwijzing erbij.
- **Prioriteit:** een doorverwezen aanvraag staat bovenaan, samen met de bestaande klanten (die volgorde is zelf nog een voorstel).
- De verwijzing komt in het memo van het project (beslissing van 2026-12-14 hieronder).

Aangepast in `mailboxes/offertes/regels.md` › Klant en › Prioriteit, `instructies.md` (uitkomst en woordenlijst), `testmails/README.md`, testmail 018 en het klikbare ontwerp (`app/ontwerp/`) en de test-app (label "Doorverwezen: …", voorrang in de lijst), 2026-12-19.
**Waarom:** wie via een aannemer of architect komt, is net zo goed een aanbevolen klant; "via klant" dekte dat niet.

### 2026-12-19: Herinnering na 5 dagen, samen te versturen bij het openen van de app; knop "Gebeld"

Antwoord van Fie (mail van 2026-12-15, in een draad over een offerteaanvraag) op de vraag van Kristien van 2026-12-14: Fie stuurt elke vrijdag een korte herinnering voor alle mails op "wachten op feedback"; een vraag die pas donderdag vertrok, laat ze nog liggen. Soms belt ze in plaats van te mailen. Haar tekst: "Behoudens vergissing heb ik op onderstaande nog geen reactie ontvangen. Geef me gerust een seintje."

Kristien besliste:
- De app houdt een **vast aantal dagen** (5, instelling `HERINNERING_DAGEN`), geen vaste vrijdag.
- Bij het openen van de app ziet Fie bovenaan hoeveel herinneringen klaarstaan. Ze overloopt ze in één lijst, vinkt aan en verstuurt ze **samen**: één proef voor alle aangevinkte, dan één klik.
- Fie's tekst wordt het sjabloon **Herinnering** (`sjablonen.md`), met de eerste vraag eronder.
- Een knop **Gebeld** (geen antwoord of gesproken), voor als Fie belt in plaats van mailt.
- De herinnering geldt voor elke vraag aan de klant: vraag om extra info, buiten radius en zelfde aanvraag?. Fie's uitstel bij een vraag van donderdag valt weg: met een vast aantal wachtdagen doet de dag van verzenden er niet toe.

Aangepast in `mailboxes/offertes/regels.md` › Herinnering en › Statussen, `sjablonen.md` › Herinnering en de test-app (2026-12-19).
**Waarom:** Fie werkt alle herinneringen in één keer af; met een vast aantal dagen hangt dat niet af van de dag waarop ze de app opent. Samen versturen spaart klikken, en de proef vooraf houdt harde regel 1.
**Te tonen aan Frederik** op de volgende meeting (zie Open punten).
**Gevonden bij het bouwen:** een antwoord op onze eigen verstuurde mail gaat via de verzendkoppeling terug naar de mailbox, niet naar de klant. De herinnering vertrekt dus zoals de eerste vraag, en de app zet die vraag zelf onder de tekst; de handtekening staat daardoor onder het citaat, niet erboven zoals bij Fie.

### 2026-12-14: Verwijzing en "buiten radius" komen in het memo van het project

Antwoord van Fie (mail "RE: Nieuwe offerteaanvraag van Yani Borms", 2026-12-14) op de vraag van Kristien van 2026-12-13 over een klant die De Clerck kende via een aannemer (testmail 018): Fie noteert dat meestal in het **memo op projectniveau**. Maakt ze een project aan dat eigenlijk buiten de radius ligt, bv. omdat de klant via via kwam, dan noteert ze dat ook in het memo, zodat we het achteraf nog weten.

De assistent stelt de memotekst voor bij het projectvoorstel. De koppeling kan het memo niet invullen (`project_schrijven` heeft geen memoveld), dus Fie tikt het zelf in; het staat in de afvinklijst. Een memoveld in de koppeling staat als wens in `koppelingen/admin2win-uitbreidingen.md`.

Of een aannemer meetelt als "via klant", beantwoordde Fie niet; de beheerder besliste dat op 2026-12-19 (zie hierboven).

Aangepast in `mailboxes/offertes/regels.md` › Regio, › Klant (Verwijzing), › Projectfiche en › Wat Fie nog zelf doet, en in testmail 018 (2026-12-19). In de test-app sinds 2026-12-19 (memovoorstel in het projectvoorstel en in de afvinklijst).
**Waarom:** zo blijft bij het project bewaard hoe de klant bij ons kwam en waarom een project buiten de radius toch aangenomen werd.

### 2026-12-14: Iets is stuk en moet vervangen worden: service binnen garantie, anders offerte

Antwoord van Frederik (mail "RE: Nieuwe offerteaanvraag van Quintelier Freddy", 2026-12-14) op de vraag van Kristien van 2026-12-13 over een rolluik dat vervangen moet worden (testmail 019): het hangt af van de **garantie**. Valt het nog onder garantie, dan gaat het naar **service**. Anders maken we een **offerte** om te vernieuwen. Eén of meerdere stuks, voorzet- of ingebouwd rolluik verandert daar niets aan.

De app kent de plaatsingsdatum niet. Zo'n mail blijft in "onzeker", nu met de uitleg "Onder garantie? Dan service. Anders een offerte om te vernieuwen."; Fie kijkt de datum na in Admin2Win en beslist. De plaatsingsdatum opvragen via de koppeling staat als wens in `koppelingen/admin2win-uitbreidingen.md`.

Aangepast in `mailboxes/offertes/regels.md` › Bakjes, `garanties.md` (regel 3), testmails 005 en 019 en de test-app (2026-12-19).
**Waarom:** de oude regel ("service, tenzij de klant een prijs vraagt voor iets nieuws") paste niet bij wat Fie deed; Frederik koppelt het aan de garantie.

### 2026-12-14: Radius aangevuld met Bornem, Linkeroever, Hulst, Sint-Jansteen en Koewacht

Antwoord van Frederik (mail "RE: Radius De Clerck", 2026-12-14) op de vragen uit de lijst van Fie:
- **Toegelaten:** Bornem (met Hingene, Mariekerke, Weert), Linkeroever, Hulst, Sint-Jansteen en Koewacht.
- **Linkeroever** kan enkel via de **postcode 2050**: het adressenregister geeft daar "Antwerpen", en de rest van Antwerpen (Deurne, Berchem …) blijft buiten regio.
- **Hulst, Sint-Jansteen, Koewacht** liggen (grotendeels) in Nederland en staan niet in het Vlaamse register: de app gaat af op de plaatsnaam.
- **Lokeren (met Moerbeke) en Waasmunster** blijven in de lijst (bevestigd).
- **Werkwijze buiten de radius** (eerst vragen hoe de klant bij ons kwam, Fie beslist daarna): akkoord.

Aangepast in `mailboxes/offertes/regels.md` › Regio en in de test-app.
**Waarom:** zo volgt de lijst wat Fie vandaag al als radius gebruikt.

### 2026-12-14: Woonplaats kiezen uit de lijst van Admin2Win (voorlopig)

In Admin2Win is de woonplaats een aparte tabel; een klant verwijst naar een rij. Voor 9120 staan er o.a. BEVEREN-WAAS (819 klanten) en de afgekapte fusienaam BEVEREN-KRUIBEKE-ZWIJND (6 klanten). De test-app toont daarom een keuzelijst met de woonplaatsen voor de postcode en duidt een voorstel aan (de naam die de klant schreef, anders de kortste die ermee begint). Zonder gekozen woonplaats geen proef. De app kreeg daarvoor leesrecht op de keuzelijsten van Admin2Win (enkel lezen).
**Waarom:** de klant schreef "Beveren", wat niet bestaat in Admin2Win; zo komt er geen nieuwe of verkeerde woonplaats bij.
**Nog te bevestigen met Frederik:** postnaam (BEVEREN-WAAS) of officiële fusiegemeente. Tot dan is de postnaam het voorstel.

### 2026-12-14: De app stelt de familienaam uit het antwoord van de klant voor

Op vraag van Kristien: antwoordt de klant met zijn familienaam ("Mijn familienaam is de Bock"), dan zet de app "De Bock" als voorstel in het veld. Fie bevestigt met de knop; zonder klik verandert er niets. Zie `mailboxes/offertes/regels.md` › Volledigheid.
**Waarom:** minder overtypen, en de familienaam komt toch niet zonder controle in de klantfiche (harde regel 4: niets verzinnen; het voorstel komt letterlijk uit het antwoord).
**Nog niet:** een AI die vrije antwoorden begrijpt. Nu herkent de app vaste zinnen (familienaam/achternaam is …, mijn naam is …, Naam: …) en een antwoord van één korte regel.

### 2026-12-14: Stand "wacht op klant" en een rustiger scherm in de test-app

Op vraag van Kristien na een test:
- Een verstuurde vraag aan de klant zet de aanvraag op **wacht op klant** (met het aantal dagen); de conceptmail is dan ingeklapt ("Al verstuurd op …") en kan opnieuw verstuurd worden als herinnering. Een antwoord maakt er **antwoord ontvangen** van.
- De lijst toont per aanvraag de laatste actie (wat, wanneer, wie) en blijft staan bij het scrollen.
- Detail: adrescontrole onder het werfadres, schets van het werkgebied enkel op vraag, historiek meteen onder de gegevens (enkel als er iets gebeurde), compactere knoppen.
- Een verstuurde mail wordt getoond met haar witregels en opmaak; bij hergebruik blijven de witregels behouden.

**Waarom:** Fie moet 's morgens meteen zien wat al gebeurd is en waarop ze wacht, zonder te zoeken.
**Nog te bevestigen met Fie:** na hoeveel dagen de app een herinnering voorstelt (gevraagd op 2026-12-14; om te testen voorlopig 5 dagen, instelling `HERINNERING_DAGEN` bovenaan de test-app), en of een herinnering een eigen tekst krijgt (nu: dezelfde mail opnieuw).

### 2026-12-14: Referentienummer OF-26-0042, historiek per aanvraag, antwoorden koppelen

Na een test van Kristien in de test-app (vraag om extra info verstuurd, zelf geantwoord met de familienaam) bleek: de keuze "achternaam vragen" was na herladen weg, het antwoord stond los in de Postvak IN, en niemand kon zien wie wat gedaan had. Kristien besliste:
- **Referentienummer:** de vorm **OF-26-0042** is bevestigd (OF, jaar, volgnummer van vier cijfers per jaar). Toegekend bij de eerste mail die we sturen; achteraan in het onderwerp tussen haken en in de tekst ("Uw referentie: …"). Ook in het antwoord bij niet weerhouden. Zie `mailboxes/offertes/regels.md` › Referentienummer.
- **Historiek per aanvraag:** wie wat deed en wanneer (naamkeuze, adresvoorstel gekozen, mail verstuurd, proef in Admin2Win, stap afgevinkt, niet weerhouden, toch weerhouden, antwoord ontvangen). Keuzes worden bewaard en blijven na herladen, ook voor collega's. Van personen bewaart de app enkel een id; de naam komt bij het tonen uit claude.ai.
- **Verstuurde mail bekijken:** de tekst wordt **niet** in de database bewaard (klantgegevens). De knop "Bekijk mail" zoekt de mail op in Verzonden items van de mailbox; "Deze tekst opnieuw gebruiken" zet ze terug in de conceptmail, waar je opnieuw verstuurt (eerst een proef).
- **Antwoorden koppelen:** een binnenkomende mail met het referentienummer van een aanvraag hangt onder die aanvraag ("Antwoord van de klant") en komt bovenaan de lijst. Ontbrak de familienaam, dan typt Fie die over uit het antwoord; de app vult niets zelf in.

**Waarom:** Fie en haar collega's moeten zien waar een aanvraag staat zonder het te vragen, en een antwoord van de klant mag niet los in de mailbox blijven hangen.
**Nog niet:** koppelen via dezelfde Outlook-conversatie, en het e-mailadres van de afzender als voorstel (stap 1 en 3 in `regels.md` › Referentienummer). Twee mensen die op hetzelfde moment een eerste mail versturen, kunnen in zeldzame gevallen hetzelfde nummer krijgen; dat bekijken we als het voorkomt.
**Wijzigt:** de beslissing van 2026-12-07 (Referentienummer: vorm nog te bevestigen) en het antwoord bij niet weerhouden van 2026-12-14 (was zonder referentie).

### 2026-12-14: Eén naam die duidelijk een familienaam is, volstaat; geen voornaam nodig

Antwoord van Fie (mail van 2026-12-14) op de vraag van Kristien of ze ook mailt als de enige naam duidelijk een familienaam is (bv. "Wouters"): nee, dan gebruikt ze gewoon die achternaam. Soms haalt ze de achternaam uit het e-mailadres.
- **Volledigheid** (`mailboxes/offertes/regels.md`): een voornaam is niet nodig. Eén naam die duidelijk een familienaam is = volledig; duidelijk een voornaam = achternaam vragen; twijfel = Fie kiest.
- **E-mailadres:** een mogelijke familienaam uit het e-mailadres is enkel een **hint**. Fie bevestigt of verwerpt; de assistent vult nooit zelf in (harde regel 4).
- **Test-app:** bij één naam twee knoppen ("Dit is de familienaam", "Achternaam vragen") en, als er een hint is, "Gebruik … als familienaam". De app kan een voor- en familienaam niet zelf betrouwbaar onderscheiden, dus Fie kiest. Zonder keuze blijft de vraag om extra info klaarstaan. De keuze wordt nog niet bewaard.
- **Testmails:** 003 kreeg een duidelijke voornaam ("Youssef"), zoals in Fie's echte voorbeeld; de anonieme naam "Amrani" leek eerder een familienaam. 004 ("Wouters") is nu compleet.

**Waarom:** zo werkt Fie vandaag; een overbodige mail om de achternaam vertraagt de klant.
**Wijzigt:** de beslissing van 2026-12-13 (Familienaam verplicht): "maar één naam = altijd onvolledig" geldt niet meer.

### 2026-12-14: Verzendkoppeling aangesloten in de test-app: Versturen en Niet weerhouden

De verzendkoppeling staat online als connector **"De-clerck MCP Gedeelde mailbox"** en is getest op offertes-test@ (stand test). De test-app gebruikt ze nu, volgens `app/verzendkoppeling.md`:
- **Versturen** van de conceptmails: eerst een proef (met de melding over de stand), pas na de klik echt, met de bevestigingscode uit de proef. De app stuurt enkel de tekst; groet en handtekening zet de koppeling eronder (de handtekening van wie klikt).
- **Websiteformulier:** zou een antwoord niet bij het e-mailadres van de klant aankomen, dan stuurt de app een nieuwe mail aan het adres uit het formulier, buiten het gesprek. De proef toont dat.
- **Niet weerhouden:** reden kiezen, optioneel het antwoord uit `sjablonen.md` › Niet weerhouden (zonder referentie), dan de mail verplaatsen naar **Inbox/Niet weerhouden**. Nieuw mail-ID, internetMessageId en reden worden bewaard in de database van de pagina, zodat **Toch weerhouden** de mail kan terugzetten naar de Inbox.

**Waarom:** versturen gebeurt altijd vanuit de app (beslissing van 2026-12-13); nu de koppeling er is, kan dat getest worden op offertes-test@.
**Geldt enkel voor de test-app.** In de live mailbox pas per use case, na een geslaagde test en het akkoord van Fie en Frederik (harde regel 2). De mapnaam "Niet weerhouden" en de lijst met redenen blijven te bevestigen met Fie (`regels.md` › Niet weerhouden).

### 2026-12-13: Eerdere projecten op het werfadres tonen; eerst vragen of het dezelfde aanvraag is

Uit een voorbeeld van Fie (2026-12-04): een bestaande klant vroeg via de website een offerte, en op hetzelfde adres stond al een offerte van maart. Fie vroeg de klant eerst of het om dezelfde aanvraag ging. De klant belde terug dat het iets anders was, en Fie maakte een nieuw project aan.
- Is de klant gevonden, dan toont de app zijn projecten uit Admin2Win (nummer, omschrijving, status, type, datum, vertegenwoordiger, adres; **geen bedragen**). Projecten op hetzelfde werfadres krijgen een melding.
- Staat er op dat adres al een **offerte**, dan stelt de app de conceptmail **Zelfde aanvraag?** voor met Fie's tekst (`sjablonen.md`).

**Waarom via de klant:** Admin2Win zoekt projecten niet op adres (nagegaan op 2026-12-13: op straat 0 resultaten). Via de klantcode komen de projecten wel terug, met hun adres. Een project op naam van iemand anders (bv. een aannemer) vindt de app dus nog niet; Fie kijkt dat zelf na.
**Gevolg:** de test-app mag nu ook `projecten_zoeken` en `project_lezen` van Admin2Win gebruiken. Beide lezen enkel.

### 2026-12-13: Buiten regio eerst vragen hoe de klant bij ons kwam; deelgemeenten aangevuld

Uit de mail van Fie van 2026-12-08 ("Radius De Clerck"), doorgevoerd op vraag van de beheerder:
- **Werkwijze:** een particuliere aanvraag buiten de regio wordt niet meteen afgewezen. Fie vraagt eerst hoe de klant bij ons terechtkwam ("Normaliter valt {gemeente} voor ons buiten radius. Op welke manier bent u bij ons terechtgekomen?") en beslist daarna. Uitzonderingen zijn bv. via via, vaste architecten en vaste aannemers. Nieuw sjabloon "Buiten radius" in `sjablonen.md`; de test-app stelt het voor.
- **Deelgemeenten:** Bazel, Rupelmonde (Kruibeke), Burcht (Zwijndrecht), Kemzeke (Stekene), Elversele (Temse), Daknam en Eksaarde (Lokeren) staan nu bij hun gemeente in `regels.md` › Regio en in de app. Dat zijn geen nieuwe gemeenten; zo herkent de app ook de plaatsnaam als het adressenregister het adres niet vindt.

**Waarom:** de lijst is volgens Fie niet zwart-wit, en een weigering zonder navraag kan een goede klant kosten.
**Nog niet beslist:** de plaatsen die Fie wel, maar de lijst van 2026-12-09 niet noemt (zie open punten).

### 2026-12-13: De test-app toont de conceptmail; versturen altijd vanuit de app, dus eerst de verzendkoppeling

Op vraag van de beheerder: wat Fie in haar voorbeeldmails doet, moet ze bij een gelijkaardige mail meteen in de app kunnen afhandelen.
- Ontbreekt er iets, dan toont de app de **vraag om extra info** (`sjablonen.md`). Bij één naam is dat Fie's tekst om de achternaam te vragen.
- Is de aanvraag compleet, dan toont de app na de afvinklijst de **ontvangstbevestiging** (tekst renovatie).
- Fie kan de tekst aanpassen. **Versturen gebeurt altijd vanuit de app** (beheerder): geen kopieer- of Outlook-omweg. Daarom komt de verzendkoppeling nu eerst.

**Waarom de knop Versturen nog uit staat:** de verzendkoppeling staat nog niet online. Een concept in Outlook laten aanmaken via de Microsoft 365-koppeling is niet gedaan. Op de testmailbox staan kopieën van echte aanvragen, dus zo'n concept zou naar de echte klant gericht zijn. Dat strookt niet met de stand test, waarin mails enkel naar wie klikt gaan.

**Nog niet in het concept:** het referentienummer, want de vorm is nog niet beslist (zie open punten). *Gewijzigd: sinds 2026-12-14 staat het erin, zie hierboven.*

### 2026-12-13: Het adres in het oude websiteformulier was ook het werfadres

Bevestigd door de beheerder. Het formulier vóór ± 2026-12-10 vroeg straat, huisnummer en plaats zonder postcode; dat was het adres van de werken. De app vraagt bij die aanvragen niet langer om het werfadres na te kijken.

### 2026-12-13: Eén app in ontwikkeling, op offertes-test@; de live app wordt niet meer bijgewerkt

Fie gebruikt de app nog niet. Kristien wil de regels eerst voeden met echte mails uit de testmailbox (kopie van offerteaanvragen@) vóór er een eerste versie bij Fie komt.
- We bouwen verder in **één app**, de test-app "Offertetriage test": leest offertes-test@, Admin2Win in ts2.
- De live app "Offertetriage live" blijft staan zoals ze is, maar wordt **niet meer bijgewerkt**. Ze leest de nieuwe velden van het websiteformulier niet (werfadres en postcode, sinds ongeveer 2026-12-10).
- Bij de eerste vrijgave wordt de geteste versie gepubliceerd als de app van Fie, op offerteaanvragen@, met enkel de vrijgegeven functies aan (zie de beslissing "Testfase op de testmailbox" van 2026-12-07).
**Waarom:** één versie om te onderhouden; zolang Fie de app niet gebruikt, heeft een aparte live app geen nut.
**Uitgevoerd (2026-12-13):** de test-app "Offertetriage test" staat online (privé), met het nieuwe websiteformulier, de naamregel, het voorstel voor klant en project met een proef in ts2 (niets aanmaken) en de afvinklijst. Zie `app/README.md` › Test-app. Echt aanmaken in ts2 komt pas na akkoord van Kristien.

### 2026-12-13: Volledige aanvraag: de app maakt eerst enkel klant en project aan in Admin2Win; de andere stappen staan als lijst om af te vinken

Fie beschreef op 2026-12-07 hoe ze een volledige aanvraag (particuliere renovatie) verwerkt, in 13 stappen met schermafbeeldingen (geanonimiseerd in testmail 018). Kristien besliste om ons **in eerste instantie te richten op klant en project aanmaken in Admin2Win**. De andere stappen (voorcalculatie, opmetingsdocument, OneNote, link in het project, mail in Bestandsbeheer, ontvangstbevestiging, archiveren) doet Fie voorlopig zelf. De app toont ze na het aanmaken als **lijst om af te vinken**, zodat niets vergeten wordt.
- Velden van klant- en projectfiche, vaste schrijfwijze (ACHTERNAAM Voornaam, gsm +32 met spaties) en de lijst manuele stappen met wat we later kunnen automatiseren: `mailboxes/offertes/regels.md` › ERP-project aanmaken.
- Zoekvolgorde van Fie: adres op projectniveau, dan op klantniveau (`regels.md` › Klant).
- Ontvangstbevestiging bij renovatie: Fie's tekst, als laatste stap na het ERP; bij een vraag om extra info is dat één mail (`sjablonen.md`, `regels.md` › Ontvangstbevestiging).
- Fie schrijft altijd "Beste," zonder naam, ook als de naam volledig is.
**Waarom:** klant en project zijn de kern; met de lijst zien we welke manuele stappen het meeste werk zijn en dus eerst geautomatiseerd moeten worden. Elke automatisering wordt een eigen use case (test, dan vrijgave met akkoord van Fie en Frederik).
**Wijzigt:** de beslissing hieronder over de groet ("Beste," enkel bij een onvolledige naam).

### 2026-12-13: Familienaam verplicht; bij maar één naam vraagt de assistent de achternaam. Handtekening en aanspreking van Fie

Op basis van een voorbeeld dat Fie stuurde op 2026-12-07 (websiteformulier, klant vulde enkel een voornaam in; geanonimiseerd in testmail 003). Fie mailde de klant om de achternaam, "zodat ik het klantenbestand correct kan aanmaken", en zette de mail daarna op "Wachten op feedback/ opvolgen!".
- **Volledigheid:** een aanvraag zonder familienaam is onvolledig. Staat er maar één naam, dan is niet zeker of het een voor- of familienaam is; de assistent stelt voor om de achternaam te vragen (`mailboxes/offertes/regels.md` › Volledigheid). Of een voornaam ook nodig is, blijft open.
- **Sjabloon:** aanspreking u; "Beste," zonder naam als de naam onvolledig is (*gewijzigd: altijd "Beste,", zie de beslissing hierboven*); Fie's inleiding bij renovatie ("komen wij graag ter plaatse om een opmeting uit te voeren …") als voorstel; haar handtekening (voor- en familienaam, "Afwezig op woensdag", adresblok, geen functie of rechtstreeks nummer). Zie `mailboxes/offertes/sjablonen.md`.
**Waarom:** zonder familienaam maakt Fie geen klant aan in het ERP; de tekst en handtekening komen rechtstreeks uit haar eigen mail.
**Wijzigt:** testmails 003 en 004 waren "compleet: ja"; nu onvolledig.

### 2026-12-09: Tine (woensdag) werkt niet met de app; telefonische aanvragen via een mailsjabloon

Beslist op de meeting met Frederik. Tine doet op woensdag telefoon, afspraken en opvolging, maar werkt niet in de app en krijgt geen Claude-account. Een telefonische offerteaanvraag stuurt ze met een **mailsjabloon** naar offerteaanvragen@, met in het onderwerp "Offerteaanvraag via telefoon". Zo komt de aanvraag in dezelfde triage en is er geen dubbel werk.
**Gevolg:** het afzenderadres van zo'n mail is dat van een collega, niet van de klant. De app mag dat adres dus niet als klantadres nemen; alle klantgegevens moeten in de mail zelf staan. Het sjabloon komt in `mailboxes/offertes/sjablonen.md` [inhoud te bevestigen met Fie]. Later kan er in de app een functie "telefonische lead" komen.
**Wijzigt:** de beslissing van 2026-12-05 (Opvolging per mail) en de beslissing "Mails vertrekken namens" van 2026-12-07: de collega van woensdag heeft geen Claude-account en geen handtekening in de app nodig.

### 2026-12-09: Geen CRM-pakket; de app houdt enkel de triage bij, al de rest zit in het ERP

Beslist op de meeting met Frederik. Elke app heeft haar eigen database. De offerte-app bewaart daarin enkel wat er met een mail gebeurde. Zodra een aanvraag in Admin2Win staat, gebeurt de opvolging in het ERP.
**Waarom:** het ERP bevat al bijna alles (klanten, projecten, agenda). Een apart CRM zou gegevens dubbel bijhouden.
**Wijzigt:** de beslissing van 2026-12-05 (Rechten per team; een klein CRM): de keuze tussen A, B, C en D valt weg. De tussenoplossing van 2026-12-06 (database van de app) wordt de blijvende oplossing.

### 2026-12-09: Drie flows na de triage, met de status in Admin2Win

Afgesproken met Frederik. Na de triage gaat een particuliere aanvraag naar het ERP in een van drie flows:

1. **Renovatie** → status **"gevalideerd"** → komt in een gefilterde lijst bij Jessica, die de opmeting inplant.
2. **Nieuwbouw of verbouwing met plannen** (ook aannemers) → status **"offerte opmaken"** → naar de verkopers nieuwbouw/verbouwing.
3. **Nog geen plannen, of plannen meebrengen naar de toonzaal** → inplannen bij een verkoper. Welke status in het ERP: [te bevestigen met Frederik en Fie].

Wie uitgenodigd wordt in de toonzaal (status TZ), komt **altijd in het ERP** (akkoord van Frederik): wie we opvolgen, moet in het ERP staan.
Vraagt een architect een offerte voor een particulier, dan komt het project op naam van de **particulier** (die wordt gefactureerd); de architect wordt apart vermeld.
**Waarom:** zo sluit de app aan bij hoe het ERP nu al werkt, zonder de werkwijze om te gooien.
**Gevolg:** in `mailboxes/offertes/regels.md` uit te werken, samen met de regels en schermafbeeldingen die Fie aanleverde.

### 2026-12-09: Het werfadres bepaalt de regio en komt op de projectfiche

Afgesproken met Frederik. Het adres op de projectfiche in Admin2Win is het **werfadres**. De regio (Waasland of niet) wordt bepaald op het **werfadres**, niet op het klantadres: iemand uit Antwerpen kan in het Waasland bouwen.
Staat er in de aanvraag geen apart werfadres, dan is het werfadres het klantadres.
**Gevolg:** beantwoordt het open punt "klantadres of werfadres". In `mailboxes/offertes/regels.md` uit te werken. Het websiteformulier wordt aangepast (zie de beslissing over de website).

### 2026-12-09: Waasland: een lijst gemeenten in regels.md, geen polygoon

Beslist op de meeting met Frederik. De lijst gemeenten in `mailboxes/offertes/regels.md` › Regio blijft zoals ze is en is nu bevestigd; Hamme hoort er niet bij. Frederik past de lijst aan wanneer nodig. De app vergelijkt de officiële (deel)gemeente uit het adressenregister met die lijst, en zonder adrescontrole de plaatsnaam van de klant. We werken **niet** met een polygoon.
**Waarom:** een lijst is eenvoudiger te lezen en aan te passen door de beheerders dan een kaartbestand.
**Wijzigt:** de beslissing van 2026-12-06 (Waasland-polygoon).
**Gevolg:** de testmails geven met de lijst hetzelfde resultaat. Het adressenregister geeft enkel de officiële gemeente na de fusies (bv. "Beveren-Kruibeke-Zwijndrecht"), geen deelgemeente; omdat de lijst uit volledige gemeenten bestaat, telt die naam ook als Waasland.
**Uitgevoerd (2026-12-09):** de live app en het ontwerp gebruiken de polygoon niet meer; `waasland.geojson` is verwijderd. Op de kaart is het Waasland nu een schets rond de gemeenten uit de lijst, enkel om te tonen. Wie de lijst in `regels.md` aanpast, laat ook de lijst in de app bijwerken.

### 2026-12-09: Garantietermijnen in een eigen bestand, overgenomen van de website

De garantietermijnen voor particulieren staan in `mailboxes/offertes/garanties.md`, overgenomen uit het document "Wat je van ons mag verwachten" op de website. De triage gebruikt ze om **offerte** en **service** te onderscheiden, en meldt aan Fie of iets mogelijk nog onder garantie valt. De assistent belooft de klant nooit garantie: dat beslist de dienst-na-verkoop.
**Waarom een eigen bestand:** de termijnen veranderen los van de triageregels, en de service-mailbox zal ze later ook nodig hebben. Zo blijft `regels.md` overzichtelijk.
**Waarom overnemen en niet enkel de link meegeven:** de app kan geen webpagina's lezen, en een vaste tekst kan getest worden met de testmails. Nadeel: verandert het document op de website, dan moet `garanties.md` mee aangepast worden.
**Nog te bevestigen:** de termijnen voor zakelijke klanten (Frederik).

### 2026-12-09: Klant zoeken in het ERP op naam en e-mail, voor professionelen ook op btw-nummer

De zoektocht op naam en e-mail werkt (in een test vond de app twee fiches voor één e-mailadres). Voorstel van Frederik, vooral voor **zakelijke klanten** (aannemers, professionelen): de klant ook opzoeken op **btw-nummer**, als dat in de mail staat, en eventueel een opzoeking doen in **Companyweb** voor de bedrijfsgegevens.
**Nog te bekijken:** hoe de app aan Companyweb raakt (bestaat er een koppeling of API, wat kost het). Zakelijke klanten wachten tot na 1 januari, dus dit volgt daarna.

### 2026-12-09: Wat de app toont en waar behandelde mails naartoe gaan

- De app toont standaard de **onbehandelde** mails; de behandelde staan in een apart tabblad.
- Een mail waarop we extra info vroegen, blijft staan tot de klant antwoordt.
- Afgehandelde mails gaan naar een **submap** van de inbox. Mails die niet voor ons zijn, gaan naar een map **"Niet voor ons"** en zijn altijd terug te halen.

**Nog te beslissen:** hoe lang we gearchiveerde mails bewaren (GDPR) [te bevestigen met Frederik].

### 2026-12-09: Elke klant krijgt een antwoord in zijn eigen taal (Nederlands, Frans of Engels)

De sjablonen in `mailboxes/offertes/sjablonen.md` krijgen naast het Nederlands ook een Franse en een Engelse versie. Andere talen niet.
**Voorstel referentienummer:** **OF** voor offertes, **SI** of **SR** voor service, met jaar en volgnummer [vorm te bevestigen met Fie]. De ontvangstbevestiging blijft een conceptmail die Fie verstuurt (harde regel 1).

### 2026-12-09: Doel voor 1 januari: de particulieren volledig door de flow

Afgesproken met Frederik. Tegen 1 januari: particuliere aanvragen goed triëren, conceptmails klaarzetten (vraag om extra info, ontvangstbevestiging) en een **correcte** doorstuur naar het ERP, eerst getest in ts2. Indien haalbaar ook een OneNote-dossier (zie open punten).
**Wacht:** aannemers en service. Service wordt enkel doorgestuurd naar de servicemailbox.
**Waarom:** de koppelingen (MCP) vroegen meer werk dan ingeschat; liever in fases opleveren wat werkt. Fie kan altijd terugvallen op de mailbox, met de handleiding.
**Gevolg:** beantwoordt het open punt "Beslissen wat in de eerste versie zit".

### 2026-12-09: De app start met een icoon in de taakbalk; rechten en eigenaar

- Fie start de app met een **icoon in de taakbalk** (geïnstalleerde app). Beantwoordt het open punt "snelkoppeling of geïnstalleerde app".
- **Rechten:** groep **Onthaal** met leesrechten, groep **Claude admin** (Frederik, Bart) met schrijfrechten.
- **Eigenaar bij de oplevering:** Frederik, vermoedelijk samen met Bart.
- De test-app gaat over op de testmailbox offertes-test@ in plaats van de voorbeeldmails.

### 2026-12-09: Websiteformulier: Frederik past het zelf aan

Frederik past de WordPress-formulieren zelf aan:
- offerteformulier: **werfadres verplicht**, met een vinkje "afwijkend facturatieadres" dat de velden voor het facturatieadres openklapt; een **postcodeveld** (nu staat "postcode 9" in het onderwerp);
- een keuzelijst **"Hoe leerde u ons kennen?"** (familie/vrienden, sociale media, …);
- het **soort aanvraag**: renovatie, of verbouwing/nieuwbouw.

**Idee, nog niet beslist:** een apart formulier voor serviceaanvragen, dat rechtstreeks in de servicemailbox komt en niet meer via Fie loopt.
**Gevolg:** zodra het formulier aangepast is, de regels in `mailboxes/offertes/regels.md` en de testmails nakijken.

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

*Gewijzigd op 2026-12-09: er komt geen CRM; dit is de blijvende oplossing (zie "Geen CRM-pakket").*

Tot de CRM-keuze met Frederik gemaakt is, bewaart de offerte-app haar gegevens in de eigen database van de app (gedeeld door wie triëert), niet lokaal op een pc.
**Waarom:** een lokale database is niet gedeeld; de collega van woensdag moet zien wat Fie al deed. Voor de offerte-app alleen spelen rechten per team nog niet.
**Zo blijft migreren eenvoudig:**
- de opslag zit op één plaats in de code (een klein blok met vaste acties); bij een overstap wordt enkel dat blok aangepast;
- het gegevensmodel staat beschreven in `app/gegevensmodel.md` [nog te maken];
- vaste sleutels: de mail-ID uit Outlook en, zodra gekend, het ERP-klantnummer;
- de database kan altijd volledig geëxporteerd worden (JSON) als basis voor de overzetting.
**Gevolg:** de triagestatus (welke mail, welke stap, wie) kan in de app blijven; enkel contactmomenten en opvolging per klant gaan later naar het CRM. Klantgegevens staan tot dan in claude.ai: app enkel delen met wie triëert, bewaartermijn vastleggen.

### 2026-12-05: Rechten per team; een klein CRM komt niet in de database van een app

*Gewijzigd op 2026-12-09: er komt geen CRM-pakket; de keuze A tot D valt weg (zie "Geen CRM-pakket").*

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

*Vervangen op 2026-12-09: we werken met de lijst gemeenten, niet met een polygoon (zie "Waasland: een lijst gemeenten").*

Ligt een adres in het Waasland? De app kijkt naar de ligging uit het adressenregister en test of die binnen een polygoon valt (`mailboxes/offertes/waasland.geojson`). Die polygoon is gemaakt uit de officiële gemeentegrenzen van 2025 (Digitaal Vlaanderen) van de 7 gemeenten uit de voorgestelde lijst in `regels.md`. Zonder ligging valt de app terug op de plaatsnaam.
**Waarom:** de plaatsnaam die een klant typt is onbetrouwbaar ("Sint Gillis Waas" werd als buiten regio geklasseerd). De ligging uit het register is dat niet, en een kaart is makkelijker te bespreken dan een lijst namen.
**Gevolg:** de lijst gemeenten blijft [te bevestigen met Frederik] (open punt voor de volgende meeting). De polygoon staat als kopie in de code van de app (een artifact kan de map niet lezen); wie `waasland.geojson` aanpast, laat Claude de app bijwerken.

### 2026-12-05: Adrescontrole via een eigen MCP op het Vlaamse adressenregister

De adrescontrole gebeurt met een eigen MCP-server die het officiële Vlaamse adressenregister bevraagt (repo `Artometis/MCP-Vlaams-Adressenregister`, lokaal `C:\ReposPrive\Artometis\_Gedeeld\mcp-vlaams-adressenregister` sinds 2026-12-16, gedeelde code van Artometis; deployment van De Clerck: `koppelingen/adressenregister.md`), online gezet op Cloudflare Workers. De app krijgt per adres: gevonden / voorstel / enkel straat / niet gevonden, de officiële schrijfwijze met postcode, en een link naar Google Maps en Street View.
**Waarom:** het register controleert officieel of een huisnummer bestaat en is gratis, zonder sleutel. Google Maps (ook de MCP van Google) vraagt betaalgegevens, controleert het huisnummer niet en verbiedt het bewaren van resultaten. TomTom is betalend. Een artifact kan het register niet rechtstreeks bevragen, vandaar de MCP.
**Gevolg:** er is een klein programma om te onderhouden en een Cloudflare-account nodig. Geen Street View-foto in de app, enkel een link. Adressen buiten Vlaanderen worden niet gevonden. Dit vervangt de Google Cloud-sleutel uit de beslissing "Adrescontrole hoort bij de triage".
**Sleutel van onze eigen MCP (2026-12-06):** de MCP vraagt een eigen sleutel achteraan het adres. Die staat nooit in git: `.mcp.json` verwijst naar de omgevingsvariabele `ADRESSENREGISTER_MCP_SLEUTEL`, die elke beheerder op de eigen pc instelt.
**Connector in claude.ai (2026-12-06):** de live app gebruikt de connector "De-clerck MCP Vlaams adressenregister" (claude.ai zet zelf "De-clerck MCP" voor de opgegeven naam). De naam moet exact zo blijven, anders vindt de app hem niet. De sleutel werd op 2026-12-06 vernieuwd en staat ook in RoboForm van de beheerder. Toon nooit de connectorpagina in een schermafbeelding: de sleutel staat in het adres.

### 2026-12-05: Live mailbox offerteaanvragen@ toegelaten (enkel lezen)

Fie en Frederik gaven akkoord om met de live mailbox te werken (gemeld door de beheerder op 2026-12-05). Eerste stap: een app die de echte mails **enkel leest** en toont. Er wordt niets verstuurd, verplaatst, gemarkeerd of verwijderd; harde regel 1 blijft gelden. Adrescontrole volgt later. Het ERP blijft beperkt tot de testomgeving.

### 2026-12-05: Opvolging per mail: Outlook-categorie + database bij de app + "in behandeling door"

*Gewijzigd op 2026-12-07: de status staat voortaan in de database van de app (zie de beslissing over Fie's Outlook-categorieën).*
*Gewijzigd op 2026-12-09: de collega van woensdag werkt niet met de app en heeft geen Claude-account nodig (zie de beslissing over Tine).*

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

### Voor de volgende meeting met Frederik

- [ ] **Wensenlijst Admin2Win-MCP overlopen, alle punten** (`koppelingen/admin2win-uitbreidingen.md`, samenvatting onderaan): per punt kiezen wat we aan ETS vragen. Nieuw sinds 2026-12-19, uit de afvinklijst van de test-app: btw-% en URL van een project, voorcalculatie "voorlopige opmeting", aanvraagmail in Bestandsbeheer › prijsaanvraag, opmetingsdocument. Eerst vragen: **waar staat Bestandsbeheer?** Kristien vond het niet in de testapplicatie van Admin2Win (2026-12-19). Daarvan hangen punt 8 en 9 af.

- [ ] **Herinneringen** (beslissing van 2026-12-19): tonen in de test-app hoe het werkt: de balk bij het openen, de lijst om te overlopen en aan te vinken, samen versturen (proef, dan één klik), de knop Gebeld en de tekst van Fie. Toelichten: vast aantal dagen (5) in plaats van Fie's vrijdag, en herinneren bij elke vraag aan de klant (ook "buiten radius" en "zelfde aanvraag?"). Bespreken: na hoeveel herinneringen stoppen, en wat dan?
- [ ] **Beperking van Microsoft 365 (Microsoft Graph)** (vastgesteld 2026-12-19 in de test-app): Microsoft laat per gebruiker maar een beperkt aantal aanvragen per minuut toe. Na een paar keer herladen kreeg de app de melding "te veel aanvragen" en moest ze ongeveer een minuut wachten. Oorzaak: bij elk laden leest de app alle mails in de Postvak IN opnieuw, één aanvraag per mail. De app wacht nu zelf en probeert opnieuw, maar met een volle Postvak IN, meer gebruikers (Fie, vervangers) of later ook de service-mailbox kan dit vaker gebeuren. Bespreken: is een korte wachttijd af en toe aanvaardbaar? Moet de app minder vaak alles opnieuw lezen (bv. enkel nieuwe mails)? Kan IT bij Microsoft iets aan de limiet doen?

### Algemeen

- [x] ~~**Rolluik vervangen via het offerteformulier**~~: binnen garantie service, anders offerte (Frederik, 2026-12-14). Nog open: project voor enkel rolluiken als *Particuliere renovatie* of *Particuliere accessoires*? (Frederik)
- [ ] **Telefonisch antwoord van een klant** (vraag van Fie, 2026-12-04): hoe duidt Fie in de app aan dat de klant telefonisch antwoordde (bv. knop "Antwoord ontvangen (telefoon)" met een notitie)? Hoort bij de statussen, die nog gebouwd moeten worden. Een nieuwe telefonische aanvraag loopt via het mailsjabloon van Tine (zie hieronder).
- [ ] **Zelfde aanvraag:** antwoordt de klant dat het om dezelfde aanvraag gaat, wat gebeurt er dan met de bestaande offerte? (Fie)

- [ ] **Radius, met Fie en Frederik** (uit de mail van Fie van 2026-12-08):
  - [x] ~~Horen Bornem, Linkeroever, Hulst, Sint-Jansteen en Koewacht erbij? En Lokeren, Moerbeke en Waasmunster?~~ Ja, allemaal (Frederik, 2026-12-14).
  - Is de vraag "Op welke manier bent u bij ons terechtgekomen?" nog nodig als de klant in het websiteformulier al invulde hoe hij De Clerck leerde kennen?
  - Welke "vaste architecten en aannemers" zijn een uitzondering? Kan de app ze herkennen (bv. aan het e-maildomein)?

- [x] ~~Waasland-polygoon bekijken met Frederik~~: de lijst gemeenten is bevestigd, zonder Hamme, en we werken niet met een polygoon (2026-12-09).
- [x] ~~App aanpassen: de regio bepalen met de lijst gemeenten in plaats van de polygoon; `waasland.geojson` verwijderen~~: gedaan en de live app gepubliceerd op 2026-12-09. Nog te doen: in de app nakijken of de regio klopt bij echte mails.
- [x] ~~Hoe start Fie de app?~~ Met een icoon in de taakbalk (geïnstalleerde app), beslist op 2026-12-09. Nog te doen: Kristien test installeren, pc herstarten, opnieuw starten (`handleiding/app-installeren.md`).
- [ ] **Kristien:** de groepen in de Claude-organisatie aanmaken: **Onthaal** (Fie, vervangers) met **leesrechten** en **Claude admin** (Frederik, Bart) met **bewerkrechten** (afgesproken op 2026-12-09).
- [ ] **Eigenaar van de app bij oplevering:** Frederik, vermoedelijk samen met Bart (2026-12-09). Na te gaan in claude.ai: kan het eigenaarschap overgedragen worden, of enkel bewerkrechten geven?
- [ ] **GitHub-repository bij oplevering:** de map staat nu op GitHub onder het account van Artometis (`Artometis/declerck-mailtriage-ai`). Bij de overdracht verhuist ze naar een account van De Clerck. Azure DevOps is in bespreking; daarvoor is nog een officieel akkoord nodig (2026-12-09). Ook te beslissen: wie er beheerder van wordt, en of Artometis daarna nog leestoegang houdt voor ondersteuning.
- [ ] Testen: ziet wie de app gedeeld kreeg automatisch de nieuwste gepubliceerde versie, zonder opnieuw te delen?
- [ ] Fie: Word-overzicht van mailtypes en haar triageflow (week van 7 december).
- [x] Frederik: voorbeeldmails (formulier en vrije mails, alle types). Ontvangen 2026-12-05.
- [x] ~~MCP-login van de ERP-leverancier~~: werkt in Claude Code, dossier ts2 (2026-12-07).
- [ ] Nagaan of de ERP-MCP bereikbaar is vanuit claude.ai en of test en live strikt gescheiden zijn (Frederik testte al in Claude Cowork).
- [ ] Claude-accounts voor Fie en de beheerders in één De Clerck-organisatie.
- [x] ~~Beslissen wat in de eerste versie zit~~: tegen 1 januari de particulieren volledig door de flow; aannemers en service wachten (2026-12-09).
- [ ] Rangorde prioriteit (Fie en Frederik). De lijst Waasland-gemeenten is bevestigd (2026-12-09).
- [ ] Criteria service-mails (Fie).
- [ ] Wie zijn de interne beheerders?
- [ ] Frederik: aanpassingen websiteformulieren (postcode: veld ontbreekt in het offerteformulier, het onderwerp toont nu letterlijk `{Postcode:9}`; werfadres verplicht met vinkje "afwijkend facturatieadres", "hoe leerde u ons kennen", soort aanvraag, eventueel apart serviceformulier, spamfout herstelformulier, teller rolluiken). Frederik doet dit zelf (2026-12-09).
- [ ] Drempel "degelijk project" (voorstel: 8 ramen en deuren) en tellen rolluiken mee?
- [ ] Wie volgt aannemers en aanbestedingen op? Op 2026-12-09: Frederik beslist zelf, van maand tot maand, en kan daarvoor de app openen. Hoe dat in de app verschijnt (aparte lijst?) is nog te bekijken; aannemers wachten tot na 1 januari.
- [x] ~~Is het adres in het offerteformulier het klantadres of het werfadres?~~ Het werfadres telt voor de regio en de projectfiche; ontbreekt het, dan is het werfadres het klantadres (2026-12-09).
- [x] ~~Is een voornaam vereist voor een volledige aanvraag? En vraagt Fie ook iets op als de enige naam duidelijk een familienaam is (testmail 004, "Wouters")?~~ Nee en nee: een duidelijke familienaam volstaat (Fie, 2026-12-14).
- [ ] **Inleiding van Fie** ("komen wij graag ter plaatse om een opmeting uit te voeren …"): staat ook in de ontvangstbevestiging bij renovatie (2026-12-13). Nog open: welke tekst bij nieuwbouw, verbouwing met plannen en toonzaal? (De vraag om extra info gebruikt sinds 2026-12-19 voor elk type dezelfde tekst; dit punt gaat enkel nog over de ontvangstbevestiging.)
- [ ] **Admin2Win-koppeling: zoeken op adres** in projecten en klanten, zoals Fie doet (lopend project op hetzelfde adres, bv. op naam van een aannemer). Kan dat nu? Anders aan ETS vragen. Staat als wens in `koppelingen/admin2win-uitbreidingen.md`.
- [ ] **Manuele stappen later automatiseren** (lijst in `regels.md` › Wat Fie nog zelf doet): kan de koppeling een voorcalculatieregel schrijven, een document opladen in Bestandsbeheer › prijsaanvraag, het opmetingsdocument maken? Kan een koppeling een OneNote aanmaken in SharePoint? Volgorde met Fie bepalen.
- [ ] **Fie, ERP-velden:** btw als de woning niet ouder is dan 10 jaar (21 %?); taalcode voor Franstalige en Engelstalige klanten; projecttype, omschrijving en status bij nieuwbouw en toonzaal.
- [x] ~~**Fie, verwijzing door een aannemer**: noteert ze dat ergens in het project?~~ Ja, in het memo van het project (2026-12-14). Telt een aannemer als "via klant"? Ja, en de uitkomst heet nu "doorverwezen" (2026-12-19). Zie de beslissingen.
- [x] ~~Google Cloud-sleutel voor adrescontrole~~: vervangen door eigen MCP op het adressenregister (2026-12-05).
- [x] **Adres-MCP en deelgemeenten (2026-12-13):** Een adres in Sinaai gaf "niet gevonden" en soms een 429 (te veel vragen). Oorzaak: de postnaam heet in het register "Sinaai-Waas". Opgelost in de adres-MCP (repo `mcp-vlaams-adressenregister`): de korte naam van een postnaam wordt herkend, en bij een 429 wacht de MCP en probeert opnieuw. Opnieuw online gezet op 2026-12-13; "Sinaai" geeft nu "gevonden". De test-app wacht bij een 429 ook zelf en probeert het na een minuut opnieuw.
- [ ] Cloudflare-account voor de adres-MCP (algemeen De Clerck-adres) en eerste keer online zetten.
- [x] ~~Adres-MCP als eigen connector toevoegen in claude.ai en koppelen aan de live app~~: gedaan op 2026-12-06, connector "De-clerck MCP Vlaams adressenregister".
- [x] ~~Antwoorden aan anderstalige klanten in hun eigen taal?~~ Ja: Nederlands, Frans en Engels (2026-12-09). Nog te doen: Franse en Engelse versies in `sjablonen.md`.
- [ ] Bereikt de Outlook-koppeling in claude.ai de gedeelde mailbox offerteaanvragen@? Kan ze categorieën zetten? (eerste test, anders werkt de app niet)
- [ ] Komen antwoorden die Fie verstuurt in de gedeelde mailbox terecht of enkel in haar eigen Verzonden items? (Fie vragen hoe het nu is; anders IT: Exchange-instelling). Voor de verzendkoppeling: zie repo declerck-mcp-gedeelde-mailbox (`opdracht.md`) › Wat IT moet instellen.
- [x] ~~**Verzendkoppeling, app-registratie in Entra:** op 2026-12-13 aan Bart gevraagd.~~ Koppeling online, getest op offertes-test@ en aangesloten in de test-app (2026-12-14).
- [ ] **Afzender toont "als" in plaats van "namens"** bij mails via de verzendkoppeling: open bij IT (Bart, 2026-12-15). Tot dan niet vrijgeven voor de live mailbox.
- [ ] **Test-app, verzenden en niet weerhouden echt testen (beheerder):** op offertes-test@ een conceptmail versturen (komt bij jou toe met "[TEST → …]"), een mail naar Niet weerhouden verplaatsen en met Toch weerhouden terugzetten. Nakijken: handtekening, hetzelfde gesprek, kopie in Verzonden items, mail in de juiste map.
- [ ] **Verzendkoppeling:** wie bouwt ze (Artometis of IT) en wie onderhoudt ze na de overdracht? Wat IT moet doen en de stand ervan: zie repo declerck-mcp-gedeelde-mailbox (`opdracht.md`). Fie en Frederik: akkoord per use case om vanuit de live mailbox te verzenden of er mails te verplaatsen (zie beslissing "Testfase op de testmailbox"). Fie: welke submappen en hoe ze heten.
- [x] **Bart (gevraagd op 2026-12-07):** Exchange-regel met een kopie van elke mail van offerteaanvragen@ naar offertes-test@, en Full Access voor Kristien op offertes-test@. Full Access werkt (2026-12-07). De kopieregel werkt sinds 2026-12-10 (op 2026-12-13 stonden er 26 mails in offertes-test@).
- [ ] **Kristien, test "Verzenden namens" afwerken op offertes-test@:** (1) vanuit Outlook op de pc opnieuw verzenden (vandaag geweigerd); (2) een mail naar een collega van De Clerck en in Outlook op de pc nakijken of "namens" zichtbaar is; (3) vanuit Gmail antwoorden op "test vanuit web" en nakijken of het antwoord in offertes-test@ komt, in hetzelfde gesprek. Werkt het op de pc ook na een dag niet, dan Bart vragen.
- [ ] **"Verzenden namens" op offerteaanvragen@:** pas laten instellen als het op offertes-test@ werkt, vóór de eerste use case met verzenden voor Fie.
- [ ] **Bij de go-live:** de Exchange-regel met de kopie naar offertes-test@ uitzetten.
- [ ] Volgorde van de use cases die we aan Fie vrijgeven (Fie en Frederik).
- [x] ~~**Handtekening (Fie):** voornaam of voor- en familienaam, functie, rechtstreeks nummer? U of je, ik- of wij-vorm?~~ Uit Fie's eigen mail: voor- en familienaam, "Afwezig op woensdag", adresblok; aanspreking u; wij voor De Clerck, ik voor Fie zelf (2026-12-13). Meer mails van Fie volgen als voorbeeld voor de toon.
- [x] ~~Collega die op woensdag triëert: Claude-account en toegang tot de app voorzien~~: niet nodig, Tine werkt niet met de app (2026-12-09).
- [ ] **Mailsjabloon voor telefonische aanvragen (Tine):** welke velden, en het onderwerp "Offerteaanvraag via telefoon". Met Fie en Tine af te spreken.
- [x] ~~Na hoeveel dagen zonder antwoord stelt de app een herinnering voor?~~ Fie stuurt ze elke vrijdag; de app houdt 5 dagen en laat alle herinneringen samen versturen (2026-12-19, zie beslissing). Ook bij buiten radius en zelfde aanvraag? (Kristien, 2026-12-19). Nog open (Fie): stuurt ze een tweede herinnering als er na een week nog niets is?; na hoeveel herinneringen stopt ze, en wat gebeurt er dan met de aanvraag? Gevraagd aan Fie op 2026-12-19; tot dan telt de app na elke herinnering opnieuw 5 dagen, zonder maximum.
- [ ] **Verzendkoppeling, citaat bij een herinnering:** kan ze de eerste mail onder de handtekening citeren, zoals een antwoord in Outlook? Nu staat de handtekening onder het citaat. Te vragen in de repo declerck-mcp-gedeelde-mailbox.
- [ ] Woonplaats in Admin2Win (aparte tabel, de klant verwijst naar een rij): bij een nieuwe klant de postnaam/deelgemeente (bv. BEVEREN-WAAS, 819 klanten) of de officiële fusiegemeente uit het adressenregister (BEVEREN-KRUIBEKE-ZWIJND, afgekapt, 6 klanten)? Te vragen aan Frederik (2026-12-14). Daarna: adres uit het register laten bevestigen en de woonplaats kiezen uit de lijst van Admin2Win voor die postcode.
- [x] ~~Namen van de Outlook-categorieën afspreken met Fie~~: Fie legde ze uit op 2026-12-07; ze worden statussen, bakjes en logboek in de app (zie beslissing van 2026-12-07).
- [ ] **Vragen aan Fie over haar categorieën:** verschil tussen "Doorgestuurd FDC" en "AFWACHTEN!"; Maldex: e-mailadres van Carlos, tekst van de doorsturing, afgehandeld of opvolgen (na hoeveel dagen?), krijgt de klant bericht?; wat is de accessoires-box en is de aanvraag daarna afgehandeld?; ramen én rolluiken samen: offerte of accessoires?; na hoeveel keer bellen zonder antwoord iets anders voorstellen?
- [ ] **Ontvangstbevestiging (Fie):** tekst bij renovatie, moment en één mail bij extra info zijn gekend (2026-12-13). Nog open: krijgen aannemers, Maldex-aanvragen en niet-weerhouden aanvragen ook een bevestiging? En stuurt ze na een beantwoorde vraag om extra info nog een tweede mail als alles in het ERP staat?
- [x] ~~Vorm van het referentienummer~~: OF-26-0042, bevestigd door de beheerder (2026-12-14). Nog open: de letters voor service.
- [x] ~~CRM: A, B, C of D?~~ Geen CRM; de app houdt de triage bij, al de rest zit in het ERP (2026-12-09).
- [ ] Wie behandelt de service-mails? (Service wacht tot na 1 januari; tot dan enkel doorsturen naar de servicemailbox.)
- [ ] **Regels van Fie verwerken:** Fie leverde haar regels en schermafbeeldingen uit het ERP aan. Voorbeeld per voorbeeld verwerken in `mailboxes/offertes/regels.md` en `sjablonen.md`, samen met de drie flows en de regel over het werfadres (2026-12-09).
- [ ] **Status in het ERP voor flow 3** (nog geen plannen of plannen meebrengen naar de toonzaal): welke status, en bij welke verkoper inplannen? (Frederik en Fie)
- [ ] **OneNote-dossier:** bij het aanmaken van een project in Admin2Win een leeg OneNote-dossier op SharePoint aanmaken (klant, werfadres, telefoonnummer) en de link in het ERP zetten. Indien haalbaar tegen 1 januari.
- [ ] **Bijlagen naar het ERP:** de AI verwerkt een bestand van maximaal 1 MB zonder link. Voorstel: de volledige mail (.msg) in het ERP zetten, zodat geen bijlage verloren gaat. Te testen in ts2.
- [x] ~~Garantietermijnen voor particulieren in de regels zetten~~: staan in `mailboxes/offertes/garanties.md`, overgenomen uit https://www.de-clerck.be/wp-content/uploads/DeClerck_Afspraken_versie2.pdf (2026-12-09). Verandert het document op de website, dan `garanties.md` mee aanpassen.
- [ ] **Garanties voor zakelijke klanten** (aannemers, professionelen): gelden dezelfde termijnen, en waar staan ze? (Frederik)
- [ ] **Kapot glas:** doorverwijzen naar een andere firma? (Frederik)
- [ ] **Plaatsingsdatum opzoeken in het ERP** om te zien of iets nog onder garantie kan vallen: kan dat in Admin2Win, en waar staat ze? (na 1 januari, samen met service) Staat als wens in `koppelingen/admin2win-uitbreidingen.md`.
- [ ] **Companyweb:** nagaan of er een koppeling of API is en wat die kost, voor het opzoeken van zakelijke klanten (voorstel van Frederik, 2026-12-09). Na 1 januari.
- [ ] **Bewaartermijn** van gearchiveerde mails (GDPR). Met Frederik te bepalen.
- [ ] **Groepsadres voor het Cloudflare-account** (bv. ai@ of aiadmin@): met Bart te bespreken. Voorlopig blijft het adres van Kristien actief; overdracht bij de oplevering, met documentatie.
