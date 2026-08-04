# Product Strategy — Ember
### The CRM That Tells You Which Deals Are Dying

---

## 1. Product Name
**Ember**

*Pipeline, but honest.*

---

## 2. Brand Personality
Warm, direct, slightly informal — like a sharp co-founder who won't let you sugarcoat a dying deal. Not corporate, not "enterprise software" energy. Think Linear or Cron's tone applied to sales: minimal, confident, a little cheeky in the copy, never bloated.

---

## 3. Target Customer
Solo founders, small B2B sales teams (2–8 people), and agency/consulting owners who sell relationship-driven deals — not high-volume transactional sales. People who *used* to track pipeline in a spreadsheet or Notion and are graduating to a real tool, but find HubSpot/Zoho overwhelming for their size.

---

## 4. Customer Pain Points
- Deals quietly go cold and nobody notices until it's too late to save them.
- Existing CRMs show *stage* (e.g. "Proposal Sent") but not *momentum* — a deal can sit in "Proposal Sent" for 45 silent days and look identical to one that's 2 days old.
- Big CRMs require admin overhead (fields, automations, workflows) small teams don't have time to configure.
- Founders "manage pipeline" mentally instead of visually, and lose deals to neglect, not competition.

---

## 5. Value Proposition
Ember doesn't just store your deals — it tells you which ones are **dying of silence** and nudges you to save them before they're gone, with zero setup.

---

## 6. One-Line Positioning
**The CRM that measures momentum, not just stages.**

---

## 7. Tagline
**"Don't let your pipeline go cold."**

---

## 8. Visual Style
Clean, minimal, dashboard-first — generous whitespace, soft rounded cards, one expressive visual metaphor (temperature/flame) doing all the emotional work instead of clutter. Feels like a modern indie SaaS tool (Linear/Notion/Arc-adjacent), not enterprise software. Micro-animations only where they add meaning (a card gently "cooling" in color as it ages).

---

## 9. Primary Colors

| Color | Hex | Usage |
|---|---|---|
| Ember Orange | `#FF5A1F` | Hot / active deals |
| Charcoal Ink | `#1A1A1D` | Text, structure |
| Cool Slate Blue | `#4C6484` | Cold / at-risk deals |
| Warm Cream | `#FFF8F0` | Background canvas |

Accent gradient (orange → blue) used **only** for temperature indicators, nowhere else — keeps it meaningful, not decorative.

---

## 10. Typography Suggestions
- **Headings:** Satoshi or General Sans (modern, geometric, startup-native)
- **Body / UI:** Inter or IBM Plex Sans (clean, highly legible at small sizes)
- **Numerals / data** (deal values, day counts): tabular/monospace-adjacent style for scannability (e.g. Inter Tight)

---

## 11. Product Philosophy
Most CRMs are built to *record* sales activity. Ember is built to *protect* it.

The core belief: the biggest threat to a small sales team isn't a bad pitch — it's silence. A CRM's job isn't to be a database; it's to be an early-warning system.

Ember optimizes for one question every founder actually asks each morning:
> **"What's about to die if I don't act today?"**

---

## 12. What Makes Ember Different from HubSpot or Zoho

| | HubSpot / Zoho | Ember |
|---|---|---|
| Core unit | Deal *stage* | Deal *momentum* |
| Setup | Pipelines, fields, automations to configure | Works out of the box, zero config |
| Alerts | Manual reminders you have to set | Automatic — the system watches silence for you |
| Audience | Sales orgs with admins | Solo founders / 2–8 person teams |
| Feeling | Enterprise software | A tool that has your back |

HubSpot and Zoho answer *"where is this deal in my process?"* Ember answers **"is this deal alive?"** — a question those tools never actually ask.

---

## 13. The One Unique Feature (Main Selling Point)

### 🔥 Deal Temperature

Every deal in Ember has a live "temperature" — not a manual field, but an automatically calculated score based on days since last contact and interaction recency:

- 🔴 **Hot** — contacted in last 3 days
- 🟠 **Warm** — 4–10 days
- 🔵 **Cooling** — 11–20 days (deal card visibly shifts color)
- ⚪ **Cold** — 21+ days (deal is flagged with a **"Reheat this deal?"** prompt)

Deals are visually sorted by temperature, not just stage — so the moment a user opens their pipeline, their eye goes straight to what's dying, not what's furthest along.

One click on **"Reheat"** opens a pre-drafted follow-up and logs the touchpoint, instantly restoring the deal's temperature.

This single mechanic is what a demo, a judge, or a user *remembers* — it turns a CRM from a filing cabinet into a triage system.

---

## 14. Short Product Summary
**Ember** is a lightweight CRM for small B2B teams and founders who sell through relationships, not volume. Instead of just tracking deal stages, Ember automatically calculates each deal's **temperature** based on how recently it's been touched — visually flagging deals that are going cold before they're lost, and letting users "reheat" them in one click. No setup, no admin, no bloated features — just the one thing that actually kills small-team sales: silence.

---

## Appendix: Why This Is Buildable in 2 Hours (Lovable / Bolt / Replit)

The entire differentiator is one computed field driving conditional UI:

```
days_since_last_contact → temperature_status → card color + sort order
```

**MVP scope:**
1. Pipeline table/board view (deals with name, value, stage, last_contact_date)
2. Computed `temperature` field (Hot / Warm / Cooling / Cold) based on `last_contact_date`
3. Conditional color styling on deal cards driven by temperature
4. Sort/filter pipeline by temperature (not just by stage)
5. "Reheat" button → pre-filled follow-up modal → updates `last_contact_date` → recalculates temperature live

No complex integrations, no multi-user permissions, no automations engine required for the demo. This is a real, demoable workflow — not a feature list — and it's the single thing a judge will remember after seeing a dozen generic CRM clones.
