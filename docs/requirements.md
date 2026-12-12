# Lenger — Functional Requirements

Version 14 · English · Phase 1 scope unless marked **(Phase 2)**.
Terms such as *Due this month*, *Monthly equivalent* and *Monthly limit* are defined in [business-rules.md](business-rules.md). Exact UI strings are listed in [ui-copy.md](ui-copy.md); testable scenarios are in [acceptance-criteria.md](acceptance-criteria.md).

## Contents

1. [Product summary](#1-product-summary)
2. [Requirement overview (FR-01 – FR-20)](#2-requirement-overview)
3. [Home (Dashboard)](#3-home-dashboard)
4. [My Subscriptions](#4-my-subscriptions)
5. [Add Subscription / Subscription Detail](#5-add-subscription--subscription-detail)
6. [Subscription card, detail and lifecycle](#6-subscription-card-detail-and-lifecycle)
7. [Notifications (reminders)](#7-notifications-reminders)
8. [Notifications screen](#8-notifications-screen)
9. [Info screen](#9-info-screen)
10. [Settings](#10-settings)
11. [Statistics (Reports)](#11-statistics-reports)
12. [Quick Review](#12-quick-review)
13. [Onboarding](#13-onboarding)
14. [Authentication](#14-authentication)
15. [Design notes](#15-design-notes)

---

## 1. Product summary

- **Goal:** manage monthly, yearly and custom-period subscriptions from one place.
- **No payments:** Lenger processes no payments and connects to no POS, bank or card provider. A paid tier may be added later (see [business-model.md](business-model.md)).
- **Platform:** Phase 1 is a PWA. Push notifications depend on the platform: on iOS, web push works only when the app is added to the home screen. If a native iOS app is built later and offers Sign in with Google, it must also offer Sign in with Apple.
- **Data:** stored in the cloud per user account. No offline mode in Phase 1 — without a connection saving is blocked and form input is kept.

**Screens (13):** Home · My Subscriptions · Add Subscription / Subscription Detail · Notifications · Info · Settings · Statistics · Quick Review · Onboarding · Log in · Register · Forgot password · Password reset.

## 2. Requirement overview

Priority: **M** = must (Phase 1) · **S** = should (Phase 1) · **P2** = Phase 2.

| ID | Module | Requirement | Priority |
|---|---|---|---|
| FR-01 | Home | Show the pot fill level as *Due this month ÷ Monthly limit* in four states: Comfortable 0–69%, Approaching 70–94%, Critical 95–100%, Overflowing above 100% | M |
| FR-02 | Home | Show *Due this month* and the monthly limit under the pot; with no limit, an empty pot and a "Set monthly limit" button | M |
| FR-03 | Home | Show the next upcoming payment (name, icon, amount, days left); "+N more" when several fall on the same day | M |
| FR-04 | Subscriptions | List each subscription once under the month of its next payment; sort by Date, Rating, A–Z or Tag; filter Active / Inactive | M |
| FR-05 | Add / edit | Capture name, category, amount and currency, billing period, first payment date, optional start date, usage rating, payment method and card, reminder, tag | M |
| FR-06 | Add / edit | Suggest popular services that auto-fill name, category and icon | S |
| FR-07 | Add / edit | Ask "effective from" when amount, currency, card or tag changes; earlier periods keep their old values | M |
| FR-08 | Lifecycle | Deactivate with an optional reason and a date; reactivate with a new date and amount | M |
| FR-09 | Lifecycle | Delete only records entered by mistake, with confirmation | M |
| FR-10 | Notifications | Payment reminder 1, 3 or 7 days before (default 3) at 09:00 local time; one list, newest first, no timestamps; swipe left to delete, Clear all, removed after 90 days | M |
| FR-11 | Notifications | Monthly usage review on the 24th opening Quick Review; low-usage nudge 3 days before renewal for 1–2 star items | S |
| FR-12 | Notifications | Budget alerts at 70%, 95%, 100% (once per threshold per month); renewal notice for yearly and custom periods | M |
| FR-13 | Statistics | Active/inactive split, tag split, category split, history per subscription, monthly plan, 6/12-month cost trend, savings report, cost per payment method | M |
| FR-14 | Statistics | Export reports as CSV | M |
| FR-15 | Statistics | Export reports as PDF | P2 |
| FR-16 | Settings | Monthly limit, default currency + up to 5 favourites, card list, language, theme, notification toggles, account deletion, full CSV export | M |
| FR-17 | Auth | Email/password and Google sign-in, password reset, email verification, terms and privacy consent | M |
| FR-18 | Onboarding | One-time 3-step flow after sign-up: language & currency, notification permission, "Lenger never touches your money" | M |
| FR-19 | Currency | Convert foreign-currency subscriptions to the default currency via an exchange-rate API | P2 |
| FR-20 | Trials | Track free-trial end dates and remind before the trial converts | P2 |

---

## 3. Home (Dashboard)

Figma: `Home · Comfortable / Approaching / Critical / Overflowing`, `Home · First launch (empty)`

![Home states](../design/components/home-states.png)

### 3.1 The pot

- The pot shows how much of the monthly limit is used: **fill rate = Due this month ÷ Monthly limit**. Subscriptions in a non-default currency are excluded in Phase 1.
- The percentage is shown in a chip above the pot and in the middle of the pot. Subtext: "Subscription budget used this month: {p}%".

| State | Range | Title | Chip | Pot |
|---|---|---|---|---|
| Comfortable | 0–69% | "Plenty of room left." | COMFORTABLE · {p}% | Green `#6BC4A1` |
| Approaching | 70–94% | "Your pot is filling up." | APPROACHING · {p}% | Orange `#F58A3C` |
| Critical | 95–100% | "Your pot is almost full." | CRITICAL · {p}% | Red `#E5484D`, filled to the brim |
| Overflowing | > 100% | "Your pot is overflowing." | OVERFLOWING · {p}% | Red; the pot tips over and pours. *Due this month* is shown in red |

- **Opening animation (~2 s, every time Home opens):** the pot sways left and right (max ~6°, damping to rest). The liquid sloshes the opposite way with a slight delay, surface wave lines slide in opposite directions, rim highlights bounce twice.
- **Overflow animation (~2.4 s):** the pot sways, then tips ~30° to the right. The liquid surface levels, pours from the lowered rim in a single stream, and a red puddle spreads below. The percentage moves with the pot. The pot stays tipped when the animation ends.
- **No limit set:** the pot stays empty and a "Set monthly limit" button opens Settings › Budget.
- **No subscriptions:** see the empty home in [13. Onboarding](#13-onboarding).

### 3.2 Amount boxes

Two boxes under the pot: **Due this month** and **Monthly limit**.

![Amount boxes](../design/components/amount-boxes.png)

### 3.3 Upcoming payments

- Shows only the nearest payment: icon, name, amount, days left and date. "See all" opens My Subscriptions.
- Several payments on the same day → nearest record plus "+{n} more payments".
- Payment day is today → "Today" instead of the date.
- No upcoming payment → "No upcoming payments".
- If some subscriptions are in a non-default currency: "{n} subscriptions aren't in {default} and aren't included in the total."

![Upcoming payment](../design/components/upcoming-payment.png)

### 3.4 Navigation

- Bottom navigation: **Home · Subscriptions · Statistics · Settings**.
- Top right: notification bell only, with an unread count badge. No separate settings icon.

---

## 4. My Subscriptions

Figma: `Subscriptions · Sorted by date`

- Header: today's date ("Weekday, D Month YYYY"), title "My subscriptions", button "+ Add".
- **Sort tabs:** Date · Rating · A–Z · Tag.
  - **Date:** from today forward, grouped under "Month Year" headings with a count. Each subscription appears **once**, under the month of its next payment.
  - **Rating:** 5 → 1 stars; unrated last ("Not rated yet"); ties A–Z.
  - **A–Z:** by name.
  - **Tag:** grouped under Personal and Family.
- **Filter:** "Active {n}" / "Inactive {n}"; default Active.
- **Card:** category icon, name, tag chip (PERSONAL / FAMILY), "{period} · {card}", amount, time left ("Today", "in 3 days"), stars, payment day ("8 Dec"). Only "Today" is highlighted in orange. 1–2 star items show a "Rarely used" label.
- **Empty state:** short description + "Add your first subscription".

![Sort tabs](../design/components/sort-tabs.png)
![Subscription card](../design/components/subscription-card.png)

---

## 5. Add Subscription / Subscription Detail

Figma: `Add subscription · Form (full scroll)` · title "New subscription" · button "Save subscription"

| Field | Rules |
|---|---|
| **Name*** | Text. Quick suggestions below (Netflix, Spotify, YouTube Premium, Disney+). Picking one auto-fills name, category and icon. Typed names take the icon of the chosen category |
| **Category*** | One of 12 categories from the icon library. Default "Other". Drives the icon and the category report |
| **Amount*** + currency | Number ≥ 0. Decimal separator follows the language (EN 1,250.50 / TR 1.250,50). Favourite currencies listed first. Non-default currency → warning, saved but excluded from totals |
| **Billing period*** | Monthly · Yearly · Custom. Custom opens "Every {n} months", valid 2–11 (1 = Monthly, 12 = Yearly) |
| **First payment*** | Date picker. A past date → the next payment date is calculated automatically |
| **Start date** | Optional. Backfills history and cost trend. Cannot be after the first payment |
| **Usage rating** | Optional, 1–5 stars. Tapping the last selected star clears it. Meaning shown next to the stars: 1 "I almost never use it" · 2 "I rarely use it" · 3 "I use it sometimes" · 4 "I use it often" · 5 "I use it a lot" |
| **Payment method** | Credit / debit card · Bank / direct debit · Digital wallet · Mobile payment · Cash · Other. Optional |
| **Card / account** | Shown only for card, bank and wallet; picks from the card list in Settings |
| **Remind me*** | 1 day before · 3 days before (default) · 1 week before. Sent at 09:00 local time |
| **Tag** | Personal (used by me, including family plans) · Family (I pay for others, e.g. a parent's phone plan) |
| Trial period | **(Phase 2)** free-trial end date and reminder |

- Each field has an info icon; tapping it opens a short tooltip (no hover on mobile).
- **Errors** (red): block saving; field gets a red border and the message appears under it with an icon.
- **Warnings** (amber): don't block saving; amber border and message under the field.
- Several errors on Save → summary at the top ("Fix {n} fields to save this subscription.") and scroll to the first invalid field.
- Leaving with unsaved input → "Discard this subscription?" sheet.
- Offline → save blocked, entries kept, inline notice with "Retry".
- Save button states: default → "Saving…" (disabled; a second tap does nothing) → "Saved", then back to My subscriptions.

![Form states](../design/components/overview-subscriptions-form.png)

All scenarios and messages: [acceptance-criteria.md](acceptance-criteria.md#1-add--save-subscription).

---

## 6. Subscription card, detail and lifecycle

- **Card shows:** name, icon, amount, payment date, usage rating, payment type, period, category, status (inactive cards are dimmed).
- **Detail:** tapping a card opens all fields for editing. Changing amount, currency, card or tag asks **"Effective from"** (default: next payment date); earlier periods keep their old values.
- **Delete record:** only for mistaken entries; asks for confirmation and removes the record from all reports.
- **Deactivate** (from detail or Quick Review) opens the deactivate sheet:
  - Title "Deactivate {name}?" · text "It will stay in your history and reports, but won't count toward your active budget."
  - Reason (optional): Too expensive / Not using it / Found an alternative / Taking a break / Other (free text). Reasons are reportable.
  - "Inactive from": today by default, a past date allowed. No planned payments are generated after it.
  - Note: "Lenger won't cancel it for you. Your subscription with {name} stays active until you cancel it there."
  - Buttons: "Deactivate" (primary) · "Cancel".
- Inactive subscriptions are excluded from the pot, totals, upcoming payments and the default Active list, but stay in history. They are listed via the Inactive filter and by tapping the Inactive segment in Statistics.
- **Reactivate** asks for a new next payment date and amount.

![Deactivate sheet](../design/screens/quick-review-deactivate.png)

---

## 7. Notifications (reminders)

All notifications are sent at **09:00 local time**. Push depends on the platform (see [1](#1-product-summary)).

| Type | Trigger | Rule |
|---|---|---|
| Payment | 1, 3 or 7 days before the payment (per subscription) | Wording depends on payment method: card / bank / wallet name the account; cash, other or no account use the cash template |
| Budget alert | *Due this month* crosses 70%, 95%, 100% of the limit | At most one notification per threshold per month |
| Monthly review | The 24th of every month | "Review my subscriptions" opens Quick Review |
| Low usage | 3 days before renewal of a 1–2 star subscription | "Review" opens the subscription |
| Renewal | Yearly and custom periods, per the chosen reminder time | Replaces the payment notification for that charge — never two notifications for the same payment |

Texts: [ui-copy.md › Notifications](ui-copy.md#notifications).

## 8. Notifications screen

Figma: `Notifications · Swipe to delete`, `Notifications · Empty`

- One list, newest first. **No date grouping and no timestamps** — the send time is only used by the engine.
- Unread items have an orange dot and border; they count as read once the screen opens. Tapping opens the related screen.
- **Swipe left** reveals a red "Delete" area; completing the swipe deletes. Hint: "Swipe left to delete · cleared after 90 days".
- **Clear all** in the top bar deletes everything. No confirmation; a short "Undo" snackbar appears instead.
- Notifications are removed automatically after 90 days.
- Empty: "You're all caught up" · "New reminders and alerts will show up here."

![Notifications](../design/components/overview-notifications.png)

## 9. Info screen

Reached from Settings and from onboarding step 3. States that:

- Lenger does not process or verify payments; past amounts are tracked costs, not confirmed payments. All data is the user's own input.
- Subscriptions are not deleted; status, price and renewal terms change over time and history is kept (mistaken entries are the exception).
- A 2-star rating means "used rarely", not "never used".
- Monthly payments are calculated for the same day each month; the actual charge date may differ by 1–2 days depending on the provider.

## 10. Settings

Figma: `Settings (full scroll)`, `Settings · Delete card in use`, `Settings · Delete account`

- "Changes are saved automatically" — there is no Save button.
- **Budget:** monthly limit amount and currency. "Set monthly limit" on Home leads here.
- **Currency:** default currency (totals and limit use it) + up to 5 favourites shown first in the form.
- **Cards:** managed list — add, rename (applies to every subscription), delete. Each row shows usage ("3 subscriptions") and a "⋮" menu. Note: "Renaming updates every subscription that uses it. Use a name you recognise, never a card number."
  - Deleting a card in use → "Delete "{card}"?" sheet listing the affected subscriptions; their card field is emptied. An unused card is deleted directly.
- **Language:** device language by default, English fallback. English, Turkish, Spanish, Portuguese, German, Japanese.
- **Theme:** dark (default) / light.
- **Notifications:** master "Allow notifications" toggle (on by default; opens device settings if the OS permission was denied) and toggles for payment, monthly review, budget and renewal notifications.
- **Data:** export all data as CSV.
- **Account:** full name, email, change password, Info screen, log out, delete account.
  - Delete account → "Delete your account?" sheet with "Export my data first (CSV)". The "Delete account" button stays disabled until the password is entered (Google users re-authenticate with Google). Deletion is permanent (KVKK / GDPR, App Store).

![Settings](../design/components/overview-settings.png)

## 11. Statistics (Reports)

Figma: `Statistics · Savings / Monthly plan / History / Cost trend / Payment method / Category`

Always on top:

- **Active / Inactive** ring chart with counts and percentages. Tapping a segment lists those subscriptions. Shows the current state only. Inactive items count in the total number, not in the cost.
- **By tag** cards: number of active Personal and Family subscriptions and their monthly equivalent cost.

Report tabs below ("REPORTS"):

| Tab | Content | Measure |
|---|---|---|
| **Savings** | "Savings opportunity": active 1–2 star subscriptions with stars, meaning and monthly cost; total "{amount} per month" and "{amount} per year". Unrated items excluded | Monthly equivalent |
| **Monthly plan** | All payments in a selected month with date, amount, method and card; total = Due this month. A past month includes subscriptions active then but inactive now | Real amounts |
| **History** | Per subscription, newest first: date, "{method} · {card} · {tag}", amount and a status label (below). Built from version history | Real amounts |
| **Cost trend** | "6 months / 12 months" area chart, "{amount} / month now", "+{amount} since {month}". Backfilled from start dates (record date if none) | Monthly equivalent |
| **Payment method** | Groups "{type} · {card}" sorted by amount, with count, share bar and names; "Total {amount} / month" | Monthly equivalent |
| **Category** | Donut with total in the centre; amount, % and names per category | Monthly equivalent |

**History status labels**

| Label | When | Row shows |
|---|---|---|
| PLANNED (blue) | Payment date after today | Amount |
| PAST (grey) | Payment date passed — user-declared, not verified | Amount |
| PRICE CHANGE (amber) | First period where amount, card or tag changed | New amount and card |
| INACTIVE (grey) | Periods while inactive; no payments generated | "—" · "Inactive · Reason: {reason}" |
| NO DATA (grey) | Months between start date and first period with an amount | "—" · "Start date · no amount entered" |

Note under History: "Amounts are your own records, not verified payments. Past periods keep the price, card and tag that were valid at the time."
The same labels go into the CSV "Status" column. Export: CSV (Phase 1), PDF (Phase 2).

![Statistics](../design/components/overview-statistics.png)

## 12. Quick Review

Figma: `Quick review (full scroll)`, `Quick review · Deactivate sheet`

- Opened from the monthly review notification or from My Subscriptions.
- All active subscriptions with icon, name, monthly equivalent and stars. Order: 1–2 stars (lowest first) → "Not rated yet" → the rest by rating ascending.
- "Potential saving: {amount} / month" box at the top, updated live.
- Stars change in place; the meaning appears next to them. Changed rows get an orange border and "CHANGED · WAS {n}".
- Sticky button "Save {n} change(s)", disabled when nothing changed.
- Each row has "Deactivate" (red on 1–2 star rows) → deactivate sheet.

![Quick review](../design/components/overview-quick-review.png)

## 13. Onboarding

Figma: `Onboarding · 1 Currency & language`, `2 Notifications`, `3 How Lenger works`, `Home · First launch (empty)`

Shown **once**, only after the first registration. The limit and the first subscription are not asked here; the empty home leads to them.

1. **"Welcome to Lenger"** — language and default currency, both suggested from the device region. "Continue" or "Skip" (suggestions are kept).
2. **"Never miss a payment"** — sample reminder; "Allow notifications" opens the OS dialog; "Not now" postpones. Skippable.
3. **"Lenger never touches your money"** — No bank connection / No payments / Your data, your call. "Get started". Not skippable.

**Empty home:** all headings and cards visible, no data. Pot empty at "0%", title "Your pot is empty", *Due this month* and *Monthly limit* show "€0.00", "Set monthly limit" button, and "No subscriptions yet" + "Add your first subscription" under Upcoming payments.

![Onboarding](../design/components/onboarding-flow.png)

## 14. Authentication

Figma: `Auth · Log in`, `Wrong credentials`, `Locked`, `Create account`, `Verify your email`, `Forgot password`, `Reset link sent`, `Set a new password`, `Reset link invalid`

**Log in** — Google or email + password, "Remember me", "Forgot password?".
- Wrong credentials → generic "Email or password is incorrect." with both fields in red (never says which one).
- 5 failed attempts → 15-minute lock; "Log in" disabled, "Forgot password?" still works.

**Create account** — full name, email, password, confirm password, consent to Terms and Privacy Policy (KVKK / GDPR).
- Password: at least 8 characters, upper and lower case, at least 1 number; rules tick live as the user types.
- "Create account" is disabled until every required field is valid and the terms are accepted.
- Email already registered → directed to log in.
- After sign-up → "Check your inbox" screen with resend (60 s countdown) and "Wrong email? Change it". The verification link starts onboarding.
- The app does **not** try to open an email app or guess an inbox from the email domain — there is no reliable way to do this in a PWA. The note says: "Open the email on this device and tap the link."

**Forgot password** — the same message whether or not the email exists. Link valid 60 minutes, single use; resend at most every 60 seconds.

**Set a new password** — new + confirm with live rules and "Passwords match". After success: other sessions are signed out and the user goes to log in. An invalid or expired link shows "This link doesn't work" with "Request a new link".

![Auth](../design/components/overview-auth.png)

## 15. Design notes

- **Theme:** dark by default; light available.
- **Colours** (icon library): Primary Deep Mediterranean Blue `#0D3B66` · Accent Lenger Copper `#F58A3C` · Success Mint `#6BC4A1` · Secondary `#B5DDEE` · Error `#E5484D`.
- **Typography:** Fraunces (headings), Manrope (UI and amounts).
- Statistics always shows the active/inactive and tag splits; other reports are chosen with tabs.
