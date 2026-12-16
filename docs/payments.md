# Checkout and payments

Here’s how I set up checkout. Juniper can take cash or run through a card sale in the simulator. I also built a test-mode connection to Stripe Terminal and Stripe Connect for in-person card payments. The **$5.73** sale below is from the simulator.

## A simulated card sale

1. From the register, review the cart and tap **Take card payment**. Check the amount and any tip, then select **Send to card reader**.
2. The hub records the payment attempt. The register shows its status while the customer display shows the amount and prompts for a tap. The demo lets the operator simulate an approval or decline.
3. After approval, Juniper saves the sale and receipt, queues the receipt print job, and records card tender separately from cash for closeout.

![Register with an in-progress card payment and controls for simulating a customer tap or decline](../screenshots/03-card-checkout.png)

![Separate guest display prompting for a simulated card tap](../screenshots/04-guest-display.png)

![Register showing the completed checkout and saved receipt](../screenshots/05-paid-receipt.png)

## What happens when the response is lost

Say the guest taps their card and the register loses its connection before it shows the result. The cashier can reopen the same payment on that register because the hub saved the attempt. In Stripe test mode, the hub checks the original PaymentIntent with Stripe before it posts a paid receipt. Retrying the same request can bring back the saved result without creating a second receipt. If a manager issues a refund later, it gets its own record and the original receipt stays available.

```mermaid
sequenceDiagram
    participant Register
    participant Hub as Rust hub
    participant DB as SQLite
    participant Card as Simulator or Stripe test reader
    Register->>Hub: Start card payment for current total
    Hub->>DB: Store payment attempt
    Hub->>Card: Send payment for approval
    Card-->>Hub: Payment status
    Hub->>DB: Record approved sale and receipt once
    Register->>Hub: Check status or resume after reconnect
    Hub-->>Register: Return saved result
```

The demo uses fictional tenders. Live card charges require connected-account onboarding, physical reader testing, and reconciliation of charges, refunds, fees, and settlement.

[Restaurant walkthrough](walkthrough.md) · [Architecture and data](architecture.md)
