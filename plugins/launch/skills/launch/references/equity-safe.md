# Skill 11 — Equity, SAFE & Term Sheet Decoder

1. Model the co-founder split, option pool, and post-money SAFE caps in a cap table with exact ownership at Seed and Series A for the stated inputs. Identify existing holders, fully diluted share counts, SAFE conversion terms, pool top-ups, priced-round pre-money and proceeds, and pro rata participation. Apply actual terms or tag scenario assumptions. Compute `ownership = holder fully diluted shares / total fully diluted shares` and reconcile each cap table to 100% before rounding.
   - `Post-money SAFE ownership = investment / post-money valuation cap` for a cap-based conversion on the applicable pre-priced-round capitalization. Model subsequent round dilution and any different conversion price explicitly.
   - Option pool shuffle: `Effective pre-money for founders = pre-money - pool`. `Founder % post-round = (pre-money - pool) / (pre-money + round)` when founders own all legacy equity and pool is the dollar value carved out of pre-money. [ASSUMPTION] Example: pre $8M, round $2M, pool 15% of pre-money [$1.2M] -> founder % = `($8M - $1.2M) / ($8M + $2M) = 68%`, not 80%. If the percentage is a post-close target or existing holders own equity, solve with the full cap table.
2. Review all 10 red flags in plain English. For each, report present, absent, or unknown, and state the consequence where applicable.

| Term to review | Plain-English consequence |
| --- | --- |
| 1. Participating preferred (> 1x) | Investor collects the preference and can also share the remaining proceeds. Review participation independently of the preference multiple. |
| 2. Full-ratchet anti-dilution | A down round can reprice the protected investor's entire position and dilute unprotected holders. |
| 3. Liquidation preference > 1x | Investors can take more than their invested capital before common holders get proceeds. A 1x non-participating preference alone does not trigger this flag. |
| 4. Missing 4-yr vest / 1-yr cliff | A departing founder may keep a large stake before earning it through continued work. |
| 5. No pro-rata rights | The relevant holder may be unable to maintain their percentage in a future round. Identify who lacks the right and whether that harms founders in context. |
| 6. Investor-majority board at Seed | Investors can control ordinary board votes. |
| 7. Aggressive operational vetoes | Routine hiring, spending, or commercial decisions may require investor approval. |
| 8. Reverse vesting without acceleration on change of control | Founders may lose unvested shares after an acquisition, depending on continued service and termination terms. |
| 9. Missing MFN on stacked SAFEs | Earlier holders may miss improved later terms, complicating negotiations. Check who benefits or bears costs in context. |
| 10. 409A / QSBS compliance gaps | Valuation and eligibility issues can affect option pricing or tax treatment. Refer to qualified counsel or a CPA. |

**Worked example** — [ASSUMPTION] 50/50 split with no vesting. A co-founder leaving in month 3 keeps 50% dead equity. Flag for counsel before signing and model a 4-yr vest with a 1-yr cliff. Under that scenario, departure before the cliff leaves 0% of the grant vested.

**Acceptance criteria** — Cap table shows numbers, all 10 red-flag terms are reviewed, and every flag has a plain-English consequence.
