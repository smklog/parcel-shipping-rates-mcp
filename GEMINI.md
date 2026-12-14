# SMKlog Parcel Shipping Rates

Fifteen tools on one remote server; fourteen need no credentials:

1. `get_parcel_quote` first. Give the item in plain words (brand and model help),
   the US origin ZIP, and the destination: a US ZIP, or a postal code plus
   `to_country_code` for CA, GB, DE or AU. You get the estimated packed box,
   live carrier rates with transit days, and a `quote_id`. When the person
   names a deadline, `get_rates_by_speed` with that `quote_id` and `overnight`
   or `two_day` lists the faster services, cheapest first; it counts as a
   quote and returns its own `quote_id`.
2. `create_checkout_link` with that `quote_id` to turn the chosen rate into a
   hosted checkout page for the human. Keep the returned `session_id`.
3. `get_checkout_status` with the `session_id` to learn when the human has
   paid and when the label exists; it returns the tracking number at
   `label_ready`.
4. `track_parcel` with a tracking number for scan events on SMKlog labels.
5. `get_price_index` for the monthly reference basket of US parcel prices.

Nine more answer without a carrier call or quote allowance:

- `get_refund_status` with the `session_id`: whether the payment was refunded,
  how much and why. It only reads; unused USPS labels are refunded on their own.
- `cancel_checkout_link` with the `session_id` withdraws a link the human has
  not opened yet; once checkout is open it is refused with `session_in_checkout`.
- `calculate_billable_weight` for the weight carriers bill for a box
  (dimensional weight against actual weight).
- `get_holiday_shipping_deadlines` for the carriers' own send-by dates for the
  2026 winter holidays. Never a guarantee.
- `get_shipping_restrictions` for what SMKlog will not ship and the battery
  rules the checkout applies.
- `list_checkout_sessions` lists the sessions created under your OAuth client.
  It needs a bearer token on the connection and answers `token_required`
  without one.
- `resend_label_email` with the `session_id` sends the label email again to the
  buyer's own address, never one you choose; at most three per order in 24
  hours.
- `request_label_void` with the `session_id` files a request to void an unused
  label while its session is live (30 days from its creation). An SMKlog
  operator decides it; no money moves through the tool.
- `get_pickup_options` with the `session_id`, once the label exists: the
  carrier's own pickup page, its drop-off locator and the tracking number.
  SMKlog books no pickup and charges nothing for one.

Origins are always in the United States. Quotes are limited per hour per
caller; do not loop on the same parcel. Prices are all-in customer amounts.
