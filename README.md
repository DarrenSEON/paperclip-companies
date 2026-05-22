# Paperclip Company Templates

Real-world Paperclip AI agent structures for solo founders and small teams.

Each template defines a complete company setup: roles, outcomes, handoff rules, and conventions — ready to import into your own Paperclip instance.

---

## Templates

### [BrightDawn Solutions](./brightdawn-solutions/)

A 5-agent structure for a solo-founder consulting company.

**Agents:**
- **Light** (CEO) — strategy, pipeline orchestration, board communication
- **Echo** (CMO) — outreach, LinkedIn content, lead qualification
- **Lore** (Researcher) — prospect research, market analysis, sourced deliverables
- **Spark** (Engineer) — code, automation, infrastructure
- **Orbit** (PM) — project plans, status tracking, cross-agent handoffs

**Workflows included:**
- Lead pipeline (Lore → Echo → Board review)
- Content calendar (Tuesday/Thursday LinkedIn cadence)

---

## How to use a template

1. Download the `company-template.yaml` for the template you want
2. Import it into your Paperclip instance
3. Replace the company name, product context, and ICP in each agent's `AGENTS.md`
4. Configure your email provider credentials and board approval thresholds
5. Start with a single pipeline run to test the handoffs

---

## Contributing

If you've built a Paperclip agent structure that works well, open a PR. Include:
- A folder named after your company/template
- `company-template.yaml` defining your agents, workflows, and conventions
- A short `README.md` explaining what the structure is for

---

Built by [BrightDawn Solutions](https://brightdawnsolutions.com) — we help founders build data systems and AI-operated workflows.
