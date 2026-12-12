# "Lenger." : All your subs in one pot

![Lenger pot states](design/components/pot-states.png)

**Lenger** is a subscription tracker that shows how full your monthly budget "pot" is, without connecting to any bank, card or payment system. You log your subscriptions once; Lenger turns them into a payment calendar, reminders and reports that show where the money goes and which subscriptions are worth cancelling.

The name comes from *leğen*, the Turkish washbasin: a monthly budget that fills up, and can overflow.

> **Portfolio project.** This repository holds the product and business analysis work for Lenger: problem framing, requirements, business rules, acceptance criteria, UI copy and the full UI design. There is no production code yet; Phase 1 is planned as a PWA.

| | |
|---|---|
| **My role** | Product owner & business analyst ; problem framing, requirements (FR/NFR, business rules, acceptance criteria), UX direction, prototyping |
| **Status** | Requirements complete ; 38 screens and states designed in Figma ; first no-code prototype on Base44 |
| **Platform** | Phase 1: PWA (installable web app). Native apps are a later decision |
| **Tools** | Figma (UI + motion), Base44 (prototype), Word (requirements), AI image tools (visual identity, icon set) |
| **Language / currency** | English UI, euro amounts; 6 languages in scope |

---

## The problem

Subscriptions are small, automatic and spread across many cards, so people lose track of what they pay for and when.

- **No single view** ; payments sit on different cards, bank accounts and wallets.
- **Annual renewals surprise people** ; forgotten for eleven months, then they break one month's budget.
- **Paying for what you no longer use** ; usage drops quietly, the subscription keeps renewing.
- **Paying for others** ; parents' phone plans and family bills blur what your own lifestyle costs.
- **Existing tools ask for too much** ; bank-linked finance apps want account access; many people only want their subscriptions.

Lenger is deliberately narrow: **no bank connection, no payments** , only a clear, user-declared picture of recurring costs, a monthly limit (the pot) and nudges to review low-value subscriptions.

## How it works

| Home & the pot | Subscriptions | Statistics | Quick review |
|---|---|---|---|
| ![Home](design/screens/home-approaching.png) | ![Subscriptions](design/screens/subscriptions.png) | ![Savings](design/screens/stats-savings.png) | ![Quick review](design/screens/quick-review.png) |

1. **Set up once** ; pick language and currency, allow notifications, add subscriptions (name, amount, billing period, first payment date, card, tag, usage rating).
2. **Watch the pot** ; *Due this month ÷ Monthly limit* fills the pot: Comfortable (0–69%), Approaching (70–94%), Critical (95–100%), Overflowing (100%+). The pot sways each time Home opens; above 100% it tips over and pours.
3. **Get reminded** ; 1, 3 or 7 days before each charge, at 09:00 local time, plus budget alerts at 70% / 95% / 100%.
4. **Review monthly** ; on the 24th, a Quick Review lists low-rated subscriptions first; deactivate the ones you don't need.

## Key design decisions

| Decision | Why |
|---|---|
| Two defined measures: **Due this month** (real charges in a calendar month → pot, limit, alerts) and **Monthly equivalent** (yearly ÷ 12, every N months ÷ N → reports) | In v1, "monthly total" meant three different things across screens and yearly charges never counted toward the limit |
| Monthly items bill on the **same day each month** (last day if the month is shorter) | The original 30-day rule drifted the billing day every month |
| Subscriptions stored as **dated versions** | Price, card and tag history must show what was true at the time |
| Ended subscriptions are **deactivated, never deleted**; only mistaken entries can be deleted | Keeps reports honest while allowing corrections |
| Non-default currencies **shown but excluded from totals** in Phase 1 | Mixing currencies without a rates API would give a wrong total |
| No **"Paid"** mark in Phase 1 - history shows Past / Planned | Lenger cannot verify payments, so it doesn't claim them |

Full list: [docs/business-rules.md](docs/business-rules.md) · history of changes: [docs/decision-log.md](docs/decision-log.md)

## Repository map

| Document | What's inside |
|---|---|
| [docs/case-study.md](docs/case-study.md) | Portfolio case study: problem, persona, solution, learnings |
| [docs/requirements.md](docs/requirements.md) | Functional requirements, screen by screen (13 screens) |
| [docs/non-functional-requirements.md](docs/non-functional-requirements.md) | Privacy, data, security, compliance, localisation, accessibility |
| [docs/business-rules.md](docs/business-rules.md) | Core concepts, billing, versioning, lifecycle, currency, data model |
| [docs/acceptance-criteria.md](docs/acceptance-criteria.md) | Testable scenarios with expected behaviour, Figma screen and exact message |
| [docs/ui-copy.md](docs/ui-copy.md) | Every English UI string: titles, errors, warnings, notifications |
| [docs/user-flow.md](docs/user-flow.md) | User flow and screen map (Mermaid diagrams) |
| [docs/business-model.md](docs/business-model.md) | Target user, freemium model, first 100 users, validation plan |
| [docs/decision-log.md](docs/decision-log.md) | What changed from v1 to v14 and why |
| [design/](design/README.md) | All 38 Figma screens and states, plus components |
| [docs/archive/](docs/archive/) | The full requirements document (v14, English, with revision marks) |

## Scope

- **Phase 1 (MVP):** manual tracking, pot and limit, reminders, 8 reports, Quick Review, CSV export, email/Google sign-in.
- **Phase 2:** currency conversion via exchange-rate API, PDF export, free-trial tracking, "Mark as paid".
- **Later:** native apps, decided after the beta based on how PWA reminders perform.

## What I learned

- **Define every number once.** A prototype can look finished while its numbers disagree.
- **Dates are business rules.** A harmless-looking 30-day shortcut moved billing days every month.
- **History needs a model.** Showing a past price correctly required versioned records.
- **Say what you can't know.** Without bank access, Lenger shows payments as planned, not paid.

## Next steps

- [x] Requirements v2 with business rules and acceptance criteria
- [x] Design every screen and state in Figma, including the pot animation
- [ ] 10–15 problem interviews and 5 usability sessions
- [ ] Private beta for the first 100 users
- [ ] Build the Phase 1 PWA

---

*Lenger. is a personal portfolio project by Elife Sezen Kuşoğlu. All amounts in the designs are sample data.*
