# Lenger — Portfolio Case Study

**Elife Sezen Kuşoğlu** · Product owner & business analyst · 2026

![Lenger home states](../design/components/home-states.png)

## Overview

Lenger is a subscription tracker that shows how full your monthly budget "pot" is, without connecting to any bank or payment system. Users log their subscriptions once; Lenger turns them into a payment calendar, reminders and reports that show where money goes and which subscriptions are worth cancelling.

| | |
|---|---|
| **Name** | From *leğen*, the Turkish washbasin — a monthly budget that fills and can overflow. Tagline: "All your subs in one pot." |
| **My role** | Problem framing, requirements (FR/NFR, business rules, acceptance criteria), UX direction, prototyping |
| **Status** | Requirements complete; 38 screens and states designed in Figma; first prototype on Base44 |
| **Tools** | Figma (UI and motion), Base44 (no-code prototype), AI image tools (identity and icons), Word |
| **Scope** | Phase 1: manual tracking, reminders, reports, CSV. Phase 2: currency API, PDF, free-trial tracking |
| **Platform** | Phase 1 PWA; native apps decided after the beta |

## Problem

Subscriptions are small, automatic and spread across many cards, so people lose track of what they pay for and when.

- **No single view** of payments spread across cards, accounts and wallets.
- **Annual renewals surprise people** — forgotten for eleven months, then one month's budget breaks.
- **Paying for what you no longer use** — usage drops, renewals continue.
- **Paying for others** blurs what your own lifestyle costs.
- **Existing tools ask for too much** — bank-linked apps want account access.

Lenger's answer is deliberately narrow: no bank connection, no payments — a clear, user-declared picture of recurring costs, a monthly limit and nudges to review low-value subscriptions.

## Persona

A design hypothesis built from the problem and early feedback, not yet from structured research (see the [validation plan](business-model.md#validation-plan)).

| | |
|---|---|
| **Who** | Deniz, 34, office professional; pays with 3 cards and 1 digital wallet |
| **Subscriptions** | 8–12: streaming, music, cloud, gym, a fitness app, a phone line she pays for her parents |
| **Goal** | Stay under a monthly limit and know what is due before it is charged |
| **Frustrations** | Forgotten annual renewals; not knowing which card a service is on; paying for apps she rarely opens |
| **Constraints** | Won't connect her bank to a third-party app; wants setup in minutes |
| **Success** | Opens the app weekly, gets a reminder before each charge, cancels one unused subscription per quarter |

A secondary persona, the **family payer**, drove the Personal / Family tag and the tag cost report.

## Requirements

- **20 functional requirements** across 13 screens → [requirements.md](requirements.md)
- **11 non-functional requirements** (privacy, security, compliance, localisation) → [non-functional-requirements.md](non-functional-requirements.md)
- **49 acceptance criteria**, each tied to a Figma screen and an exact English message → [acceptance-criteria.md](acceptance-criteria.md)
- Every UI string in one place → [ui-copy.md](ui-copy.md)

## The key analysis: define every number once

Reviewing v1 as I would review a client's document found that the budget figure meant different things on different screens — the prototype dashboard showed 4,991.67 TL while the monthly plan showed 4,925.00 TL for the same month. Yearly subscriptions never counted toward the limit, and a "30-day" billing rule moved the billing day every month.

The fix changed the data model, not just the copy:

- **Due this month** (real charges in the calendar month) drives the pot and alerts; **Monthly equivalent** (yearly ÷ 12) drives reports.
- Billing on the **same day each month**.
- **Versioned subscription records** with an effective date, so history shows what was true at the time.
- **Deactivate vs delete** — ended subscriptions stay in history.
- Foreign currencies **shown but excluded** from totals until conversion exists.
- **No "Paid" claim** — Lenger cannot verify payments.

Full rules → [business-rules.md](business-rules.md) · how they evolved → [decision-log.md](decision-log.md)

## User flow

Setup happens once; then three triggers bring the user back — a reminder before each charge, a budget alert, and the monthly review that ends with keeping or deactivating each subscription. Diagrams → [user-flow.md](user-flow.md)

## UI design (Figma)

38 screens and states in a dark theme, English interface, euro amounts. All reports use the same data, so the monthly equivalent is €98.94 everywhere.

**Home and the pot** — four states; the pot sways when Home opens, and above 100% it tips over and pours.

![Pot states](../design/components/pot-states.png)

**Subscriptions and the form** — each subscription once, under the month of its next payment. Errors block saving (red); warnings such as a duplicate name allow it (amber).

![Subscriptions and form](../design/components/overview-subscriptions-form.png)

**Statistics** — active/inactive and tag splits on top, six report tabs below. History labels each period Planned, Past, Price change, Inactive or No data.

![Statistics](../design/components/overview-statistics.png)

**Settings, notifications, quick review, onboarding, authentication**

| Settings | Notifications | Quick review |
|---|---|---|
| ![Settings](../design/components/overview-settings.png) | ![Notifications](../design/components/overview-notifications.png) | ![Quick review](../design/components/overview-quick-review.png) |

![Onboarding](../design/components/onboarding-flow.png)
![Authentication](../design/components/overview-auth.png)

All screens → [design/](../design/README.md)

## Business model

Free launch in Turkey, low-cost Pro tier, expansion to Portugal and the EU. Details and the validation plan → [business-model.md](business-model.md)

## Learnings

- **Define every number once.** "Monthly total" meant three things until two terms were written down.
- **Dates are business rules.** The 30-day shortcut moved billing days every month.
- **History needs a model.** A correct past price required versioned records.
- **Say what you cannot know.** Without bank access, payments are planned, not paid.

## Next steps

- [x] Design every screen in Figma, including the pot animation
- [ ] 10–15 problem interviews and 5 usability sessions
- [ ] Private beta for the first 100 users
- [ ] Decide on native apps after the beta, based on PWA reminder performance
