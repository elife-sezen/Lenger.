# Lenger — Business Rules

These rules apply to every screen, report, notification and export.

## 1. Core concepts

| Term | Definition | Used by |
|---|---|---|
| **Due this month** | Sum of the **actual amounts** of active subscriptions whose payment date falls in the selected calendar month. Yearly and custom-period subscriptions count **only in their payment month, at full amount** | Pot, Monthly limit, budget alerts, Monthly plan report |
| **Monthly equivalent** | Every active subscription converted to a monthly cost: monthly × 1, yearly ÷ 12, every N months ÷ N | Tag split, Category, Payment method, Cost trend, Savings, Quick Review |
| **Monthly limit** | Optional amount + currency set by the user in Settings › Budget | Pot, budget alerts |
| **Pot fill rate** | Due this month ÷ Monthly limit | Home |

**Example** (sample data used in the designs): monthly equivalent **€98.94**; December *Due this month* **€93.94**; limit **€150**.
A €120/year subscription appears as €10/month in reports, and as €120 in *Due this month* only in its payment month.

## 2. Pot states and alerts

| State | Fill rate | Alert |
|---|---|---|
| Comfortable | 0–69% | — |
| Approaching | 70–94% | "Approaching your limit" at 70% |
| Critical | 95–100% | "Approaching your limit" at 95% |
| Overflowing | > 100% | "You've gone over your limit" |

At most **one alert per threshold per month**. No limit set → no alerts, empty pot.

## 3. Billing schedule

- **Monthly:** same day every month. If the month is shorter, the last day is used (31 Jan → 28/29 Feb → 31 Mar). *The original "every 30 days" rule was removed because it drifted the billing day.*
- **Yearly:** 12 months from the first payment date.
- **Custom:** every N months, N = 2–11 (1 = Monthly, 12 = Yearly).
- **Past first payment date:** the next payment date is calculated automatically.
- **Start date** (optional) cannot be after the first payment; it backfills history and the cost trend.
- The real charge date may differ by 1–2 days depending on the provider (stated on the Info screen).

## 4. Versioning and history

- A subscription is stored as **dated versions**: amount, currency, card, tag, period, effective-from date.
- Changing amount, currency, card or tag asks "Effective from" (default: next payment date). Periods before that date keep their old values — **past prices are never rewritten**.
- The payment schedule, History report and all other reports are calculated from these versions.
- History shows each period as Planned, Past, Price change, Inactive or No data (see [requirements §11](requirements.md#11-statistics-reports)).
- Months between the start date and the first period with an amount are **No data**; months before the start date are not shown.

## 5. Lifecycle

| Action | Rule |
|---|---|
| **Deactivate** | Optional reason (Too expensive / Not using it / Found an alternative / Taking a break / Other) and "Inactive from" date (default today, past allowed). No planned payments after that date. History is kept |
| **Inactive effects** | Excluded from pot, totals, upcoming payments, default Active list and all cost reports. Counted in the Active/Inactive chart total. Shown in History as INACTIVE with the reason |
| **Reactivate** | New next payment date and amount; the schedule continues from there. The inactive period stays in History |
| **Delete** | Only for records entered by mistake, with confirmation; removes the record from all reports. Ended subscriptions are deactivated, never deleted |
| **Provider** | Lenger never cancels anything at the provider; the deactivate sheet says so |

## 6. Payments and verification

- Lenger processes and verifies **no payments**. Amounts are user-declared tracked costs.
- Phase 1 has **no "Mark as paid"**; past periods show as PAST, future as PLANNED. *(Phase 2 may add "Mark as paid".)*

## 7. Currency

- Each subscription keeps its own currency.
- **Phase 1:** no conversion. Non-default currencies appear in lists in their own currency but are **excluded** from the pot, limit and totals. The form warns on save and Home shows "{n} subscriptions aren't in {default} and aren't included in the total."
- **Phase 2:** an exchange-rate API converts to the default currency.
- Decimal separator follows the selected language.

## 8. Ratings and savings

- Usage rating is optional, 1–5 stars, self-declared. 2 stars means "rarely used", not "never used".
- **Savings report** = active subscriptions rated 1–2 stars, at monthly equivalent, shown per month and per year. Unrated subscriptions are excluded.
- 1–2 star subscriptions get a "Rarely used" label and a low-usage nudge 3 days before renewal.

## 9. Tags

- **Personal:** subscriptions the user uses, including family plans they pay for.
- **Family:** subscriptions the user pays for others but doesn't use (e.g. a parent's phone plan).

## 10. Notifications

- Sent at 09:00 local time; the time is never shown in the app.
- Payment reminder 1 / 3 / 7 days before (default 3).
- For yearly and custom periods, the renewal notification replaces the payment notification — never two notifications for one charge.
- Monthly review on the 24th; low-usage nudge 3 days before renewal (1–2 stars).
- Deleted by swipe or Clear all; removed automatically after 90 days.

## 11. Cards

- Card names are user-chosen labels (e.g. "QNB Bonus"), **never card numbers**.
- Renaming a card updates every subscription using it. Deleting a card in use empties the card field on those subscriptions after confirmation.

## 12. Data model (logical)

```text
User ──< Subscription ──< SubscriptionVersion
  │           │                (amount, currency, cardId, tag, period,
  │           │                 periodMonths, effectiveFrom)
  │           ├─ name, categoryId, firstPaymentDate, startDate?,
  │           │  rating?, paymentMethod, reminderDays, status,
  │           │  inactiveFrom?, inactiveReason?
  │           └──< PaymentPeriod (derived: date, amount, status label)
  ├──< Card (label)
  ├──< Notification (type, subscriptionId?, readAt?, createdAt)
  └── Settings (defaultCurrency, favouriteCurrencies[≤5], monthlyLimit?,
                limitCurrency, language, theme, notification toggles)
```

PaymentPeriod is derived from versions and the billing schedule; it is not edited directly in Phase 1.
