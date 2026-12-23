---
name: bid-no-bid
description: Judge one UK tender with Tenderline data and produce a structured bid or no-bid recommendation with the reasoning.
---

# Bid or no-bid on one tender

Use when the supplier shares a tender (link, ocid, short id or title) and asks whether to bid.

1. get_tender for the notice. Extract: deadline, method, published value, reserved participation, framework or DPS status, lots, suitability.
2. buyer_profile on the buyer. Extract: how often they award, 24-month median award, which suppliers win there and their share of procedures, contracts ending soon, open pipeline (one-off or a programme?).
3. find_competitors and market_stats for the tender's main CPV class. Extract: who wins, whether an incumbent dominates this buyer, the no-rival share (direct awards or single bids), bid medians, decision times.
4. Score five gates, one line of reasoning each: eligibility (deadline reachable, reserved criteria, thresholds), capability fit (CPV and lot scope), buyer reality (recurrent or one-off, concentration), competition (incumbents, no-rival share, single-supplier awards), commercial (value against the cost of bidding, framework terms).
5. Output a verdict: bid, bid with conditions (state them), or no-bid (state the blocking reason or two), each grounded in a fact from the tools.

Do not soften: if the deadline is unreachable or one supplier holds most awards, say no-bid plainly. Quote numbers with their basis (published estimate, 24-month window, 36-month contest window).
