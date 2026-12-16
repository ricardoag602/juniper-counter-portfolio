# Architecture and data

I wanted a cashier and a kitchen worker to see the same order even when they’re on different devices. The React and TypeScript app runs in the browser or in a Windows or Android terminal shell, and each one talks to the same Rust and Axum hub over the restaurant’s local network. The hub checks what the staff member and device are allowed to do, applies the store’s rules, and saves the result in SQLite.

```mermaid
flowchart LR
    R[Cashier registers]
    K[Kitchen and expo displays]
    M[Manager and service stations]
    H[Rust / Axum store hub]
    D[(SQLite store)]
    B[(Verified backup snapshots)]
    P[Card simulator or Stripe test integration]
    R -->|Local API and updates| H
    K -->|Local API and updates| H
    M -->|Local API and updates| H
    H <-->|Transactional reads and writes| D
    D --> B
    H <-->|Test payment status| P
```

## Pairing and shared state

1. An authorized manager enrolls a cashier or kitchen terminal with a one-time pairing code. On a private LAN, the Windows launcher can discover a hub or accept a hub address during setup.
2. An enrolled terminal remembers the hub and reconnects to it. The hub applies location and role permissions to actions. A cashier opening a check and a kitchen worker updating a ticket see the same saved order state.
3. The hub sends live updates for shared information such as menus and kitchen tickets. Revision checks let it reject an outdated update so a register can review the latest state. If the hub is unavailable, the kitchen can show its last synced queue and pause ticket changes until it reconnects.

![Manager view for paired terminals and device status](../screenshots/10-terminal-connections.png)

## What SQLite stores

| Records | Why they matter |
| --- | --- |
| Locations, enrolled terminals, staff, and roles | Keep staff access and records scoped to the restaurant location. |
| Menus, modifiers, recipes, and inventory movements | Track store-specific prices and availability and account for ingredient usage. |
| Held carts, table checks, courses, and kitchen tickets | Let staff resume work and share prep status across stations. |
| Payment attempts, tenders, receipts, and refunds | Recover a payment result and keep historical transaction details available. |
| Shifts, cash movements, and closeouts | Compare expected cash against the amount actually counted. |
| Uploaded menu photos and logos | Keep originals and prepared images with the portable restaurant database. |

For example, the hub calculates the checkout total from the location's menu and tax settings. A completed counter sale leaves a saved receipt and a kitchen ticket, and a cash tender contributes to the drawer's expected balance. A subsequent reprice changes the current menu while the receipt still shows what the customer paid. A refund adds its own record so managers can review both events.

There is one writable hub per store. If the process restarts, it reopens the same database and terminals reconnect. If the host or disk fails, a manager can restore a verified snapshot on a replacement hub and pair terminals again where needed. Cash and local workflows can run with the internet down while the hub and LAN are reachable. Provider-backed card payments require provider connectivity.

[Restaurant walkthrough](walkthrough.md) · [Checkout and payments](payments.md)
