# legalflow (plugin)

Eén installeerbaar pakket dat de **`legalflow-memo` Agent Skill** en de **Legalflow remote
MCP-connector** samen levert.

## Structuur
```
legalflow/
├── .claude-plugin/
│   └── plugin.json                 # plugin-manifest (naam, versie, auteur)
├── .mcp.json                       # registreert de remote connector (server: "legalflow")
├── skills/
│   └── legalflow-memo/
│       └── SKILL.md                # de orkestratie-skill (naam bewust uniek: legalflow-memo)
└── README.md
```

## De connector (`.mcp.json`)
- `type: http` → Streamable-HTTP remote MCP, kale URL `https://legalflow-mcp.onrender.com/mcp`.
- **Geen token in het bestand** → de connector gebruikt **OAuth**: bij eerste gebruik ontdekt
  Claude/Cowork de auth-flow uit de server-metadata en toont een **"Autoriseren"**-knop. Vereist
  dat de server in OAuth-modus draait (`LEGALFLOW_OAUTH_ISSUER` gezet — zie
  `../../../server/DEPLOY.md` → "Auth — twee modi").
- Voor een **dev-/Claude-Code-opstelling met statisch token** kun je lokaal een variant met
  `headers.Authorization: "Bearer ${LEGALFLOW_TOKEN}"` gebruiken; dat is niet de leken-route.

De MCP-servernaam is `legalflow`, dus de tools heten intern
`mcp__plugin_legalflow_legalflow__legal_search` enz. De skill verwijst er functioneel naar
(`legal_search`, `verify_citations`, …).

## De skill (`skills/legalflow-memo/SKILL.md`)
Bron-van-waarheid blijft `../../../legalflow-memo/SKILL.md` in dit pakket; dit bestand is de
gebundelde kopie die met de plugin meereist. Houd ze in sync (zie sync-noot hieronder).

> **Naamgeving:** de skill heet bewust `legalflow-memo` (niet `legal-memo`) om botsing met een
> klant-eigen `legal-memo`-skill te vermijden. Niet hernoemen.

## Sync met de bron-SKILL.md
Na een wijziging aan de bron-skill:
```bash
cp packages/legalflow-mcp/cowork-skill/legalflow-memo/SKILL.md \
   packages/legalflow-mcp/cowork-skill/marketplace/plugins/legalflow/skills/legalflow-memo/SKILL.md
```
