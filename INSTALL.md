# Moonflow installeren — voor leken (Cowork desktop)

> Kopieerbaar install-blok voor de funnel/onboarding. Doel-omgeving: **Claude desktop (Cowork)**.
> Eén pakket levert de `moonflow-memo`-skill **én** de Moonflow-connector. **Geen token, geen
> terminal** — je logt in met één klik (OAuth).

## Zo installeer je het (een paar kliks)

1. **Voeg de Moonflow-marketplace toe.** Typ in Claude:
   ```
   /plugin marketplace add Lennardvanmierlo/moonflow-plugin
   ```
   (of het door ons aangeleverde adres)

2. **Installeer de plugin.**
   ```
   /plugin install moonflow@moonflow
   ```
   Hiermee komen de `moonflow-memo`-skill **en** de Moonflow-connector binnen.

3. **Autoriseer de connector.** Claude vraagt om de Moonflow-connector te verbinden →
   klik **"Autoriseren"** → log in met je Moonflow-account. (Eenmalig. Geen token nodig.)

4. **Gebruik.**
   ```
   /moonflow-memo <jouw juridische vraag>
   ```

Klaar. Je ziet live het stappenplan en de subagents, en krijgt een verdedigbare Word-memo met
geverifieerde voetnoten + een citatie-verificatierapport.

> Je betaalt geen inference apart — je eigen Claude-abonnement doet het denkwerk. De Moonflow-login
> geeft alleen toegang tot onze geverifieerde zoek-, verificatie- en render-laag. Je data blijft in
> je eigen omgeving.

---

**Werkt het niet?**
- *Geen "Autoriseren"-knop / connectie mislukt* → meld het bij Moonflow; mogelijk staat de
  OAuth-login op onze server nog niet aan voor jouw omgeving.
- *Skill verschijnt niet* → een los `SKILL.md` in `~/.claude/skills` volstaat niet voor
  desktop-Cowork; gebruik de marketplace-install hierboven (echt plugin-format).

---

## Voor technische gebruikers (Claude Code / dev) — token i.p.v. OAuth
Wie geen OAuth wil, kan de connector met een statisch token draaien:
```bash
export MOONFLOW_TOKEN="lf_xxx_door_moonflow_geleverd"
```
en in `.mcp.json` een `Authorization: Bearer ${MOONFLOW_TOKEN}`-header zetten. Zie
[`../server/DEPLOY.md`](../server/DEPLOY.md) → "Auth — twee modi".
