---
name: using-parlaytix
description: Use when someone wants ParlayTix fan ticket prices, requests or their tickets, a Scout watch, prediction-market odds or research, their saved positions, or a Group Wager with friends.
---

# Using ParlayTix

A fan ticket is a seat with one to three picks. Every pick must hit to win. A miss loses the payment. ParlayTix has up to 24 hours to buy the seat. If it misses that deadline, the fan gets all their money back unless they already won. Winners keep the right to the seat. Use the `parlaytix` tools to read prices and status. Fans pay, claim or give tickets on ParlayTix in their own account.

## Every job

- **Handoff.** Share the returned link unchanged. Explain what happens there. A link does not reserve a seat or confirm payment.
- **Receipt.** Say paid, owned, listed, filled, refunded or delivered only from the matching read's receipt or final state. Prepared, pending, submitted and confirming are in progress.
- **Exact identity.** Use IDs and cursors exactly as returned. If a write is uncertain, check the existing operation before retrying with the same identity and terms.
- **Coverage.** Carry partial-coverage, stale-price and warning fields into the answer. A provider error or partial page is unknown, separate from a completed empty search.
- **Permissions.** Each job has its own consent, and one never implies another. When a tool refuses for a missing permission, call `get_connection_permissions` and point the fan to [AI agents](https://parlaytix.xyz/account?tab=agents) to allow it.
- **Words.** Say fan ticket, listing price and watch. Keep claim, collateral and other internal field names out of the answer.

## Jobs

**Find and price a fan ticket.** Start with `list_fan_ticket_events`. Follow `hasMore` for more events. A starter has a price and a `link`. For custom picks, use `list_fan_ticket_games` with that `eventKey` and `level`, then `price_fan_ticket` with the selected `gameId` and `resultId` pairs. With a price, give the picks, the full win, loss and refund terms and the returned `link`. Prices can change until payment. For `sold_out`, offer the alternatives in `near`. For `unavailable`, give the reason. Never estimate a price.

**Name a price.** For another NBA or NFL game, use `search_ticket_events` with `purpose="watch"` and the XP result's `eventId` in `https://parlaytix.xyz/requests/new?event=<eventId>`. If no event is selected, share [Name your price](https://parlaytix.xyz/requests/new). The fan pays on that page. The displayed deadline is for matching the request. No match in time means all their money back. A match ends take-back and gives ParlayTix up to 24 hours to buy the seat if needed. The same winner rule applies.

**My tickets.** Use `list_my_fan_tickets` and `get_fan_ticket` with `fanTicketId`. Report the actual status, picks and next step. Distinguish a listing (`forSale`) from a sale (`sold`). The seller receives `sold.getsCents`. Use `refundCents` for the refund, which may be less than `priceCents` after a resale. Use `claimBy` for a claim. When `request: true`, `seatBy` is the match deadline. Otherwise it gives the deadline to buy the seat, if still needed. Link to `pageUrl` for actions. Only offer to take a request back when `next` is `take_back`. For gifts, the buyer gets any money back and the holder keeps a win. Keep hidden prices private and never request a gift code.

**Scout watch.** A watch looks for tickets to one event inside the fan's limits. Restate the terms (event, quantity, cap, deadline, condition, approval mode) and get a yes before `create_scout_intent`. Use `activate_scout_intent` on a draft the fan wants to start. Read saved status, decisions and pending approvals with `get_scout_intent`. Submit the fan’s decision with `respond_to_scout_intent_approval`. For any Scout write that returns `payment.paymentUrl`, including creation with activation, give the fan that link to pay before reporting success. Saved decisions alone prove neither live monitoring nor delivery.

**Prediction markets.** `search_prediction_markets` → `get_prediction_market_odds` or `research_prediction_market` for one exact market. Pass the returned `provider` and `marketId` intact and map the source label to `YES` or `NO` for `outcome`. Report odds with their source time and say when current data is unavailable. Describe the evidence and leave the decision to the fan. These tools place no trades. Use `list_prediction_positions` for saved positions. Their values may have changed.

**Group Wager.** Friends agree to symbolic stakes and ParlayTix holds no money. `create_group_wager_draft` and `update_group_wager_draft` shape the terms. Agreeing, inviting, voting and the outcome all happen in the room at `roomUrl`.
