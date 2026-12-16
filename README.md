# Juniper Counter

I built Juniper Counter around a restaurant’s day, from ringing up the first order to counting the drawer at close. It’s a touchscreen POS and restaurant platform that connects the register, host desk, kitchen, and manager tools.

![Juniper Counter touchscreen register with a photo menu, held orders, and the current cart](screenshots/01-register.png)

Start with the **$5.73 order for fries and a soda**. You can follow it from the register to the guest display, then see the same order on the receipt and in the kitchen queue. I captured these screens in the **Copper Lantern Kitchen** demo, which has two fictional locations and simulates the card reader and printer.

| What I built | Where to see it |
| --- | --- |
| Ring up an order, seat a table, and send food to the kitchen | [Restaurant walkthrough](docs/walkthrough.md) |
| Take a test card payment, pull up the receipt, and recover an interrupted checkout | [Payment flow](docs/payments.md) |
| Pair terminals and see how the hub shares orders and checks staff access | [Architecture and data](docs/architecture.md) |
| Track stock, schedule staff, and see whether a drawer came up short | [Manager workflows](docs/walkthrough.md#review-the-shift-and-manage-the-restaurant) |

## How I built it

I used **React and TypeScript** for the touchscreen app and **Rust, Axum, and SQLite** for the store hub. Windows and Android terminals run the same interface. Each store has one hub that calculates totals, saves payments and orders, and keeps the paired terminals up to date.

I added automated checks for the things I wanted to be able to trust during a shift. They cover checkout and refunds, duplicate requests, staff permissions, table service, drawer closeout, printer failures, and restoring a backup. This repo is a walkthrough of the project. The application source is private.
