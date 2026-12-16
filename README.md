# Juniper Counter

Juniper Counter is a touch-first point-of-sale and restaurant operations prototype. It connects the register, host desk, kitchen, and manager tools so staff can move an order from checkout to prep and account for it at the end of a shift.

![Juniper Counter touchscreen register with a photo menu, held orders, and the current cart](screenshots/01-register.png)

The screenshots are from the working **Copper Lantern Kitchen** showcase, which uses fictional staff, menu items, and orders across two locations. The card reader and printer are simulated in this demo.

| What I built | Where to see it |
| --- | --- |
| A touchscreen register, floor service, and a shared kitchen queue | [Restaurant walkthrough](docs/walkthrough.md) |
| Card checkout with a customer display, recoverable payment attempts, and saved receipts | [Payment flow](docs/payments.md) |
| A shared Rust service and SQLite store for paired terminals, with location and role controls | [Architecture and data](docs/architecture.md) |
| Manager tools for inventory, workforce scheduling, and cash closeout | [Manager workflows](docs/walkthrough.md#review-the-shift-and-manage-the-restaurant) |

## Implementation

I built the touch interface in **React and TypeScript** and the restaurant service in **Rust with Axum and SQLite**. Windows and Android terminal shells run the shared interface. One local hub per store coordinates changes between paired devices and owns authoritative totals, payments, and records.

The project includes automated regression checks for checkout and refunds, duplicate requests, permissions, closeout, table service, printer failures, and backup and restore. The portfolio shows the product and its design. The application source is private.
