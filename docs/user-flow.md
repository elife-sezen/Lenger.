# Lenger — User Flow

## Main flow

Setup happens once. After that, every change updates the pot, and three triggers bring the user back: a reminder before each charge, a budget alert, and the monthly review.

```mermaid
flowchart TD
    A[Create account] --> B[Verify email]
    B --> C[Onboarding<br/>1 Language & currency<br/>2 Notifications<br/>3 How Lenger works]
    C --> D[Home · empty pot 0%]
    D --> E[Set monthly limit]
    D --> F[Add first subscription]
    E --> G[Home · pot fills]
    F --> G
    G --> H{Fill rate}
    H -->|0–69%| H1[Comfortable]
    H -->|70–94%| H2[Approaching · alert]
    H -->|95–100%| H3[Critical · alert]
    H -->|over 100%| H4[Overflowing · alert]

    G -.-> R1[Payment reminder<br/>1 / 3 / 7 days before]
    G -.-> R2[Monthly review · 24th]
    R1 --> S[Subscription detail]
    R2 --> Q[Quick review]
    Q --> Q1{Keep?}
    Q1 -->|Yes| Q2[Update rating · Save]
    Q1 -->|No| Q3[Deactivate · reason · date]
    Q2 --> G
    Q3 --> G
```

## Screen map

```mermaid
flowchart LR
    subgraph Auth
      L[Log in] --- RG[Create account]
      L --- FP[Forgot password] --> NP[Set new password]
      RG --> VE[Verify email]
    end
    VE --> OB[Onboarding]
    L --> HOME
    OB --> HOME
    subgraph App[Bottom navigation]
      HOME[Home] --- SUBS[Subscriptions]
      SUBS --- STATS[Statistics]
      STATS --- SET[Settings]
    end
    HOME --> NOTI[Notifications]
    HOME --> SUBS
    SUBS --> FORM[Add / detail form]
    SUBS --> QR[Quick review]
    NOTI --> QR
    STATS --> SUBS
    SET --> INFO[Info screen]
```

## Subscription lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: Save
    Active --> Active: Edit (effective from)
    Active --> Inactive: Deactivate (reason, date)
    Inactive --> Active: Reactivate (new date, amount)
    Active --> [*]: Delete (mistaken entry)
    Inactive --> [*]: Delete (mistaken entry)
```
