# moonflow (plugin)

Eén installeerbaar pakket dat de **`moonflow-memo` Agent Skill** en de **Moonflow remote
MCP-connector** samen levert.

## Structuur
```
moonflow/
├── .claude-plugin/
│   └── plugin.json                 # plugin-manifest (naam, versie, auteur)
├── .mcp.json                       # registreert de remote connector (server: "moonflow")
├── skills/
│   └── moonflow-memo/
│       └── SKILL.md                # de orkestratie-skill (naam bewust uniek: moonflow-memo)
└── README.md
```

## De connector (`.mcp.json`)
- `type: http` → Streamable-HTTP remote MCP, kale URL `https://moonflow-mcp.onrender.com/mcp`.
- **Geen token in het bestand** → de connector gebruikt **OAuth**: bij eerste gebruik ontdekt
  Claude/Cowork de auth-flow uit de server-metadata en toont een **"Autoriseren"**-knop. Vereist
  dat de server in OAuth-modus draait (`MOONFLOW_OAUTH_ISSUER` gezet — zie
  `../../../server/DEPLOY.md` → "Auth — twee modi").
- Voor een **dev-/Claude-Code-opstelling met statisch token** kun je lokaal een variant met
  `headers.Authorization: "Bearer ${MOONFLOW_TOKEN}"` gebruiken; dat is niet de leken-route.

De MCP-servernaam is `moonflow`, dus de tools heten intern
`mcp__plugin_moonflow_moonflow__legal_search` enz. De skill verwijst er functioneel naar
(`legal_search`, `verify_citations`, …).

## De skill (`skills/moonflow-memo/SKILL.md`)
Bron-van-waarheid blijft `../../../moonflow-memo/SKILL.md` in dit pakket; dit bestand is de
gebundelde kopie die met de plugin meereist. Houd ze in sync (zie sync-noot hieronder).

> **Naamgeving:** de skill heet bewust `moonflow-memo` (niet `legal-memo`) om botsing met een
> klant-eigen `legal-memo`-skill te vermijden. Niet hernoemen.

## Sync met de bron-SKILL.md
Na een wijziging aan de bron-skill:
```bash
cp packages/moonflow-mcp/cowork-skill/moonflow-memo/SKILL.md \
   packages/moonflow-mcp/cowork-skill/marketplac./plugins/moonflow/skills/moonflow-memo/SKILL.md
```
