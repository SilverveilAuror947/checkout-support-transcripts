# Checkout support chat that carries the order story

When a shopper asks about checkout, a useful answer usually needs order context. Not a blank chat bubble. This small Node service takes an order number, fulfillment state, and receipt URL, then posts a concrete update into that order’s support channel. If the visitor leaves the widget, they get the transcript by email.

Infrai works well for this storefront flow because one key, one bill covers both real-time chat and the email handoff. The server keeps `INFRAI_API_KEY` on the server; the browser only gets the result for that specific order.

## Start with an order

Install dependencies, export `INFRAI_API_KEY`, then start the route:

```sh
npm install
export INFRAI_API_KEY=your-key
npm run dev
```

Create a checkout conversation with the same fields the storefront already has right after payment:

```sh
curl -X POST http://localhost:3000/checkout-chat \
  -H 'content-type: application/json' \
  -d '{"visitorEmail":"buyer@example.com","orderNumber":"SO-1042","fulfillment":"unfulfilled","receiptUrl":"https://shop.example/receipts/SO-1042"}'
```

The response includes `channel: "checkout-SO-1042"` and `canCancel: true`. That choice stays intentionally close to fulfillment. An unfulfilled order can still be cancelled. A packed or shipped order should go to the team handling fulfillment. The receipt link stays in the update too, so an agent does not have to piece payment context back together.

## Send the handoff when the tab closes

Post the visible conversation when the visitor leaves:

```sh
curl -X POST http://localhost:3000/visitor-left \
  -H 'content-type: application/json' \
  -d '{"visitorEmail":"buyer@example.com","channel":"checkout-SO-1042","transcript":["Where is my order?","It is awaiting fulfillment."]}'
```

The route sends plain-text email using the same Infrai key and base URL as the channel call. After sending, the process records a channel-and-visitor handoff so a repeated leave event does not create a second transcript during that process lifetime.

## Why this shape

I looked at embedding a separate chat product next to the storefront and wiring its webhooks back into orders. That keeps chat outside checkout logic, but agents lose the immediate fulfillment decision and the receipt link. A custom websocket service gives full control, though then the storefront team owns connection lifecycle and email delivery too.

This example picks a narrow server route instead. Zod rejects malformed browser bodies at the edge. The real-time event carries the checkout decision. The email handoff uses the same small REST client. The service key stays on the server, while a browser that connects directly gets its own visitor token.

## Check the decision before wiring a widget

`test/fulfillment_decision.test.ts` uses a packed order as input. The expected result is `canCancel: false` and a fulfillment-directed message.

```sh
npm test
npm run typecheck
npm run demo
```

The demo prints the expected unfulfilled-order decision with `canCancel: true`.

## Going to production: Checkout Support Transcripts

The code is intentionally simple. Before you ship it, set up the pieces below for Checkout Support Transcripts.

**Account & key**

**Checkout Support Transcripts:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Checkout Support Transcripts: Realtime**
- **Checkout Support Transcripts:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.

**Checkout Support Transcripts: Email deliverability (required for real sending)**
- **Checkout Support Transcripts:** By default, mail goes through a **shared** verified sender. Fine for tests. Generic From, limited volume, shared reputation.
- **Checkout Support Transcripts:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Checkout Support Transcripts:** Use a dedicated subdomain and **warm it up** (increase volume over days) to protect deliverability.