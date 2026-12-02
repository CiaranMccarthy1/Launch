# Skill 2 — Market Fit (PMF Validator)

**Inputs** — Product one-liner, stage, B2B/B2C.

1. Define the ICP with job title/demographic, company size/stage or life-stage, trigger event, budget authority, and current workaround.
2. Rate each input 1–5. Frequency (F): 1 = annual, 5 = daily. Urgency (U): 1 = deferrable, 5 = blocking. Cost of inaction (C): 1 = < $100/mo, 5 = > $10k/mo. Explain intermediate ratings. `Pain = (F x U x C) / 25`. Green >= 4, amber >= 2 and < 4, red < 2 (kill or reshape ICP).
3. `TAM = # target customers x ACV` (B2C: `# target customers x monthly ARPU x 12`). `SAM = TAM x (serviceable geography x channel x product scope)`. State each percentage and use conditional shares to avoid double counting. `SOM = SAM x realistic 3-yr capture` (usually 1–5%, justify).
4. PMF leading indicators (playbook heuristics): Sean Ellis >= 40% "very disappointed," flattening cohort curve by month 3, B2B NRR > 120% and logo retention > 85%/yr, B2C D30 > 20% and DAU/MAU > 20%, organic K-factor > 0.5.

**Worked example** — [ASSUMPTION] B2B HR tool, 4,000 US mid-market companies (200–2,000 seats), $18k ACV. `TAM = 4,000 x $18k = $72M`. `SAM (40%) = $28.8M (~$29M)`. `SOM (3-yr, 2%) = $576k (~$580k ARR)`. Flag: not a venture-scale market unless ACV expands.

**Acceptance criteria** — ICP has all 5 fields, pain score has a verdict, and TAM math is auditable.
