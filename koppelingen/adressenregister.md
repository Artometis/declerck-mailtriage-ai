# Koppeling: Vlaams adressenregister (adres-MCP)

De app controleert elk adres via een MCP-server die het officiële Vlaamse adressenregister bevraagt (functie `adres_controleren`).

- **Code:** de gedeelde server van Artometis, repo `Artometis/MCP-Vlaams-Adressenregister`, lokaal `C:\ReposPrive\Artometis\_Gedeeld\mcp-vlaams-adressenregister`. Hoe hij werkt, testen en publiceren: zie de README en CLAUDE.md daar.
- **Deze deployment is van De Clerck:** een eigen Cloudflare-account op naam van De Clerck, zodat Artometis geen verwerker wordt van klantgegevens. Andere klanten van Artometis krijgen elk een eigen account; er is geen gedeelde server.

## Deployment De Clerck

| Wat | Waarde |
|---|---|
| Cloudflare-account | login op het domein van De Clerck; wachtwoord in RoboForm |
| Workers-subdomein | `de-clerck` |
| Adres | `https://mcp-vlaams-adressenregister.de-clerck.workers.dev/mcp/<sleutel>` |
| Geheime `SLEUTEL` | ingesteld; staat in RoboForm, nooit in git of in de chat. `/mcp` zonder sleutel geeft 404 |
| Connector in claude.ai | **"De-clerck MCP Vlaams adressenregister"** (de app zoekt exact die naam) |
| In deze repo | `.mcp.json` (via `ADRESSENREGISTER_MCP_SLEUTEL`), `app/live/` en `app/test/` |

Publiceren: in de map van de gedeelde server `npx wrangler login` met het account van De Clerck, dan `npm test` en `npm run publiceer`.

De app leest de velden van het antwoord (`Resultaat`, `GevondenAdres`). Wordt de server aangepast, controleer dan de app hier mee.

## Open punten

- Overdracht van het Cloudflare-account aan de IT-dienst van De Clerck: wachtwoord, tweestapsverificatie en sleutel; de login eventueel naar een algemeen adres van De Clerck verplaatsen.
- Akkoord van Frederik om met echte klantadressen te werken **[te bevestigen]**: stond open in de server-repo, maar de live app gebruikt de adrescontrole al sinds 2026-12-06. Noteer het akkoord in `beslissingen.md` en schrap dit punt.
