# Moonflow — plugin-marketplace

Dit is de **mini-marketplace** waaruit een klant de **`moonflow`-plugin** installeert in zijn eigen
Claude (desktop-Cowork). De plugin bundelt twee dingen in één pakket:

1. **De `moonflow-memo` Agent Skill** — de zichtbare orkestratie (stappenplan + parallelle
   onderzoeks- en review-subagents) die de klant live ziet draaien.
2. **De Moonflow remote MCP-connector** — de server-side IP-tools (`legal_search`,
   `retrieve_document`, `verify_citations`, `render_memo_docx`, `get_playbook`/`save_playbook`),
   automatisch geregistreerd via `.mcp.json`. De implementatie blijft op onze server; de klant
   ziet alleen het recept-skelet.

Resultaat: één install-flow in plaats van twee losse handelingen.

---

## INSTALL — voor de klant (geen token, geen terminal)

De volledige kopieerbare versie staat in [`INSTALL.md`](INSTALL.md). Kort:

### Stap 1 — Voeg de Moonflow-marketplace toe
```
/plugin marketplace add Lennardvanmierlo/moonflow-plugin
```
(of het door ons aangeleverde adres)

### Stap 2 — Installeer de plugin
```
/plugin install moonflow@moonflow
```
Dit installeert de `moonflow-memo`-skill **én** registreert de Moonflow-connector in één keer.

### Stap 3 — Autoriseer de connector
Claude vraagt om de Moonflow-connector te verbinden → klik **"Autoriseren"** → log in met je
Moonflow-account (OAuth, eenmalig). Geen token nodig.

### Stap 4 — Gebruik
```
/moonflow-memo Mag een Nederlandse verwerker persoonsgegevens naar een VS-dienst doorgeven na Schrems II?
```
Je ziet live het stappenplan en de subagents, en krijgt een geverifieerde Word-memo + een
citatie-verificatierapport.

> Je betaalt geen inference apart — je eigen Claude-abonnement doet het denkwerk. De Moonflow-login
> geeft alleen toegang tot onze geverifieerde zoek-, verificatie- en render-laag.

---

## Verifiëren dat het werkt
- `/plugin` → de `moonflow`-plugin staat als **installed/enabled**.
- De connector-tools zijn beschikbaar (`legal_search`, `verify_citations`, `render_memo_docx`, …).
- `/moonflow-memo` verschijnt als slash-command en triggert het stappenplan-paneel.

## Problemen oplossen
- **Geen "Autoriseren"-knop / connectie mislukt** → meld het bij Moonflow; mogelijk staat de
  OAuth-login op onze server nog niet aan voor jouw omgeving.
- **`legal_search` geeft een nette foutmelding** → de serverkant mist de Moonlit-key (onze kant);
  meld dit bij Moonflow.
- **Skill verschijnt niet** → een los `SKILL.md` in `~/.claude/skills` volstaat niet voor
  desktop-Cowork; gebruik de marketplace-install hierboven (echt plugin-format).

---

## Voor ontwikkelaars — lokaal testen
Vanuit de repo-root van dit pakket:
```
/plugin marketplace add ./packages/moonflow-mcp/cowork-skill/marketplace
/plugin install moonflow@moonflow
```
Zie [plugins/moonflow/README.md](plugins/moonflow/README.md) voor de pakketstructuur.
