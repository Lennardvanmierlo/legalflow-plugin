# Legalflow — plugin-marketplace

Dit is de **mini-marketplace** waaruit een klant de **`legalflow`-plugin** installeert in zijn eigen
Claude (desktop-Cowork). De plugin bundelt twee dingen in één pakket:

1. **De `legalflow-memo` Agent Skill** — de zichtbare orkestratie (stappenplan + parallelle
   onderzoeks- en review-subagents) die de klant live ziet draaien.
2. **De Legalflow remote MCP-connector** — de server-side IP-tools (`legal_search`,
   `retrieve_document`, `verify_citations`, `render_memo_docx`, `get_playbook`/`save_playbook`),
   automatisch geregistreerd via `.mcp.json`. De implementatie blijft op onze server; de klant
   ziet alleen het recept-skelet.

Resultaat: één install-flow in plaats van twee losse handelingen.

---

## INSTALL — voor de klant (geen token, geen terminal)

De volledige kopieerbare versie staat in [`INSTALL.md`](INSTALL.md). Kort:

### Stap 1 — Voeg de Legalflow-marketplace toe
```
/plugin marketplace add Lennardvanmierlo/legalflow-plugin
```
(of het door ons aangeleverde adres)

### Stap 2 — Installeer de plugin
```
/plugin install legalflow@legalflow
```
Dit installeert de `legalflow-memo`-skill **én** registreert de Legalflow-connector in één keer.

### Stap 3 — Autoriseer de connector
Claude vraagt om de Legalflow-connector te verbinden → klik **"Autoriseren"** → log in met je
Legalflow-account (OAuth, eenmalig). Geen token nodig.

### Stap 4 — Gebruik
```
/legalflow-memo Mag een Nederlandse verwerker persoonsgegevens naar een VS-dienst doorgeven na Schrems II?
```
Je ziet live het stappenplan en de subagents, en krijgt een geverifieerde Word-memo + een
citatie-verificatierapport.

> Je betaalt geen inference apart — je eigen Claude-abonnement doet het denkwerk. De Legalflow-login
> geeft alleen toegang tot onze geverifieerde zoek-, verificatie- en render-laag.

---

## Verifiëren dat het werkt
- `/plugin` → de `legalflow`-plugin staat als **installed/enabled**.
- De connector-tools zijn beschikbaar (`legal_search`, `verify_citations`, `render_memo_docx`, …).
- `/legalflow-memo` verschijnt als slash-command en triggert het stappenplan-paneel.

## Problemen oplossen
- **Geen "Autoriseren"-knop / connectie mislukt** → meld het bij Legalflow; mogelijk staat de
  OAuth-login op onze server nog niet aan voor jouw omgeving.
- **`legal_search` geeft een nette foutmelding** → de serverkant mist de Moonlit-key (onze kant);
  meld dit bij Legalflow.
- **Skill verschijnt niet** → een los `SKILL.md` in `~/.claude/skills` volstaat niet voor
  desktop-Cowork; gebruik de marketplace-install hierboven (echt plugin-format).

---

## Voor ontwikkelaars — lokaal testen
Vanuit de repo-root van dit pakket:
```
/plugin marketplace add ./packages/legalflow-mcp/cowork-skill/marketplace
/plugin install legalflow@legalflow
```
Zie [plugins/legalflow/README.md](plugins/legalflow/README.md) voor de pakketstructuur.
