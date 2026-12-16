# Checkout and payments

Juniper supports cash checkout and a simulated card flow for demonstrations. The application also includes a Stripe Terminal and Stripe Connect test-mode adapter for card-present payments. The walkthrough below runs entirely in the simulator.

## A simulated card sale

1. From the register, review the cart and tap **Take card payment**. Check the amount and any tip, then select **Send to card reader**.
2. The hub records the payment attempt. The register shows its status while the customer display shows the amount and prompts for a tap. The demo lets the operator simulate an approval or decline.
3. After approval, Juniper saves the sale and receipt, queues the receipt print job, and records card tender separately from cash for closeout.

![Register with an in-progress card payment and controls for simulating a customer tap or decline](../screenshots/03-card-checkout.png)

![Separate guest display prompting for a simulated card tap](../screenshots/04-guest-display.png)

![Register showing the completed checkout and saved receipt](../screenshots/05-paid-receipt.png)

## What happens when the response is lost

The hub keeps the payment attempt and its status. If the register loses the response, the originating terminal can resume the saved attempt and check its result before starting another charge. In Stripe test mode, the hub retrieves the original PaymentIntent to verify the provider result before posting a paid receipt. Retrying the same request can recover the saved result without creating a second receipt. A refund is recorded separately and keeps the original receipt available for review.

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
