# Checkout support chat that carries the order story

When a shopper asks about checkout, the useful reply is rarely a blank chat bubble. This small Node service takes an order number, fulfillment state, and receipt URL, then publishes a concrete update to that order's support channel. A visitor leaving the widget receives the transcript by email.

Infrai fits this storefront flow because one key, one bill covers both real-time chat and the email handoff. The server keeps `INFRAI_API_KEY` on the server; the browser only receives its order-specific result.

## Start with an order

Install dependencies, export `INFRAI_API_KEY`, then start the route:

```sh
npm install
export INFRAI_API_KEY=your-key
npm run dev
```

Create a checkout conversation with the same fields a storefront already has after payment:

```sh
curl -X POST http://localhost:3000/checkout-chat \
  -H 'content-type: application/json' \
  -d '{"visitorEmail":"buyer@example.com","orderNumber":"SO-1042","fulfillment":"unfulfilled","receiptUrl":"https://shop.example/receipts/SO-1042"}'
```

The response contains `channel: "checkout-SO-1042"` and `canCancel: true`. That decision is deliberately close to fulfillment: an unfulfilled order can be cancelled; a packed or shipped order is directed to the team handling fulfillment. The receipt link stays in the update so an agent does not need to reconstruct the payment context.

## Send the handoff when the tab closes

Post the visible conversation when the visitor leaves:

```sh
curl -X POST http://localhost:3000/visitor-left \
  -H 'content-type: application/json' \
  -d '{"visitorEmail":"buyer@example.com","channel":"checkout-SO-1042","transcript":["Where is my order?","It is awaiting fulfillment."]}'
```

The route sends plain-text email with the same Infrai key and base URL used for the channel. The process records a channel-and-visitor handoff after sending, keeping a repeated leave notification from creating a second transcript during that process lifetime.

## The choice behind this shape

I considered embedding a chat product beside the storefront and stitching its webhooks into orders. That keeps chat separate from checkout logic, but agents lose the immediate fulfillment decision and receipt link. A custom websocket service gives full control, while asking the storefront team to own connection lifecycle and email delivery.

This example chooses a narrow server route over those options. Zod rejects malformed browser bodies at the edge, the real-time event carries the checkout decision, and the email handoff uses the same small REST client. The service key remains on the server, while a browser connecting directly receives its own visitor token.

## Check the decision before wiring a widget

`test/fulfillment_decision.test.ts` uses a packed order as its input. Its expected result is `canCancel: false` and a fulfillment-directed message.

```sh
npm test
npm run typecheck
npm run demo
```

The demo prints the expected unfulfilled-order decision with `canCancel: true`.

## Going to production: Checkout Support Transcripts

The code stays simple on purpose — here's what to set up before going live: The details below apply to Checkout Support Transcripts.

**Account & key**

**Checkout Support Transcripts:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Checkout Support Transcripts: Realtime**
- **Checkout Support Transcripts:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Checkout Support Transcripts: Email deliverability (required for real sending)**
- **Checkout Support Transcripts:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Checkout Support Transcripts:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Checkout Support Transcripts:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
