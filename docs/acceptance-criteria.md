# Lenger — Acceptance Criteria

Values in `{braces}` are dynamic. The **Screen** column refers to frames in the *Lenger UI v2* Figma file ([design/](../design/README.md)).

**General rule**

- **Error (red):** saving is blocked; the field gets a red border and the message appears under it with an icon.
- **Warning (amber):** saving is allowed; the field gets an amber border and the message appears under it.

## 1. Add / save subscription

| # | Scenario | Expected behaviour | Screen | Message (EN) |
|---|---|---|---|---|
| AC-01 | Name empty | Save blocked; message under the field | Save blocked (errors) | Error: "Enter a subscription name." |
| AC-02 | Amount empty or invalid | Save blocked | Save blocked (errors) | Error: "Enter a valid amount." |
| AC-03 | Amount negative | Save blocked | Save blocked (errors) | Error: "Amount must be 0 or more." |
| AC-04 | Custom period, no value | Save blocked | Save blocked (errors) | Error: "Enter how many months between payments." |
| AC-05 | Custom period outside 2–11 | Save blocked; valid range shown | Save blocked (errors) | Error: "Choose between 2 and 11 months." + "Use Monthly for 1." / "Use Yearly for 12." |
| AC-06 | Start date after first payment | Save blocked | Save blocked (errors) | Error: "Start date can't be after the first payment ({date})." |
| AC-07 | One or more invalid fields on Save | Save blocked; summary at top; scroll to first invalid field | Save blocked (errors) | "Fix {n} fields to save this subscription." / "Fix 1 field…" |
| AC-08 | Same name as an existing subscription (case-insensitive) | Warning; save allowed | Warnings (can still save) | Warning: "You already track "{name}". You can still save it, e.g. for a second plan." |
| AC-09 | Non-default currency | Saved; excluded from totals | Warnings (can still save) | Warning: "{currency} isn't your default currency ({default}). This subscription won't count toward your totals until currency conversion is available." |
| AC-10 | No category chosen | Saved as "Other" | — | No message |
| AC-11 | Valid data | Subscription created; list updated | Save button · States (Saved) | Button: "Saved" → My subscriptions |
| AC-12 | Save tapped repeatedly | No duplicate record | Save button · States (Saving) | "Saving…" — button disabled |
| AC-13 | Offline while saving | Entries kept; user informed | Connection error (entries kept) | "Couldn't save — you're offline" · "Your entries are kept. Try again when you're back online." · "Retry" |
| AC-14 | Leaving with unsaved input | Confirmation sheet | Leave without saving | "Discard this subscription?" · "You've started adding a subscription. If you leave now, what you entered will be lost." · "Keep editing" / "Discard" |

## 2. Home and pot

| # | Given | Then |
|---|---|---|
| AC-15 | Limit €150, Due this month €93.94 | Pot 63%, Comfortable, green |
| AC-16 | Fill rate 70–94% | Approaching, orange, "Your pot is filling up." |
| AC-17 | Fill rate 95–100% | Critical, red, filled to the brim |
| AC-18 | Fill rate > 100% | Overflowing; pot tips ~30° and pours; *Due this month* in red; pot stays tipped |
| AC-19 | No limit set | Empty pot, "Set monthly limit" → Settings › Budget |
| AC-20 | First launch, no data | All cards visible, pot "0%", "Your pot is empty", amounts "€0.00", "Add your first subscription" |
| AC-21 | Yearly €120 subscription, payment in March | Adds €120 to *Due this month* in March only; €10/month in reports |
| AC-22 | Subscription in a non-default currency | Listed, excluded from pot and totals; note on Home |
| AC-23 | Two payments on the nearest date | Nearest shown + "+1 more payments" |

## 3. Lifecycle and history

| # | Given | Then |
|---|---|---|
| AC-24 | Amount changed with effective date next month | Earlier periods keep the old amount; first new period shows PRICE CHANGE |
| AC-25 | Deactivated with date in the past | No planned payments after that date; History shows INACTIVE with reason |
| AC-26 | Reactivated | New date and amount required; inactive period stays in History |
| AC-27 | Delete record | Confirmation; record removed from all reports |
| AC-28 | Monthly billing on the 31st | Next dates 28/29 Feb, 31 Mar, 30 Apr |

## 4. Notifications

| # | Given | Then |
|---|---|---|
| AC-29 | Reminder "3 days before", card payment | At 09:00 three days before: "Payment in 3 days" · "{name} · {amount} will be charged to {card} on {date}." |
| AC-30 | Due this month crosses 70% twice in one month | Only one "Approaching your limit" notification |
| AC-31 | Yearly subscription renewing | Only the renewal notification is sent, not a payment notification |
| AC-32 | Swipe left on a notification | Deleted; "Notification deleted · Undo" for a few seconds; no confirmation |
| AC-33 | Notification older than 90 days | Removed automatically |
| AC-34 | No notifications | "You're all caught up" |

## 5. Quick Review and Settings

| # | Given | Then |
|---|---|---|
| AC-35 | Quick Review opened | 1–2 star items first, then unrated, then the rest ascending |
| AC-36 | Two ratings changed | Rows marked "CHANGED · WAS {n}"; button "Save 2 changes" |
| AC-37 | No changes | Save button disabled |
| AC-38 | Delete a card used by 3 subscriptions | "Delete "{card}"?" sheet listing them; on confirm, their card field is emptied |
| AC-39 | Delete an unused card | Deleted without a sheet |
| AC-40 | Delete account, password empty | "Delete account" disabled |

## 6. Authentication

| # | Given | Then |
|---|---|---|
| AC-41 | Wrong email or password | "Email or password is incorrect."; both fields red; never says which |
| AC-42 | 5 failed attempts | Locked 15 minutes; "Log in" disabled; "Forgot password?" works |
| AC-43 | Register with invalid fields or terms unchecked | "Create account" disabled |
| AC-44 | Password typed | Three rules tick live; met rules turn green |
| AC-45 | Forgot password, unknown email | Same "Check your email" screen as for a known email |
| AC-46 | Resend tapped before 60 s | Disabled with countdown "Resend in 0:{ss}" |
| AC-47 | Reset link used twice or after 60 min | "This link doesn't work" + "Request a new link" |
| AC-48 | Password reset succeeds | Other sessions signed out; user taken to log in |
| AC-49 | Verify-email screen | No "Open email app" button; note "Open the email on this device and tap the link." |
