# Legalflow installeren — voor leken (Cowork desktop)

> Kopieerbaar install-blok voor de funnel/onboarding. Doel-omgeving: **Claude desktop (Cowork)**.
> Eén pakket levert de `legalflow-memo`-skill **én** de Legalflow-connector. **Geen token, geen
> terminal** — je logt in met één klik (OAuth).

## Zo installeer je het (een paar kliks)

1. **Voeg de Legalflow-marketplace toe.** Typ in Claude:
   ```
   /plugin marketplace add Lennardvanmierlo/legalflow-plugin
   ```
   (of het door ons aangeleverde adres)

2. **Installeer de plugin.**
   ```
   /plugin install legalflow@legalflow
   ```
   Hiermee komen de `legalflow-memo`-skill **en** de Legalflow-connector binnen.

3. **Autoriseer de connector.** Claude vraagt om de Legalflow-connector te verbinden →
   klik **"Autoriseren"** → log in met je Legalflow-account. (Eenmalig. Geen token nodig.)

4. **Gebruik.**
   ```
   /legalflow-memo <jouw juridische vraag>
   ```

Klaar. Je ziet live het stappenplan en de subagents, en krijgt een verdedigbare Word-memo met
geverifieerde voetnoten + een citatie-verificatierapport.

> Je betaalt geen inference apart — je eigen Claude-abonnement doet het denkwerk. De Legalflow-login
> geeft alleen toegang tot onze geverifieerde zoek-, verificatie- en render-laag. Je data blijft in
> je eigen omgeving.

---

**Werkt het niet?**
- *Geen "Autoriseren"-knop / connectie mislukt* → meld het bij Legalflow; mogelijk staat de
  OAuth-login op onze server nog niet aan voor jouw omgeving.
- *Skill verschijnt niet* → een los `SKILL.md` in `~/.claude/skills` volstaat niet voor
  desktop-Cowork; gebruik de marketplace-install hierboven (echt plugin-format).

---

## Voor technische gebruikers (Claude Code / dev) — token i.p.v. OAuth
Wie geen OAuth wil, kan de connector met een statisch token draaien:
```bash
export LEGALFLOW_TOKEN="lf_xxx_door_legalflow_geleverd"
```
en in `.mcp.json` een `Authorization: Bearer ${LEGALFLOW_TOKEN}`-header zetten. Zie
[`../server/DEPLOY.md`](../server/DEPLOY.md) → "Auth — twee modi".
