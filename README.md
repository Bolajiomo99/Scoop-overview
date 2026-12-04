# Scoop

**The ordering platform for Scoop, a food service in Yaba, Lagos.**

Scoop replaced a Google Form with a real website. Customers sign up with their WhatsApp number, place
daily or subscription orders, upload a payment receipt and follow each order from *Received* to
*Ready for pickup*, chatting with the kitchen the whole way. Staff run everything from an admin
dashboard, and the owner has a separate PIN-protected CEO dashboard with reports and exports.

**Live:** https://scoopng.up.railway.app

> This is a client project, so the source code is in a private repository. This repository is a public
> overview of how it is built and tested.

**Role:** client project, solo. I designed, built and deployed the whole platform.

---

## Architecture

```mermaid
flowchart LR
  Customer["Customer<br/>phone or laptop"] --> MW
  Guest["Guest order<br/>pickup QR"] --> MW
  Admin["Admin<br/>orders, menu, chats, payments"] --> MW
  CEO["CEO dashboard<br/>PIN protected"] --> MW
  subgraph Server["One Go binary · templates and static files embedded"]
    MW["middleware<br/>sessions, CSRF, role guards"] --> H["handlers<br/>orders, chat, menu, rewards,<br/>planner, gifts, exports"]
    H --> RT["realtime<br/>SSE streams"]
  end
  H --> DB[("PostgreSQL")]
  H --> Files[("uploads/<br/>receipts, menu photos")]
  RT -- "chat, status, payment" --> Customer
  RT -- "new orders, replies" --> Admin
  H -- "web push" --> Push["Browser push<br/>(VAPID)"]
  H -- "PDF and Excel" --> Exports["Order dockets<br/>and reports"]
  H -. "click-to-chat links" .-> WA["WhatsApp"]
```

**Why server-sent events instead of WebSockets:** chat and status updates only need to flow from the
server to the browser, and messages go up as ordinary requests. SSE is in Go's standard library, works
through Railway's proxy without special handling, and the browser reconnects on its own.

**Why one binary:** templates, CSS, JS and images are embedded at compile time, so a deploy is a single file
plus the database and the uploads volume.

## Features

- Daily and subscription orders from a priced menu with photos, add-ons and a live total
- Receipt upload and a payment confirmation flow that updates the customer's screen instantly
- Real-time order chat between the customer and the kitchen
- Guest ordering with a pickup QR code
- Rewards: coins, badges, a leaderboard, challenges and raffles; gifting a meal to a friend
- A weekly meal planner with morning reminders, reorder, reviews and notifications
- Admin: order management, menu management with photos, chats, payments, PDF and Excel exports
- CEO dashboard: revenue and customers, month-to-month comparisons, Excel export, PIN lock

## Tests

```bash
go test ./...
```

No database is needed. The tests cover the CEO PIN lock (five wrong PINs locks it, plus a global lock),
month-to-month comparisons over the same days, how a meal is split between gift credit and coins (coins
capped at 50%), the order event feed to a voice-confirmation partner, and a smoke test that renders the
order pages and an order docket PDF.

## Stack

Go (standard library `net/http`) · PostgreSQL (pgx) · server-rendered HTML, CSS and JavaScript ·
Server-Sent Events · Web Push · go-pdf · excelize · Railway

---

Built in Lagos by [Bolaji Jimoh Adigun](https://bolajijs.dev).
