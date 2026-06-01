<div align="center">

<br/>

# 🎁 NANATRI

### UNLIMIT YOUR DREAMS

**A social payments platform that turns purchase intent into completed transactions — together.**

<br/>

[![Docs](https://img.shields.io/badge/Documentation-Nanatri--Documentations-0C2D6B?style=for-the-badge&logo=github)](https://github.com/Nanatri-Team/Nanatri-Documentations)
![Status](https://img.shields.io/badge/Status-MVP%20in%20progress-1A56DB?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-.NET%20%7C%20React%20Native%20Web-784315?style=for-the-badge)

</div>

---

## What is Nanatri?

Nanatri is a **commerce behavior layer** embedded directly into merchant checkout flows. Instead of abandoning a desired product, customers can invite their friends, family, and community to **fund it together** — turning individual purchase intent into a shared, completed transaction.

> *"Because sometimes, all it takes to complete a purchase… is a little support."*

---

## The Problem We Solve

| For Customers | For Merchants | For Contributors |
|---|---|---|
| Great products abandoned due to budget | Lost sales and unconverted demand | No easy way to support loved ones with meaningful gifts |
| No community-driven purchase options | No social engagement layer at checkout | Complex gifting flows and impersonal transactions |
| Desire without a path to completion | Low conversion on high-value items | No visibility into what people actually want |

---

## How It Works

```
Customer sees a product  →  Clicks "Fund this item"  →  Sets a target & shares link
        ↓
Friends & family contribute (no account needed)  →  Progress tracked in real time
        ↓
Wishlist reaches 100%  →  Order placed  →  Customer picks up item  →  DONE ✓
```

---

## Platform Overview

### 🛍️ For Customers
- Register in seconds — just name and phone
- Product details auto-imported from the merchant page
- Share your wishlist via WhatsApp, Messenger, or SMS
- Track real-time funding progress
- Cabinet with full wishlist and contribution history

### 💳 For Contributors
- No account needed — anyone can contribute
- Quick-amount buttons (10 / 20 / 50 GEL) or custom amount
- Optional personal postcard message
- Instant receipt download
- Funds held in secure escrow until fulfillment

### 🏪 For Merchants
- One script tag — zero integration complexity
- Merchant Cabinet with full order management
- Order statuses: Active → Funded → Processing → Completed
- Pickup verification built in
- Wishlist analytics per product

### 🔧 For Operators (Internal)
- Real-time dashboard across all platforms
- Wishlist lifecycle management
- Refund triggering for cancelled orders
- Full audit trail

---

## Architecture

Three independent platforms, one unified experience:

| Platform | Role |
|---|---|
| **Customer Platform** | Widget · Onboarding · Wishlist Engine · Contributions · Notifications |
| **Merchant Platform** | Merchant Portal · API Key Management · Merchant Cabinet · Order Fulfillment |
| **Admin Platform** | Operations Dashboard · Lifecycle Management · Refund Control |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Web Applications | React Native Web (adaptive for mobile) |
| Backend Services | ASP.NET Core (.NET 8) |
| Databases | PostgreSQL 15 |
| Cache & Events | Redis 7 |
| Analytics | ClickHouse |
| Merchant Widget | Vanilla JS (zero-dependency embed) |

---

## MVP Success Metrics

- **% of wishlists funded** — core product-market fit signal
- **Avg contributors per wishlist** — community engagement
- **Avg contribution size** — revenue signal
- **Conversion uplift vs normal checkout** — merchant value proof

---

## Repositories

| Repo | Description |
|---|---|
| [`Nanatri-Documentations`](https://github.com/Nanatri-Team/Nanatri-Documentations) | Architecture (C4 DSL + PlantUML), business functionality maps, project specs |

---

<div align="center">

**NANATRI — UNLIMIT YOUR DREAMS**

*We transform the way people buy by turning individual purchases into shared journeys.*

</div>