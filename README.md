[![Dynamx Retention Review. Compare campaigns and automated flows. The gauge shows a fictional store.](./media/retention-review.png)](https://audit.dynamx.mx/marketplace/)

**Which email would you change first?** Dynamx Retention Review is a free Klaviyo audit that helps ecommerce teams compare campaigns and automated flows, find the individual messages behind the totals and choose a test.

**[Watch the 54-second demo](https://audit.dynamx.mx/marketplace/demo.mp4)** &nbsp; · &nbsp; [Try the free review](https://audit.dynamx.mx/marketplace/) &nbsp; · &nbsp; [How access works](https://audit.dynamx.mx/marketplace/help)

The demo uses a fictional store. You can watch it without connecting a Klaviyo account.

## Where would you start?

In the demo, campaigns account for most of the order value Klaviyo attributes to email at **Example Botanicals**, a fictional shop. Switching the chart from order value to deliveries changes the picture.

| Email type | Deliveries | Attributed order value | Value per delivery |
| --- | ---: | ---: | ---: |
| Campaigns | 112,600 | $42,316 | $0.38 |
| Automated flows | 14,100 | $28,097 | $1.99 |

Flows account for **11.1% of deliveries** and **39.9% of attributed value**. Before moving more effort into flows, I’d check whether one high-intent message, such as a checkout reminder, explains much of that difference.

[![Fictional snapshot with the campaign and flow split, click rate and a message flagged for review. Open the demo.](./media/example-snapshot.png)](https://audit.dynamx.mx/marketplace/demo.mp4)

### The first test I’d run

The gift guide had **41,500 deliveries** and recorded a **0.40% click rate**. The other campaign emails with click data had a combined click rate of **3.85%**. I’d start here because even a small improvement would reach a large audience.

1. **Check the measurement.** Open the gift guide on a phone and confirm that its first link works and clicks are tracked.
2. **Change one thing.** Test the current layout against a version with the same shopping link above the first scroll. Keep the offer, subject line and audience criteria the same.
3. **Decide what counts.** Compare unique click rates across randomly split groups. Check orders and unsubscribes before rolling the change out.

All figures in this example are fictional. Order values are in USD. Klaviyo attribution describes which messages received credit for orders. It can’t tell us what shoppers would have bought without them.

<details>
<summary><strong>See the detailed report and its suggested checks</strong></summary>

![Example Botanicals report showing email performance and suggested checks for the gift guide, audience quality and checkout recovery.](./media/example-report.png)

The report also flags a campaign with a higher bounce rate and a checkout recovery email with high attributed value per delivery. Each finding points to a different decision.

</details>

## How the product works

**Connect one store.** Sign in through Klaviyo, confirm the account, currency and time zone, then choose up to 90 completed days. The app requests read-only access to accounts, metrics, campaigns, flows, segments and forms. It uses aggregate results and does not request customer profiles or send emails.

**Explore the snapshot.** Switch between deliveries, clicks and attributed order value. Open the full report to compare messages and see coverage notes. Missing results stay visible as gaps so you can check the data before acting.

**Keep a copy.** Print or save a PDF within 30 minutes of completion. The self-service report is free and requires no sales call.

## Why we built two ways to use it

Some teams want to work through the numbers themselves. Others want a second opinion. We kept the full [self-service review](https://audit.dynamx.mx/marketplace/) available independently of the [guided review with Stephen](https://dynamx.mx/free-klaviyo-audit/).

In the guided experience, a merchant sees a snapshot, chooses whether to share their details and can book a 30-minute review. Our team can then prepare for the call using the saved report. Calendly updates the booking against the same record when the meeting moves or gets cancelled.

<details>
<summary><strong>What we tested before sharing it</strong></summary>

- Checked the homepage and audit landing page at four widths from 320 to 1,440 pixels.
- Ran a read-only audit on a test store with no email activity. The report showed the measurement gap instead of reporting zero sales.
- Booked, moved and cancelled a test review. Each change arrived on the same record through a scheduled sync, and the saved report stayed unchanged.
- Tested report access with owner and viewer roles, including removing access while a report was open.

</details>

---

A [Dynamx](https://dynamx.mx/) project by [Stephen O’Prey](https://github.com/infodynamx-art). This repository is a product showcase. The application source and client reports stay private.

[Audit help](https://audit.dynamx.mx/marketplace/help) &nbsp; · &nbsp; [Privacy](https://audit.dynamx.mx/marketplace/privacy) &nbsp; · &nbsp; [Terms](https://audit.dynamx.mx/marketplace/terms)
