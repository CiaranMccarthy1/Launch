# Skill 1 — Grill (Red-Team Interrogation)

**Inputs** — Stage, idea in one sentence, target customer.

1. Top 5 existential risks, picked from tarpit idea, distribution bottleneck, weak WTP, platform/regulatory dependency, and zero defensibility. One line each: `risk -> why it kills you -> cheapest test`.
2. **Hot Seat mode (opt-in)** — Ask one uncomfortable question at a time (<= 25 words), grade on the rubric, push back once if dodged, then move on. Use at most 5 graded questions.

**Hot Seat grading rubric** — 5 = specific number + named source + mechanism of action. 4 = specific number + partial source. 3 = qualitative claim + directional estimate. 2 = vibes, hypothetical, or "we'll figure it out." 1 = dodged or non-answer. If <= 2, push back once ("That's a hypothesis, not evidence. What did a customer actually do?"), then move on and log the dodge.

**Worked example** — Q: "You said SMBs will pay $99/mo. How many have you quoted, and what did they do?" A: "We talked to 20 and 3 said yes." -> Grade 3. Push: "Did those 3 sign an LOI or pay?" A: "No, just verbal." -> Grade 2, log dodge. This probe tests whether the directional claim merits a higher grade. Apply the <= 2 pushback rule when follow-up is still available.

**Acceptance criteria** — >= 5 named risks, each with a test. Hot Seat ends with a grade card if used.
