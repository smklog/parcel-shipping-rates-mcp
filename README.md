<p align="center">
  <img src="https://smklog.com/assets/icon-192.png" width="88" alt="SMKlog">
</p>

<h1 align="center">SMKlog Parcel Shipping Rates — MCP Server</h1>

<p align="center">
  Live USPS, UPS, FedEx and DHL Express rates for a parcel sent from the US &mdash; domestic, or to Canada, the UK, Germany or Australia &mdash; described in plain words.<br>
  No scale. No account. No API key.
</p>

<p align="center">
  <code>https://quote-api.smklog.com/mcp</code> · streamable-http · MCP 2026-07-28, 2025-06-18, 2025-03-26
</p>

<p align="center">
  <a href="https://glama.ai/mcp/servers/smklog/parcel-shipping-rates-mcp"><img src="https://glama.ai/mcp/servers/smklog/parcel-shipping-rates-mcp/badges/score.svg" alt="Glama score"></a>
  <a href="https://github.com/smklog/parcel-shipping-rates-mcp/actions/workflows/test.yml"><img src="https://github.com/smklog/parcel-shipping-rates-mcp/actions/workflows/test.yml/badge.svg" alt="test"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=smklog"><img src="https://img.shields.io/badge/MCP%20registry-com.smklog%2Fparcel--shipping--rates-1f6feb" alt="In the official MCP registry"></a>
  <a href="https://github.com/smklog/parcel-shipping-rates-mcp/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
  <a href="https://allmcps.com/mcp/smklog-parcel-shipping-rates?verify=b0409145-525e-4c05-85d7-663b844f136e"><img src="https://allmcps.com/api/badge/smklog-parcel-shipping-rates" alt="AllMCPs Verified"></a>
</p>

<p align="center">
  <a href="https://apis.io/providers/smklog-com/"><img src="https://apis.io/badge/smklog-com/card.svg" width="340" height="120" alt="SMKlog on APIs.io: Kin Score by API Evangelist"></a>
</p>

---

Most shipping APIs want a box: length, width, height, weight. People don't have
that — they have a thing on the table and a ZIP code to send it to. This server
takes the thing.

Describe **"a full-size acoustic guitar in its hard case"** and it estimates the
packed carton, prices it live across three carriers, and hands back services you
can actually buy — with the checkout total and, where the carrier publishes one,
its own counter price for the same parcel side by side, so you can always show a
person both numbers.

## What you can ask your assistant

- *"How much to ship a 12 lb box from 07922 to 90011?"*
- *"What would it cost to send a full-size acoustic guitar in a hard case from New Jersey to Los Angeles?"*
- *"Compare USPS, UPS and FedEx for a 5 lb box, Newark to Chicago — which is cheapest and which is fastest?"*
- *"Price a 24 × 18 × 12 in box at 22 lb going to 33101, then give me a link to buy the label."*
- *"Where is my package? Tracking 9400111899561234567890."*
- *"Did they pay for that label yet? Here is the session id you gave me."*
- *"What has a 5 lb box to Denver cost over the last few months?"*
- *"Why would a 24 × 18 × 18 in box at 6 lb cost so much to ship?"*
- *"When is the last day to mail a gift by USPS for Christmas?"*
- *"Can I ship a power bank?"*
- *"Was that label refunded?"*

## Tools

| Tool | What it does |
|---|---|
| **`get_parcel_quote`** | Live rates for one parcel from a US origin, domestic or to Canada, the UK, Germany or Australia, across USPS, UPS and FedEx, plus DHL Express to Germany and Australia. Plain-words description → estimated packed box; or pass exact dimensions and weight to skip the estimate. Returns up to five purchasable services with the checkout total (SMKlog fee inside), the carrier's counter price beside it where one is published, and the delivery window. |
| **`create_checkout_link`** | Prices the shipment and returns a payment session: the amount, a handoff URL that opens the SMKlog checkout prefilled with this shipment, and a `session_id`. The human confirms the contents certification and the carrier-adjustment consent there and pays on Stripe. |
| **`get_checkout_status`** | Where a payment session stands: `awaiting_checkout`, `checkout_started`, `paid`, `label_ready` (with the tracking number), `delivered` or `refunded`. Read from the order record, so it costs no carrier call and never carries names, addresses or emails. Sessions answer for 30 days. |
| **`track_parcel`** | Delivery status, scan events and the carrier's estimated delivery date for a shipment whose label was bought on smklog.com. Not a universal tracker for arbitrary numbers. |
| **`get_price_index`** | The monthly SMKlog parcel price index: six common boxes (1–20 lb) from Newark, NJ to five US cities, repriced through the same live pipeline that prices real shipments. Reading it spends no quote allowance. |
| **`get_refund_status`** | Whether the payment behind a checkout session was refunded, how much and why: `not_paid`, `none`, `requested`, `under_review`, `declined`, `partially_refunded` or `refunded`. Unused USPS labels are refunded automatically; this tool only reads and never starts a refund. |
| **`cancel_checkout_link`** | Cancels a checkout session the human has not opened yet, so its link stops binding a checkout. Nothing has been paid at that stage, so nothing is refunded; once the human opens checkout the call is refused with `session_in_checkout` and the checkout stands. |
| **`list_checkout_sessions`** | The checkout sessions created under your OAuth client, newest first, a page at a time: status, amount, service, the item and ZIP codes you sent, the order id once a checkout exists and the tracking number once the label does. The one tool that needs a bearer token (see Connect). |
| **`resend_label_email`** | Sends the shipping-label email again to the buyer of a checkout session: to the address typed at checkout and to no other, so the caller neither chooses nor sees it. At most three per order in 24 hours; `dry_run` checks without sending. |
| **`request_label_void`** | Files a request to void a paid label that will not be used and refund it, while the session is live (30 days from its creation) and before the carrier scans it. A request only: an SMKlog operator checks the carrier and refunds by hand, so no money moves through the tool. `get_refund_status` reports `under_review` while it is open. |
| **`calculate_billable_weight`** | The weight USPS, UPS and FedEx bill for a box: dimensional weight (L × W × H ÷ 139) against actual weight, rounded as each carrier rounds, and the parcel limits it meets. A calculation only: no carrier call, no quote allowance. |
| **`get_holiday_shipping_deadlines`** | The carriers' own send-by dates for delivery by the 2026 winter holidays (USPS by Dec 25, FedEx by Dec 24), each marked `on_track` or `too_late` for today, with the page each date was read from. UPS publishes no fixed dates. Never a guarantee. |
| **`get_shipping_restrictions`** | What SMKlog will not ship and what ships only with conditions, including the lithium battery rules the checkout applies. A policy reference, not a verdict on one item: the quote and the checkout check each item by name. |
| **`get_rates_by_speed`** | Faster services for a parcel already quoted: the ones the carrier itself delivers the next business day (`overnight`) or within two business days (`two_day`), cheapest first, with the carrier's delivery date and hour where it sends one. Takes the `quote_id` from `get_parcel_quote` and returns a new one, so `create_checkout_link` opens the checkout on the same class. Dates and hours are the carrier's own estimates, never an SMKlog guarantee. Counts as a quote. |
| **`get_pickup_options`** | How the parcel behind a checkout session gets to the carrier once its label exists: the carrier's own page for booking a pickup at the door, its drop-off locator and the tracking number that page asks for (USPS, UPS or FedEx labels). SMKlog books no pickup and charges nothing for one. Reads SMKlog's own records only: no carrier call, no quote allowance. |

## Things worth knowing before you wire it in

**A quote is a real carrier call and costs real money to produce.** Call
`get_parcel_quote` once per shipment, not once per variation you are curious
about. The server is rate limited per client and will say so plainly rather than
silently degrading.

**Origin is the United States.** Domestic lanes and US-origin exports. A lane
that starts somewhere else is out of scope, and the server will tell you instead
of inventing a number.

**Prices are checkout totals with the SMKlog fee inside.** The fee is itemized
only on the checkout receipt; what comes back beside a rate is the carrier's own
counter price for the same parcel, where one is published — what the person
would pay walking into the carrier's counter instead. The total is what they pay.

**Parcels only, one label per box.** A shipment past parcel limits or described
as a pallet or freight load comes back as `mode: not_a_parcel` with no rates:
SMKlog sells parcel labels and does not arrange pallet or freight shipments.
`quantity` counts units of the item: units that fit one box are priced as that
box, while units that need more than one box — or a `quantity` above 1 sent with
exact dimensions, which describe one box — come back as `mode: multiple_boxes`
with no rates, so quote each box on its own.

**Nothing here buys a label on its own.** `create_checkout_link` produces a URL;
a human completes the purchase, certifies the contents and consents to carrier
adjustments. An agent cannot spend someone's money through this server.

## Connect

```json
{
  "mcpServers": {
    "smklog": {
      "type": "http",
      "url": "https://quote-api.smklog.com/mcp"
    }
  }
}
```

No key, no OAuth, no signup: fourteen of the fifteen tools are open.
`list_checkout_sessions` alone needs a bearer token, because the list is scoped
to an OAuth client. Register a client yourself at
`POST https://quote-api.smklog.com/oauth/register`, exchange it at
`/oauth/token`, and send `Authorization: Bearer <token>` on the connection, both
when you create sessions and when you list them
([auth.md](https://smklog.com/auth.md)). A token lives one hour.

### Over stdio

For a client that only launches local commands — Claude Desktop, Cursor, an
MCP inspector, a Docker-based runner — this repository is a thin stdio bridge
to the same endpoint. No dependencies, no build step, no keys:

```json
{
  "mcpServers": {
    "smklog": {
      "command": "npx",
      "args": ["-y", "github:smklog/parcel-shipping-rates-mcp"]
    }
  }
}
```

Or with Docker:

```sh
docker build -t smklog-parcel-shipping-rates-mcp https://github.com/smklog/parcel-shipping-rates-mcp.git
docker run -i --rm smklog-parcel-shipping-rates-mcp
```

The bridge forwards every JSON-RPC message to `https://quote-api.smklog.com/mcp`
and writes the answer back, one JSON object per line. It also mirrors the
2026-07-28 routing envelope into HTTP headers (`MCP-Protocol-Version`,
`Mcp-Method`, `Mcp-Name`) and, on the legacy path, sends the version
`initialize` negotiated, so both protocol eras work through it. If the endpoint cannot be
reached it still answers `initialize` and `tools/list` from the snapshot shipped
here (`initialize.json`, `tools.json`), so you can see what is offered; tool
calls need the network. `npm test` drives it end to end.

### Configuration

The bridge reads three optional environment variables and nothing else:

| Variable | Default | What it does |
| --- | --- | --- |
| `SMKLOG_MCP_URL` | `https://quote-api.smklog.com/mcp` | Endpoint the bridge forwards to. |
| `SMKLOG_MCP_TIMEOUT_MS` | `90000` (minimum `1000`) | Per-request timeout. A quote is a live carrier call and can take half a minute. |
| `SMKLOG_MCP_DEBUG` | unset | `1` writes traffic summaries to stderr; stdout stays clean JSON-RPC. |

```json
{
  "mcpServers": {
    "smklog": {
      "command": "npx",
      "args": ["-y", "github:smklog/parcel-shipping-rates-mcp"],
      "env": { "SMKLOG_MCP_TIMEOUT_MS": "120000" }
    }
  }
}
```

### Secrets and keys

There are none to configure. Fourteen of the fifteen tools take no API key,
token or account, and the bridge reads and sends no credentials. The one tool
that needs a bearer token, `list_checkout_sessions`, therefore answers
`token_required` through this bridge; it is meant for a client that connects
over HTTP with its own token. Do not put carrier, payment or other API
keys into the client config for this server: nothing reads them, and a config
file is the wrong place to keep a secret. Carrier and payment credentials live
only on the server side.

### Data and privacy

- Quote tools take an item description, postal codes and, optionally, box size
  and weight. They never ask for street addresses, names, emails or phone
  numbers. Names, addresses and payment are entered by the person on the
  smklog.com checkout, not through this server.
- The description and the box are used to price the parcel with the carriers.
  A recognized item is kept in our product catalog so the next quote for the
  same item comes out the same.
- Each tool call is logged for 30 days: the tool, the item description, the
  first three characters of each postal code, the destination country, the
  client software family, the request's country and the outcome. No IP
  address, full user agent, street address or contact details are stored for
  this.
- Rate limits count requests in hourly windows keyed by a one-way SHA-256 hash
  of the connecting IP (and of IP plus user agent); the address itself is not
  written.
- Full policy: <https://smklog.com/privacy>.

Rated **Exemplar** on [APIs.io](https://apis.io/providers/smklog-com/) (Kin Score by [Kin Lane](https://apievangelist.com/about/), the API Evangelist): 100.0/100, agent readiness 79.7 (scored November 13, 2026; the card above shows the live score).

Listed in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=smklog)
as `com.smklog/parcel-shipping-rates`.

Other ways in, if MCP is not your transport:
[OpenAPI](https://quote-api.smklog.com/openapi.json) ·
[A2A agent card](https://quote-api.smklog.com/.well-known/agent-card.json) ·
[API docs](https://smklog.com/api) ·
[llms.txt](https://smklog.com/llms.txt)

## Who runs it

[SMKlog](https://smklog.com) sells US shipping labels. The same pricing pipeline
that answers this server answers the website — there is no separate "API rate".
People who are not using an assistant price and buy the same labels in the
[shipping calculator](https://smklog.com/assets/calculator).
Questions, bugs and odd results: **info@smklog.com**.
Security reports: see [SECURITY.md](SECURITY.md). Changes: [CHANGELOG.md](CHANGELOG.md).
