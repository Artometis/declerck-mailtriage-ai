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
   - Outlook-categorie "Niet weerhouden" [naam te bevestigen met Fie].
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

## Statussen

| Status | Betekenis | Groep in de lijst |
|---|---|---|
| nieuw | nog niets mee gedaan | bovenaan |
| antwoord ontvangen | de klant antwoordde op onze vraag | bovenaan |
| wacht op Fie | de assistent twijfelt of Fie moet beslissen | bovenaan |
| extra info gevraagd | vraag verstuurd, wacht op de klant | onderaan, ingeklapt |
| herinnering gestuurd | geen antwoord na [aantal dagen te bevestigen], herinnering verstuurd | onderaan, ingeklapt |
| klaar voor ERP | volledig, wacht op aanmaak project | bovenaan |
| doorgestuurd naar service | | uit de lijst (filter "Afgehandeld") |
| niet weerhouden | Fie besliste: geen project voor De Clerck (zie › Niet weerhouden) | uit de lijst (filter "Afgehandeld") |
| afgehandeld | project aangemaakt of afgesloten | uit de lijst (filter "Afgehandeld") |

De status wordt bewaard als **categorie op de mail in Outlook**. Namen van de categorieën: [te bevestigen met Fie].

Wie een mail behandelt, krijgt automatisch het label **"In behandeling door …"**, zichtbaar voor iedereen.

Een antwoord telt als verstuurd als het via de app vertrok, of als er in dezelfde conversatie een mail vanuit offerteaanvragen@ vertrok (ook rechtstreeks vanuit Outlook).

## ERP-project aanmaken

Velden die bij een volledig dossier in het ERP ingevuld worden: [te bevestigen zodra de MCP-server van de ERP-leverancier beschikbaar is].
