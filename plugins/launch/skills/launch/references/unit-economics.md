# Skill 7 — Unit Economics & Runway

1. Label every variable, align periods, and define the acquisition cohort. Use the formulas below. A zero denominator makes a ratio undefined. For nonpositive net burn, report no finite runway under the current burn assumption.
   - `Net burn = cash out - cash in` (monthly cash movements).
   - `Runway (mo) = cash / net burn` (available cash divided by monthly net burn).
   - `Gross margin (GM%) = (rev - COGS) / rev` (revenue and cost of goods sold for the same period).
   - `CAC = fully-loaded S&M spend / new customers` (sales and marketing costs attributable to the acquired customers).
   - `LTV = (ARPU x GM%) / monthly churn%` (monthly average revenue per customer, gross margin as a fraction, monthly customer churn as a fraction, assuming stable inputs).
   - `LTV:CAC = LTV / CAC`. Playbook heuristic targets: > 3 SaaS, > 5 PLG.
   - `CAC payback (mo) = CAC / (ARPU x GM%)`.
   - `NRR = (starting ARR + expansion - contraction - churn) / starting ARR` (annual recurring revenue changes for the starting customer cohort).
2. Playbook heuristics: GM > 70% software/AI-native. Payback < 12 mo SMB, < 18 mo mid-market, < 24 mo enterprise. NRR > 120% B2B.
3. Bear / Base / Bull scenario table. Vary price or churn and show runway and next-round readiness against an explicit, sourced or assumed milestone.
4. Pre-revenue mode: label every input `[ASSUMPTION]` and end with the cheapest test to validate the largest assumption using the hypothesis-mode closing line.
5. Default-alive vs. default-dead: default-dead if **all** hold: runway < 18 mo at current burn, no committed round, growth below the next-round bar. Define that bar with a named metric, measurement period, and sourced or explicitly assumed target. If the bar or measured growth is unavailable, report the default-dead verdict as undetermined. Report mixed cases explicitly. When projecting default-alive, show whether gross profit can cover operating costs before cash runs out without a new round.

**Worked example** — [ASSUMPTION] $80k/mo gross cash out, $20k MRR collected in cash, 75% GM, 3%/mo churn, 20 new customers/mo at $8k S&M, $300k cash. `CAC = $8k / 20 = $400`. [ASSUMPTION] Monthly ARPU is $1,000. `LTV = $1,000 x 0.75 / 0.03 = $25k`. `LTV:CAC = $25k / $400 = 62.5` (audit S&M allocation). `Payback = $400 / ($1,000 x 0.75) = 0.533 mo (~0.5 mo)`. `Net burn = $80k - $20k = $60k/mo`. `Runway = $300k / $60k = 5 months`. **Default-dead** under [ASSUMPTION] no committed round and monthly MRR growth of 5% against a 10% next-round target. Compute monthly MRR growth as `(current MRR - prior month MRR) / prior month MRR`.

**Acceptance criteria** — Every metric has a formula, >= 1 benchmark comparison, and a scenario table.
