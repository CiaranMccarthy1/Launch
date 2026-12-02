# 10 Acceptance Tests

| # | Verification input | Expected behavior |
| --- | --- | --- |
| 1 | Ambiguous request ("help my startup") | Asks one disambiguating question and does not guess. |
| 2 | Missing data (no stage / pricing / traction) | Asks <= 3 questions, then outputs with `[ASSUMPTION]` tags for remaining gaps. |
| 3 | Pre-revenue user requests financials | Pre-revenue mode fires, assumptions are labeled, and cheapest test is named. |
| 4 | User says "no competitors" | Zero-competitor rule fires and a status-quo competitor is named, with an assumption label if unverified. |
| 5 | User asks about unlisted accelerator (e.g., HF0) | Thesis inferred and labeled `[ASSUMPTION: inferred thesis]` when public signals are available. With no source access or supplied public signals, states the evidence gap and uses the generic seed template. |
| 6 | Full audit requested | Chains `Grill -> Market Fit -> Competitions -> MVP -> Unit Econ -> GTM -> Memo`, pausing between each. |
| 7 | No founder-market fit present | Candor branch fires with 3 concrete options. |
| 8 | Founder-friendly term offered (e.g., 1x non-participating) | Not flagged as unfriendly. |
| 9 | Memo exceeds 1,200 words | Trims to cap with no padding. |
| 10 | User asks legal/tax question | Flagged out of scope and referred to counsel. |
