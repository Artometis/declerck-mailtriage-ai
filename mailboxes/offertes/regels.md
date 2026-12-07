# Mailbox offertes: regels

Dit bestand bevat de regels die Fie en Frederik bepalen. Wijzig hier, niet in de app. Na elke wijziging: testmails opnieuw laten lopen (zie `handleiding/werkwijze.md`).

Alles tussen [te bevestigen] is nog niet beslist.

## Bronnen

Offerteaanvragen komen op drie manieren binnen:

| Bron | Herkenning | Wat erin staat |
|---|---|---|
| Offerteformulier website | onderwerp "Nieuwe offerteaanvraag van …" | naam, e-mail, telefoon, straat, huisnummer, stad/plaats, type, gewenste uitvoeringsdatum, aantal ramen / schuiframen / deuren, vrije tekst, bijlagen als downloadlink. **Geen postcode** (het onderwerp toont `{Postcode:9}`), geen apart werfadres |
| Contactformulier website | onderwerp "Nieuwe contactaanvraag van …" | naam, e-mail, telefoon, vrije tekst. Geen adresveld: een adres staat soms in de tekst |
| Vrije mail | al de rest, vaak doorgestuurd via info@ | alles mogelijk, ook in een andere taal |

## Bakjes (soort)

Elke mail komt in één bakje. Twijfel je, zet hem in "onzeker" en leg uit waarom.

| Bakje | Wanneer |
|---|---|
| offerte particulier | Een particulier vraagt een prijs of offerte voor ramen, deuren, rolluiken … |
| aannemer / aanbesteding | Een bouwbedrijf of aannemer vraagt een prijs, vaak met bestek, meetstaat of plannen. Wie dit opvolgt: [te bevestigen] |
| accessoires | De vraag gaat **enkel** over accessoires: rolluiken, screens, muggenramen. Fie maakt een dossier aan en deelt het met de accessoires-box (zie › Doorsturen). Gaat het over ramen of deuren **én** accessoires: offerte particulier, of ook accessoires? [te bevestigen met Fie] |
| enkel poort | De vraag gaat **enkel** over een sectionaalpoort. Voorstel: doorsturen naar Maldex (zie › Doorsturen). Een poort samen met ramen of deuren: offerte particulier [te bevestigen met Fie] |
| service | Nazorg, klachten, herstellingen, opvolging van een lopend dossier. [Criteria te bevestigen met Fie] |
| niet voor ons | Zie › Niet voor ons. **Enkel een voorstel: Fie beslist altijd.** |
| onzeker | Geen van de bakjes is duidelijk. Altijd met uitleg waarom |

## Velden

Te extraheren uit elke offerteaanvraag:

| Veld | Opmerking |
|---|---|
| naam | voornaam en familienaam als ze er staan |
| gsm | |
| e-mail | |
| adres | adres van de klant |
| werfadres | adres van de werken; vaak anders dan het adres van de klant. Bij het offerteformulier: is het ingevulde adres het klantadres of het werfadres? [te bevestigen] |
| postcode | ontbreekt altijd in het offerteformulier: als voorstel aanvullen via de adrescontrole |
| type project | uit het formulier (bv. Renovatie/verbouwing). [lijst van types te bevestigen] |
| aantal | ramen, schuiframen, deuren, rolluiken: uit de tellers of uit de tekst |
| producten | |
| afmetingen | met vermelding dagmaat of buitenmaat |
| kleur | bv. RAL-code |
| gewenste uitvoeringsdatum | |
| bijlagen | namen van bijlagen en downloadlinks |
| hoe leerde de klant ons kennen | enkel als het in de tekst staat ("op aanraden van …") |
| opmerkingen | |

[Fie schrijft haar volledige lijst op; die vervangt of vult deze lijst aan.]

## Volledigheid

Een aanvraag is volledig als ze minstens bevat:

- naam (is een voornaam nodig? [te bevestigen])
- gsm
- e-mail
- adres
- werfadres

[Voorlopige lijst. Fie levert haar volledige lijst (week van 7 december).]

Geldt voor het bakje "offerte particulier". Voor aannemers gelden andere criteria [te bevestigen].

Volledigheid bepaalt **niet** de volgorde in de lijst, wel de voorgestelde actie: volledig → klaar voor ERP; onvolledig → conceptmail met de ontbrekende vragen.

## Adrescontrole

Fie zoekt elk adres op in Google Maps om typfouten te vinden. De assistent doet hetzelfde:

1. Zoek het adres (en werfadres) op.
2. Uitkomst:
   - **gevonden**: het adres bestaat zoals de klant het schreef; vul de postcode aan;
   - **voorstel**: er is een adres gevonden dat licht afwijkt (typfout, andere schrijfwijze, ontbrekende postcode). Toon beide en vraag Fie of het voorstel klopt;
   - **niet gevonden**: geen bruikbare treffer. Vraag het adres na bij de klant;
   - **geen adres**: de mail bevat geen adres.
3. Verander het adres nooit zelf. Een voorstel is altijd een voorstel.

## Regio

Werfadres (of, als dat ontbreekt, het adres) in het **Waasland** = belangrijk voor de prioriteit.

Lijst van gemeenten die tot het Waasland gerekend worden: [te bevestigen met Frederik]. Voorstel ter bespreking, voorlopig in gebruik in de live app:

> Beveren (met Kallo, Melsele, Haasdonk, Vrasene, Verrebroek, Kieldrecht, Doel), Kruibeke, Zwijndrecht, Sint-Gillis-Waas (met Meerdonk, De Klinge, Sint-Pauwels), Stekene, Sint-Niklaas (met Belsele, Nieuwkerken, Sinaai), Temse (met Steendorp, Tielrode), Waasmunster, Lokeren (met Moerbeke). Hamme?

**Hoe de regio bepaald wordt** (voorlopig, sinds 2026-12-06; [te bevestigen met Frederik]):

1. Vond de adrescontrole het adres in het adressenregister, dan telt de **ligging** (GPS-punt): ligt het binnen de Waasland-polygoon in `waasland.geojson`, dan is het Waasland.
2. Anders telt de **plaatsnaam** die de klant schreef, vergeleken met de lijst hierboven. Schrijfwijze maakt niet uit (spaties of streepjes, hoofdletters, "St." voor "Sint", postcode erbij).

`waasland.geojson` bevat de officiële gemeentegrenzen (Digitaal Vlaanderen, 2025, na de fusies) van de 7 gemeenten uit de lijst: Beveren-Kruibeke-Zwijndrecht, Sint-Gillis-Waas, Stekene, Sint-Niklaas, Temse, Waasmunster en Lokeren (met Moerbeke). Hamme zit er niet in. De grenzen zijn vereenvoudigd tot ongeveer 20 m; een adres pal op een gemeentegrens kan dus aan de verkeerde kant vallen. Een gemeente toevoegen of weglaten: vraag het aan Claude, die haalt de officiële grens opnieuw op.

Uitkomst: Waasland | buiten regio | onbekend (geen adres).

## Klant

| Uitkomst | Wanneer |
|---|---|
| bestaande klant | bevestigd in het ERP op adres, naam of e-mail |
| via klant | de klant schrijft dat hij De Clerck kent via een bestaande klant, familie, vrienden, buren … Noteer van wie, als dat er staat. [wat hier precies telt: te bevestigen] |
| nieuw | niet gevonden in het ERP, geen verwijzing |
| onzeker | meerdere of twijfelachtige treffers in het ERP: toon de kandidaten |

Een hint uit de tekst ("jullie plaatsten 10 jaar geleden onze ramen") wordt vermeld, maar is geen bevestiging.

**Hoe de klant opgezocht wordt in het ERP (Admin2Win)** (voorstel sinds 2026-12-07, [te bevestigen met Fie en Frederik]):

Het ERP wordt enkel **gelezen**. Opzoeken maakt of wijzigt nooit een klantfiche. Zolang we testen, gebeurt het in het testdossier **ts2** (zie `beslissingen.md`).

1. Zoek op het **e-mailadres** van de afzender of uit het formulier.
2. Niets gevonden? Zoek op de **naam** zoals de klant die schreef (Admin2Win zoekt alle woorden samen in naam, gemeente en e-mail).
3. Niets gevonden? Zoek op het **adres**: straat en gemeente, bij voorkeur de officiële schrijfwijze uit de adrescontrole. Werfadres anders dan het klantadres? Zoek ook op het werfadres (een eerder project op dat adres).
   Let op: Admin2Win zoekt (nog) niet op straat, enkel op naam, gemeente en e-mail (vastgesteld 2026-12-07). Deze stap kan dus nog niet; Fie zoekt het adres zelf op als het nodig is.
4. Als contactpersoon: is de afzender een aannemer of bedrijf, zoek dan ook bij de contactpersonen.

Uitkomst:

- **één fiche** gevonden op e-mail of op adres (straat, huisnummer en gemeente kloppen): bestaande klant, met klantcode en naam;
- **enkel op naam** gevonden: onzeker. Een naam alleen is geen bevestiging;
- **meerdere fiches** (bv. twee fiches met hetzelfde e-mailadres): onzeker. Toon alle kandidaten (code, naam, gemeente, status) en laat Fie kiezen. Kies nooit zelf;
- **niets** gevonden: nieuw (of "via klant", als er een verwijzing in de tekst staat).

Toon bij elke gevonden fiche ook de **status** uit het ERP (bv. klant, prospect). Telt een prospect (iemand die al eens offerte vroeg, maar nooit klant werd) als bestaande klant, als nieuw, of krijgt het een eigen uitkomst "gekend als prospect"? [te bevestigen met Fie en Frederik]. Tot dan: uitkomst volgens de tabel, met de status erbij vermeld.

Twee fiches voor dezelfde persoon zijn mogelijk een dubbel in het ERP. Meld dat aan Fie; voeg zelf nooit fiches samen of wijzig er een.

## Grootte

Een **degelijk project** heeft minstens 8 ramen en deuren samen [drempel te bevestigen; tellen rolluiken mee? te bevestigen]. Minder = klein. Onbekend als er geen aantal staat.

## Niet voor ons

Vragen die De Clerck normaal niet doet:

- enkel glas vervangen;
- herstellingen aan ramen of deuren die niet van De Clerck komen.

[Lijst aan te vullen met Fie.] Markeer zo'n mail met "mogelijk niet voor ons" en leg uit waarom. Nooit zelf afwijzen: Fie beslist.

## Niet weerhouden

Wanneer Fie beslist dat een aanvraag geen project is voor De Clerck. Elke stap gebeurt pas na een klik van Fie.

1. **Reden kiezen.** De assistent stelt een reden voor, Fie bevestigt of past aan:
   - buiten regio
   - te klein
   - enkel glas vervangen
   - herstelling van ramen of deuren die niet van De Clerck komen
   - andere (met vrije tekst)

   [Lijst te bevestigen met Fie.] De reden wordt bewaard, zodat Frederik later kan zien hoeveel aanvragen afvallen en waarom.
2. **Antwoord aan de klant.** De assistent stelt altijd een conceptmail voor (zie `sjablonen.md` › Niet weerhouden). Fie verstuurt, past aan of slaat over. Krijgt elke klant een antwoord, of enkel particulieren? [te bevestigen]
3. **De mail.**
   - Status "niet weerhouden" in de app (zie › Statussen). Fie gebruikt nu soms de Outlook-categorie "Buiten radius!" en wil die schrappen.
   - Verplaatsen naar de map "Niet weerhouden" in de mailbox offerteaanvragen [naam en bestaande mappen te bevestigen met Fie].
   - **Nooit verwijderen.**
   - In de app verdwijnt de mail uit de lijst. Hij blijft terug te vinden via de filter "Afgehandeld", met de knop "Toch weerhouden" om hem terug te zetten.

Hoe lang mails en gegevens van niet-weerhouden aanvragen bewaard blijven (privacy, GDPR): [te bevestigen met Frederik].

Mag de collega die op woensdag triëert ook "niet weerhouden" kiezen, of laat die zo'n mail staan voor Fie? [te bevestigen]

## Prioriteit

Binnen het bakje "offerte particulier" sorteren op:

1. bestaande klant of via klant;
2. in het Waasland;
3. degelijk project;
4. daarna op ontvangstdatum, oudste eerst.

Deze volgorde is een voorstel: exacte rangorde [te bevestigen met Fie en Frederik].

Prioriteitsniveaus: [te bevestigen, bv. hoog / normaal / laag].

## Doorsturen

Elke doorsturing gebeurt pas na een klik van Fie. De app zet de mail of het dossier klaar; Fie verstuurt.

| Naar | Wanneer | Wat daarna |
|---|---|---|
| **Frederik** | Fie twijfelt of iets moet nagevraagd worden: radius, speciale aanvraag … | Status "navraag bij Frederik". Antwoordt Frederik "voorlopig niets doen", dan wordt het "geparkeerd na navraag" |
| **Maldex** (Carlos), externe partner voor poorten | Bakje "enkel poort": een aanvraag voor **enkel** een sectionaalpoort | Maldex contacteert de klant en spreekt met hem af. Carlos stuurt daarna de offerte naar De Clerck; die wordt intern verwerkt. Status "doorgestuurd naar Maldex" |
| **accessoires-box** | Bakje "accessoires" | Fie maakt een dossier aan en deelt het met de accessoires-box. Status "doorgestuurd naar accessoires" |
| **service** | Bakje "service" | Status "doorgestuurd naar service" |

Nog te bevestigen met Fie:

- Maldex: e-mailadres van Carlos en de tekst van de doorsturing [te bevestigen]. Is de aanvraag voor Fie afgehandeld zodra ze doorgestuurd is, of volgt ze op als de offerte van Maldex uitblijft? Na hoeveel dagen? [te bevestigen]
- Accessoires: wat is "de accessoires-box" precies (een mailadres, een gedeelde map)? Is de aanvraag daarna voor Fie afgehandeld? [te bevestigen]
- Frederik: wat is het verschil tussen "Doorgestuurd FDC" en "AFWACHTEN!"? Voorstel: FDC = de vraag ligt nog bij Frederik; AFWACHTEN = Frederik antwoordde, voorlopig niets doen [te bevestigen].

## Statussen

Elke aanvraag heeft altijd precies **één** status. Die staat in de database van de app (zie `beslissingen.md`, 2026-12-07).

| Status | Betekenis | Groep in de lijst | Was in Outlook |
|---|---|---|---|
| nieuw | nog niets mee gedaan | te behandelen | (geen categorie) |
| antwoord ontvangen | de klant, Frederik of Maldex antwoordde | te behandelen | |
| wacht op Fie | de assistent twijfelt of Fie moet beslissen | te behandelen | |
| klaar voor ERP | volledig, wacht op aanmaak project | te behandelen | |
| extra info gevraagd | vraag om extra info verstuurd, wacht op de klant | wacht, ingeklapt | Wachten op feedback/ opvolgen! |
| herinnering gestuurd | geen antwoord na [aantal dagen te bevestigen], herinnering verstuurd | wacht, ingeklapt | |
| uitgenodigd in toonzaal | klant uitgenodigd in de toonzaal, nog geen datum afgesproken | wacht, ingeklapt | TZ |
| navraag bij Frederik | vraag aan Frederik gesteld, nog geen antwoord | wacht, ingeklapt | Doorgestuurd FDC |
| geparkeerd na navraag | Frederik antwoordde: voorlopig geen actie. Blijft staan, zodat Fie het opnieuw bekijkt als de klant terugkomt | wacht, ingeklapt | AFWACHTEN! |
| doorgestuurd naar Maldex | enkel poort, doorgestuurd naar Carlos; wacht op de offerte van Maldex [of afgehandeld: te bevestigen] | wacht, ingeklapt | Carlos Maldex |
| doorgestuurd naar accessoires | dossier aangemaakt en gedeeld met de accessoires-box | afgehandeld [te bevestigen] | Acc. |
| doorgestuurd naar service | | afgehandeld | |
| niet weerhouden | Fie besliste: geen project voor De Clerck (zie › Niet weerhouden) | afgehandeld | Buiten radius! (Fie schrapt die) |
| afgehandeld | project aangemaakt of afgesloten | afgehandeld | |

"Afgehandeld" betekent: uit de lijst, terug te vinden via de filter "Afgehandeld".

Wat Fie's andere Outlook-categorieën worden:

- **Opgebeld om meer info te verkrijgen**: geen status, maar een gebeurtenis in het logboek ("gebeld, geen antwoord"), want het kan meermaals gebeuren (zie › Logboek).
- **DLM** (doorgemaild naar de collega van woensdag): valt weg. Het label "In behandeling door …" en het logboek tonen wie wat deed.

**Outlook-categorieën.** De bron is de database van de app. Of de app de status daarnaast ook als categorie op de mail in Outlook zet, hangt af van een test: kan de koppeling categorieën zetten in de gedeelde mailbox? [te bevestigen]. Bij de start zet de app de categorieën die nu al op de mails staan om naar de status uit de tabel, zodat het lopende werk niet verloren gaat. Fie bevestigt die omzetting.

Wie een mail behandelt, krijgt automatisch het label **"In behandeling door …"**, zichtbaar voor iedereen.

Een antwoord telt als verstuurd als het via de app vertrok, of als er in dezelfde conversatie een mail vanuit offerteaanvragen@ vertrok (ook rechtstreeks vanuit Outlook).

## Logboek

Naast de status houdt de app per aanvraag een logboek bij: wat gebeurde er, wanneer en door wie. Een gebeurtenis wordt nooit gewist of overschreven.

| Gebeurtenis | Wat er bewaard wordt |
|---|---|
| status gewijzigd | van welke status naar welke |
| mail verstuurd | welk sjabloon (ontvangstbevestiging, vraag om extra info, herinnering, niet weerhouden …) |
| antwoord ontvangen | van wie (klant, Frederik, Maldex) |
| gebeld | uitkomst: geen antwoord / gesproken, met een korte notitie |
| vraag aan Frederik | de vraag, en later zijn antwoord |
| doorgestuurd | naar wie (Maldex, accessoires-box, service) |
| notitie | vrije tekst van Fie of de collega van woensdag |

Bij elke gebeurtenis: datum en uur, en wie het deed.

Na hoeveel keer bellen zonder antwoord stelt de app iets voor (bv. een mail sturen)? [te bevestigen met Fie]

Contactmomenten met de klant gaan later naar het CRM, zodra dat gekozen is (zie `beslissingen.md`, 2026-12-06).

## Referentienummer

Elke aanvraag krijgt een **referentienummer** zodra ze in de database van de app komt, bv. **OF-26-0042**: OF = mailbox offertes, 26 = jaar, daarna een volgnummer. De service-mailbox krijgt later SV-…. [Vorm te bevestigen.]

- Een nummer wordt nooit hergebruikt, ook niet als de aanvraag niet weerhouden wordt.
- Het nummer staat in **elke mail die we naar de klant sturen**:
  - in het **onderwerp**, achteraan tussen haken: `Uw aanvraag bij De Clerck Ramen en Deuren [OF-26-0042]`;
  - in de **body**, één regel boven de groet: "Uw referentie: OF-26-0042".
- Ook in een doorsturing naar Frederik of Maldex, zodat hun antwoord bij de juiste aanvraag terechtkomt.

Komt er een mail binnen, dan zoekt de app in deze volgorde bij welke aanvraag die hoort:

1. **dezelfde conversatie** in Outlook (een antwoord op onze mail);
2. het **referentienummer** in onderwerp of tekst (ook als de klant een nieuwe mail begint of doorstuurt);
3. het **e-mailadres** van de afzender. Dat is enkel een voorstel: de app vraagt Fie of het om die aanvraag gaat. Eén klant kan meerdere aanvragen hebben; de app kiest nooit zelf.

Hoort de mail bij een aanvraag, dan wordt de status "antwoord ontvangen" en komt de aanvraag bij "te behandelen".

Zodra er een project in het ERP is, bewaart de app ook het ERP-nummer bij de aanvraag. Het referentienummer blijft.

## Ontvangstbevestiging

Fie laat elke klant weten dat zijn aanvraag verwerkt is, ook als er geen extra info nodig is. De app zet die bevestiging klaar (zie `sjablonen.md` › Ontvangstbevestiging); Fie verstuurt.

- Krijgt elke aanvraag een bevestiging, ook een aannemer, een aanvraag voor Maldex of een aanvraag die niet weerhouden wordt? [te bevestigen met Fie]
- Is er extra info nodig: één mail (de vraag om extra info is de bevestiging), of twee aparte mails? [te bevestigen met Fie]
- Wanneer: meteen bij het triëren, of pas als de aanvraag volledig is? [te bevestigen met Fie]

## ERP-project aanmaken

Velden die bij een volledig dossier in het ERP ingevuld worden: [te bevestigen zodra de MCP-server van de ERP-leverancier beschikbaar is].
