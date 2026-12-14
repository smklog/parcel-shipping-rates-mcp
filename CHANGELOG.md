# Changelog

Versioning: the major and minor numbers follow the hosted server
(`com.smklog/parcel-shipping-rates` in the official MCP registry); the patch
number moves when only this bridge, its snapshots or its documentation change.
The hosted endpoint is updated in place, so a client always talks to the
current server whatever version of the bridge it runs.

## 2026-12-14 — 1.5.3

- The hosted server has two more tools (its own version stays 1.5.0):
  `get_rates_by_speed` (the overnight or two-day services for a parcel already
  quoted, cheapest first, with the carrier's delivery date and hour; it counts
  as a quote) and `get_pickup_options` (the carrier's own pickup and drop-off
  pages for a label that exists; SMKlog books no pickup and charges nothing
  for one).
- A checkout link made from a class quote opens the checkout on that class.
- The thirteen earlier tools are unchanged, in schema and in description.
- Snapshots (`initialize.json`, `tools.json`, `server-card.json`) re-taken from
  the live server; the bridge test expects the fifteen tools. README,
  `GEMINI.md`, `gemini-extension.json` and `SECURITY.md` describe them. The
  bridge itself is unchanged.

## 2026-11-26 — 1.5.2

- The server corrected how it states the window of `request_label_void`: a
  request is accepted while the session is live (30 days from its creation),
  not 30 days from the checkout, which a session never reaches. A request the
  operator could not be told about is now refused (`void_request_failed`)
  instead of being left on file. Snapshots (`tools.json`, `server-card.json`)
  re-taken; README and `GEMINI.md` say the same.

## 2026-11-26 — 1.5.1

- The hosted server has three more tools (its own version stays 1.5.0):
  `list_checkout_sessions` (the checkout sessions created under your OAuth
  client; the one tool that needs a bearer token), `resend_label_email` (the
  label email again, to the buyer's own address) and `request_label_void` (a
  request to void an unused label while its session is live; an operator
  decides it). None of them calls a carrier or spends quote allowance.
- `get_refund_status` reports a void request: `under_review` with the reason
  `void_request`, and `void_requested_at`.
- Snapshots (`initialize.json`, `tools.json`, `server-card.json`) re-taken from
  the live server; the bridge test expects the thirteen tools.
- README, `GEMINI.md`, `gemini-extension.json` and `SECURITY.md` describe the
  new tools and the one tool that takes a token. The bridge itself is
  unchanged: it reads and sends no credentials.

## 2026-11-07 — 1.5.0

- The hosted server is 1.5.0, with five more tools: `get_refund_status`,
  `cancel_checkout_link`, `calculate_billable_weight`,
  `get_holiday_shipping_deadlines` and `get_shipping_restrictions`. None of
  them calls a carrier or spends quote allowance.
- Every tool description is at most 1024 characters and ends with a
  "Parameter rules:" block.
- Snapshots (`initialize.json`, `tools.json`, `server-card.json`) re-taken from
  the live server; the bridge test expects the ten tools.
- README, `GEMINI.md` and `gemini-extension.json` describe the new tools.

## 2026-10-20 — documentation, no version change

- `SECURITY.md`: how to report a vulnerability, scope, supported versions.
- README: configuration of the bridge, secrets (there are none) and what data
  the hosted server keeps.
- This changelog.

## 2026-10-12 — 1.4.2 (README)

- README links the shipping calculator for people not using an assistant.

## 2026-09-28 — 1.4.2

- Parcels only: the README no longer offers freight, pallets or multi-box
  quotes. One box is one label.
- Snapshots (`initialize.json`, `tools.json`, `server-card.json`) re-taken
  from the live server.

## 2026-09-04 — 1.4.1

- Snapshots: each rate carries one checkout total; the fee is itemized only on
  the receipt.

## 2026-09-02 — 1.4.0 (bridge)

- The repository runs as a local MCP server: zero-dependency stdio bridge,
  Dockerfile, `package.json`.
- The bridge mirrors the MCP 2026-07-28 routing envelope into HTTP headers
  (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`).
- CI runs the bridge tests on push, on pull requests and once a day against
  the live endpoint.
- Manifests for editor directories (`.mcp.json`) and the Gemini CLI
  (`gemini-extension.json`, `GEMINI.md`).

## 2026-09-01 — server 1.4.0

- Fifth tool `get_checkout_status`; `create_checkout_link` returns a
  `session_id` and accepts a `quote_id`.
- Every tool description carries its parameter rules and limits.
- DHL Express named where it rates (Germany and Australia).

## 2026-09-01 — server 1.3.0

- Published card, tools and README synced with the live server.

## 2026-08-28 — server 1.2.0

- First public commit: README, live tool schemas, server card.
