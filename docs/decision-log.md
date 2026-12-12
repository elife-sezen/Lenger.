# Lenger — Decision Log

How the requirements evolved from the first draft (v1) to the current version (v14). The full document with revision marks is in [archive/](archive/).

## Requirements review (v1 → v2)

A BA review of my own v1 document found logic gaps that the Base44 prototype screens hid.

| # | Gap in v1 | Decision |
|---|---|---|
| 1 | "Monthly total" meant different things: the prototype home showed 4,991.67 TL, the monthly plan 4,925.00 TL for the same month | Two defined measures: **Due this month** (pot, limit, alerts) and **Monthly equivalent** (reports) |
| 2 | Yearly subscriptions were split ÷ 12 and never counted toward the limit, even in the month they were charged | Yearly and custom periods count at full amount in their payment month |
| 3 | "Every 30 days" billing drifted the date (3 June → 2 July) | Same day each month; last day if the month is shorter |
| 4 | Changing a price would rewrite history | Dated, versioned subscription records with "effective from" |
| 5 | Deleting and ending were the same action | Deactivate (with reason and date) vs delete (mistaken entries only) |
| 6 | Mixed currencies were summed | Phase 1 excludes non-default currencies from totals with a visible note; conversion in Phase 2 |
| 7 | No way to know whether a past payment happened | No "Paid" mark in Phase 1; history shows Past / Planned |
| 8 | Card names were free text, inconsistent across screens | Managed card list; rename updates every subscription |
| 9 | Missing category, auth rules, onboarding, account deletion | Category field (12), auth security rules, onboarding, KVKK/GDPR deletion |

## Design-phase decisions (v3 → v14)

| Version | Change |
|---|---|
| v3 | Acceptance table extended to 4 columns (scenario, behaviour, Figma screen, EN message); general error/warning rule; summary error "Fix {n} fields…" |
| v4 | History status labels: Planned, Past, Price change, Inactive, No data |
| v5 | Settings: managed card list, delete-card-in-use sheet, delete account with **password confirmation**, autosave |
| v6 | Notifications screen: swipe left to delete, Clear all, Undo instead of confirmation, empty state, notification texts |
| v7 | Notification grouping (Today / This week) and timestamps **removed** — the send time is engine-only |
| v8 | Quick Review rules and deactivate sheet texts |
| v9 | Onboarding reduced to **3 steps**, shown only after first registration; limit and first subscription moved to the empty home (pot at 0%, €0.00) |
| v10 | Whole UI in **English**, amounts in **€**; Home states and pot animation (sway; tip over and pour above 100%); Subscriptions and Statistics UI |
| v11 | Auth texts and rules; "Create account" disabled until valid; verify-email screen |
| v12 | "Open email app" **removed** — no reliable way in a PWA; no inbox guessing from the email domain |
| v13 | All document images replaced with Figma screens |
| v14 | Full English translation of the requirements document |

## Rejected or replaced ideas

- **Overflow drips and puddle** (static illustration) → replaced by the pot tipping over and pouring; the static version looked stiff.
- **Two visual styles** for the dashboard → one dark theme with the illustrated pot.
- **Delete confirmation for notifications** → Undo snackbar instead.
- **5-step onboarding** → 3 steps; fewer questions before the first value.
