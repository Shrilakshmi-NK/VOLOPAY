# Product Design — Ember
### Detailed Screen-by-Screen Spec (1-Hour Build Scope)

*Companion to Product_Strategy.md. This document defines exactly what to build — no more, no less.*

---

## Design Principle Before We Start

Everything in this spec exists to serve **one workflow: Deal Temperature.** If a field, screen, or button doesn't feed that workflow or help a rep act on it, it's cut. That's the product judgment call — small teams don't need 40 fields, they need 8 that matter.

---

## Dashboard

The dashboard is not a vanity summary — it's a **triage screen**. A rep should open it and know exactly what to do in the next 10 minutes.

**What appears, top to bottom:**

1. **Header bar**
   - "Good morning, [Name]" + today's date
   - One live stat: *"3 deals need attention today"* (count of Cooling + Cold deals) — this is the emotional hook of the whole product, so it sits front and center, not buried in a chart.

2. **Temperature Overview Strip** (4 compact stat cards, not charts)
   - 🔴 Hot — count + total value
   - 🟠 Warm — count + total value
   - 🔵 Cooling — count + total value
   - ⚪ Cold — count + total value
   Each card is clickable and filters the Lead List below.

3. **"Needs Attention" panel** (the hero section)
   - A short list (max 5) of the coldest deals, sorted by days-since-contact descending.
   - Each row: Lead name, company, days silent, deal value, one **"Reheat"** button.
   - This panel alone should sell the product in a 30-second demo.

4. **Pipeline value summary**
   - One line: total open pipeline value + number of active deals. Nothing more — no charts, no graphs. Charts are a feature-count trap; a founder wants a number, not a dashboard to interpret.

**Explicitly excluded:** revenue forecasting graphs, activity feeds, leaderboards, team performance charts. None of these help a solo founder or 3-person team act today — they're HubSpot bloat.

---

## Lead List

The working view. Should feel like a clean table, not a kanban wall of boxes — tables scan faster for small pipelines.

### Columns
| Column | Notes |
|---|---|
| Temperature (dot/icon) | 🔴🟠🔵⚪ — leftmost, always visible, it's the product's identity |
| Lead Name | Primary, bold |
| Company | Secondary text under name (compact row) |
| Status | Stage pill (see Lead Status section) |
| Priority | Icon or colored pill (see Priority Levels) |
| Deal Value | Right-aligned, currency formatted |
| Last Contact | Relative time — "3 days ago" |
| Tags | Small chips, max 2 shown + "+1" overflow |

### Sorting
Default sort: **Temperature (coldest first)** — this is the opinionated default that makes the product feel smart out of the box. No other CRM defaults to this.

Other sort options (dropdown, top-right of table):
- Last Contact (oldest → newest)
- Deal Value (high → low)
- Date Added (newest first)
- Priority (high → low)

### Filtering
Simple filter chips above the table (not a filter builder — too heavy for 1-hour scope):
- Temperature: Hot / Warm / Cooling / Cold
- Status: filter by stage
- Priority: High / Medium / Low
- Tags: multi-select from existing tags

Filters are additive (AND logic) and shown as removable chips once applied.

### Search
Single search bar, top of the list. Searches **Lead Name + Company** only (not notes — keep it fast and simple). Live-filters as you type, no separate "search" button.

---

## Add Lead Form

Kept intentionally short — every field must justify its existence for a 1-hour build and a founder who sells relationship-driven deals.

**Fields:**
1. **Lead Name** (text, required)
2. **Company** (text, optional)
3. **Email** (text, optional)
4. **Phone** (text, optional)
5. **Deal Value** (number, currency, optional — defaults to $0)
6. **Status** (dropdown, defaults to "New")
7. **Priority** (dropdown, defaults to "Medium")
8. **Tags** (multi-select, optional)
9. **Notes** (textarea, optional — first note becomes the deal's origin story)

**Deliberately excluded:** lead source dropdowns, custom fields, industry/vertical fields, assigned-owner field (single-user MVP), address fields. These are HubSpot-style admin overhead the strategy explicitly rejects.

**On submit:**
- `last_contact_date` is auto-set to "today" (the lead was just added — that counts as contact).
- Temperature is auto-calculated immediately → new leads always start **🔴 Hot**.

---

## Lead Detail Page

Single-column, scannable, no tabs (tabs are a complexity trap for an MVP).

**What's visible, top to bottom:**

1. **Header row**
   - Lead name (large) + Company (subtext)
   - Temperature badge, large and colored — the emotional focal point of the page
   - Priority pill
   - Status pill (editable inline — click to change stage)

2. **Quick facts row** (horizontal, 4 items)
   - Deal Value
   - Last Contact ("5 days ago")
   - Days in current stage
   - Tags (chips)

3. **The Reheat / Log Activity block** (the core interaction)
   - A single button: **"Log Contact"** — one click, no form, sets `last_contact_date` = today, instantly recalculates temperature, shows a small confirmation ("🔥 Reheated — back to Hot").
   - Optional: a text field appears after clicking, to log *what* the contact was (call, email, meeting) — but logging works even if skipped, so it's never a blocker.

4. **Notes timeline**
   - Reverse-chronological list of notes/activity logs.
   - Add-note box pinned at the top of this section.

5. **Contact info block** (small, bottom of page)
   - Email, phone — click-to-copy, nothing fancier.

**Explicitly excluded:** file attachments, email sync, calendar integration, task assignment, custom activity types. None fit a 1-hour build and none serve the core workflow.

---

## Lead Status

Five stages, linear and simple — no branching pipelines, no per-team customization (that's Zoho-style config overhead this product deliberately avoids).

| Stage | Meaning |
|---|---|
| **New** | Just added, not yet worked |
| **Contacted** | First outreach made |
| **In Conversation** | Active back-and-forth, deal is live |
| **Proposal Sent** | Terms/pricing sent, awaiting decision |
| **Won** / **Lost** | Closed — deal exits active pipeline |

**Design logic:** Status changes are manual (rep-controlled) because *stage* reflects sales process, which only a human can judge. **Temperature is automatic** because *momentum* is a time-based fact the system can measure better than a human remembers to check. This split is the product's core intelligence: humans own judgment, the system owns vigilance.

---

## Priority Levels

Three levels, manually set by the rep — kept simple and human-controlled, not another auto-calculated score (Temperature already owns "urgency"; Priority owns "importance," and conflating the two would confuse the product's one big idea).

| Priority | Meaning | Suggested use |
|---|---|---|
| 🔺 High | High deal value or strategic account | Rep flags manually |
| ➖ Medium | Standard deal (default) | Auto-default on creation |
| 🔻 Low | Small/opportunistic deal | Rep flags manually |

**Logic:** Priority is deliberately *not* automated in v1. Automating it (e.g., by deal value) would overreach — a $500 deal with a dream client might matter more than a $5,000 transactional one, and only the rep knows that. This restraint is itself a product decision worth stating in the demo: *"We automate what the system can know. We leave what only a human can know to the human."*

---

## Tags

A small, curated starter set — not an open-ended tagging free-for-all, which gets messy fast in small teams.

**Default tags provided:**
- `Referral`
- `Inbound`
- `Cold Outreach`
- `High Touch`
- `Price Sensitive`
- `Decision Maker Engaged`

Users can add custom tags, but the product ships opinionated defaults so the demo never shows an empty, cold tag system. Tags are for filtering/segmenting only — they don't drive any logic (keeps scope tight).

---

## CRM Logic — The One Workflow: Deal Temperature

This is the product. Everything above exists to display and feed this one mechanic.

### Inputs
- `last_contact_date` (timestamp — set on lead creation, and updated every time a rep clicks "Log Contact")
- Current date/time (system clock)
- Derived value: `days_since_contact = today − last_contact_date`

### Rules
```
if days_since_contact <= 3   → Temperature = HOT      (🔴)
if days_since_contact <= 10  → Temperature = WARM      (🟠)
if days_since_contact <= 20  → Temperature = COOLING   (🔵)
if days_since_contact > 20   → Temperature = COLD      (⚪)
```
- Recalculated live on every page load / list render (no cron job needed for MVP — pure function of current date).
- Closed deals (**Won**/**Lost**) are excluded from temperature entirely — dead/closed deals don't need triage.

### Outputs
- A `temperature` label + color attached to every open lead
- Default sort order across the app: coldest-first
- Dashboard's "Needs Attention" panel: auto-populated from Cooling + Cold leads
- Dashboard header stat: live count of "deals needing attention today"

### UI Behavior
- Temperature shows as a colored dot/icon on every row, plus a full colored badge on the Lead Detail page.
- Deal cards/rows for Cooling and Cold leads get a **subtle background tint** (light blue-gray) so they visually recede/warn without shouting — restraint over alarmism.
- Clicking **"Log Contact"** on a Lead Detail page:
  1. Updates `last_contact_date` to now
  2. Temperature recalculates instantly (client-side, no page reload)
  3. Badge animates color transition (e.g., blue → orange) — one small, meaningful animation, not decoration for its own sake
  4. Toast confirmation: *"🔥 Reheated — this deal is Hot again."*
- On the Lead List, temperature dot updates live if filtered/sorted by temperature.

### Why Users Love It
- It answers the one question every small-team seller actually has each morning — *"what am I about to lose?"* — without them having to build a report or remember to check.
- It requires **zero configuration.** No workflow builder, no rules to set up. It works the moment a lead is added.
- It turns a passive database into an active nudge — the CRM works *for* the rep instead of the rep working *for* the CRM.
- The "Reheat" interaction is satisfying and fast — one click, instant visual feedback, dopamine-positive. It rewards the exact behavior (following up) that the product wants to encourage.
- It's the single feature a judge, investor, or user remembers after the demo — because it's not a setting, it's a *feeling* the product gives you: relief that nothing is silently dying in your pipeline.

---

## Visual Design — How Every Screen Should Look

**Overall direction:** Linear/Notion/Stripe-level restraint. Generous whitespace, soft shadows, rounded corners (8–12px), no gradients except the temperature system itself. One font family, one accent color used sparingly, and color used *only* to carry meaning (temperature), never decoration.

### Dashboard
- Warm cream background (`#FFF8F0`)
- Stat cards: white cards, soft shadow, rounded corners, large numerals in Inter Tight
- "Needs Attention" panel: slightly elevated card with a warm-to-cool gradient accent bar on its left edge, signaling urgency visually before you even read it
- Generous vertical spacing — this page should feel calm, not busy, despite showing urgency

### Lead List
- Clean white table on cream background
- Row height comfortable (not cramped) — approx 56px, enough to breathe
- Temperature dot: 8px colored circle, left-aligned, first column
- Hover state: subtle row elevation/shadow, no color change (avoid competing with temperature color meaning)
- Status/Priority as small pill badges — Charcoal Ink text on light tinted backgrounds matching their semantic color family

### Add Lead Form
- Single-column modal or slide-over panel (not a full page navigation — keeps flow fast)
- Fields stacked vertically, clear labels above inputs, generous padding
- Primary CTA button in Ember Orange, full width or right-aligned bottom bar
- Minimal — no sectioning/accordions needed for 9 fields

### Lead Detail Page
- Centered single column, max-width ~720px (like a Notion doc) — prevents sprawling enterprise-CRM layouts
- Temperature badge large and impossible to miss at the top — it's the emotional anchor of the page
- "Log Contact" button styled as the clear primary action — Ember Orange, prominent, slightly larger than secondary buttons
- Notes/timeline styled like a simple chat/activity log — timestamp in muted gray, content in Charcoal Ink, newest at top

### Global
- Typography: Satoshi/General Sans for headings, Inter for body and UI text, Inter Tight for numbers
- Color use is disciplined: Ember Orange reserved for primary actions and Hot temperature; Slate Blue reserved for Cold temperature and nothing else — this discipline is what makes the temperature system feel meaningful rather than decorative
- Motion: minimal, purposeful — only the temperature color transition on "Reheat" animates; everything else is static and calm

---

## Build Priority (If Time Runs Short)

If the 1-hour build needs to cut scope further, cut in this order — **never touch the temperature logic**:

1. Cut Tags first (nice-to-have, not core)
2. Cut the Notes timeline styling (plain list is fine)
3. Cut Priority levels (default everything to Medium)
4. Never cut: Temperature calculation, Reheat button, Needs Attention panel, default coldest-first sort

These four are the entire product. Everything else is presentation.
