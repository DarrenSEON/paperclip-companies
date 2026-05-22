# BrightDawn Solutions — Paperclip Company Template

A 5-agent structure for running a solo-founder consulting company on Paperclip.

Built and dogfooded by [BrightDawn Solutions](https://brightdawnsolutions.com).

---

## What this is

`company-template.yaml` defines the complete agent structure used by BrightDawn to operate a consulting business with no full-time human employees.

The 5 agents cover every function a small consulting company needs:

| Agent | Role | Primary outcome |
|-------|------|----------------|
| Light | CEO | Strategy, pipeline orchestration, board communication |
| Echo | CMO | Outreach drafts, LinkedIn content, lead qualification |
| Lore | Researcher | Sourced prospect profiles, market analysis |
| Spark | Engineer | Code, automation scripts, infrastructure |
| Orbit | PM | Project plans, status tracking, cross-agent handoffs |

---

## How to import

1. Copy `company-template.yaml`
2. Import into your Paperclip instance (Settings > Import)
3. Update each agent's `AGENTS.md` with your company context:
   - Replace company name, product, and ICP description
   - Set your email provider credentials
   - Define your board review approval thresholds
4. Rename agents to match your brand (Light/Echo/Lore/Spark/Orbit are BDS-specific)
5. Run a test pipeline: CEO triggers Lore research → Lore delivers to Echo → Echo drafts outreach → Board reviews

---

## What to customise

- **Company name and description** — update `company.name` and `company.description`
- **Agent names** — rename to fit your brand
- **Email provider** — swap Hostinger for your provider under `conventions.email`
- **Budget rules** — update `conventions.budget` threshold
- **ICP criteria** — embed in Lore's and Echo's `AGENTS.md` files

---

## Notes

- The 5-role structure works well for solo founders. Add agents as the team scales.
- Start simple: get Lore and Echo working together first, then add Spark and Orbit.
- Agents never send email directly — all outreach is saved to Drafts for human review.
