---
name: win-analysis
description: "Map who wins the supplier's market segment: competitors, concentration, pricing context, and how the supplier compares."
---

# Win analysis for a market segment

Use when the supplier asks who their competitors are, who wins a kind of contract, or whether a segment is worth entering.

1. cpv_lookup if no CPV class is known yet.
2. find_competitors for the class. Read the leaderboard: procedures won in the class (the ranking), awards overall, buyer counts, median award, last win dates. Do not rank firms by summed award value: published sums repeat framework ceilings. A stale last-win date means the name has gone quiet, not that the firm is gone.
3. market_stats: awarded procedures, the no-rival share (direct awards or a single bid) against the share with a published bid count above one, bid medians, decision days, SME winners. This is the structural picture: a high no-rival share means a hard entry; many awards with several bidders mean room.
4. supplier_profile on the two or three leaders (pass the key from the leaderboard) most like the supplier: their buyers (overlap with the supplier's targets?), medians, bidding record.
5. Output: the segment's structure in numbers, the three competitors that matter and why, entry difficulty in one sentence, and one action (a buyer to approach, an open tender, or an ending contract).

Label every number with its source (published awards, 36-month contest window, primary-market ranking) and never present a projection as a guarantee.
