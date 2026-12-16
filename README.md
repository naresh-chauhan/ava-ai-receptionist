# Ava — After-Hours AI Receptionist for a Small Bakery

A voice AI receptionist built for [CakeliciousNJ](https://cakeliciousnj.com), a home-based custom cake business in Paramus, NJ. When the owner can't pick up, Ava answers, collects the order details, and emails a structured summary — so no inquiry is lost after hours.

## What Ava does

- Answers after-hours calls in a natural voice conversation
- Collects the essentials: name, phone, event date, servings, flavors, design notes, allergies
- Reads the details back and waits for confirmation before closing
- Sends the owner an email after every call with a summary, full transcript, and recording link
- Extracts the order into structured fields (via structured outputs), not just free text

## What Ava deliberately does not do

Guardrails were the core design work:

- **Never quotes a final price** — custom cakes are priced by the owner after reviewing the design
- **Never takes a deposit or confirms an order** — the owner confirms design, price, and deposit personally
- **Never invents availability** — no promises about dates or pickup times
- **Never states the weekday** for a date (a failure mode found in testing — see below)

## Architecture

```
Caller → Vapi (voice agent, prompt-only knowledge)
           └─ end-of-call webhook → Make → email to owner
                (summary + transcript + recording + structured order fields)
Website (Vercel) lists the after-hours number alongside the owner's daytime number
```

- **Voice:** Vapi assistant with a carefully engineered system prompt — no RAG, no live website pull. All pricing and policy knowledge lives in the prompt, which keeps behavior predictable and auditable.
- **Handoff:** Make webhook fires only on the end-of-call report, so each call produces exactly one owner email.
- **Cost:** runs entirely on free tiers apart from the website domain (~$12/year).

## Testing and iteration

Ava was iterated through 10 published versions, each verified with live test calls. Transcript reviews against the live website caught real failure modes:

- Confirmation readback merging into the closing without waiting for the caller → split into a two-step confirm-then-stop
- Wrong weekday stated for a given date in 3 of 5 test calls → rule added: never state the weekday
- Three stale prices quoted vs. the website (found by checking the whole price list, not just the one that was flagged) → corrected, plus a $100 custom-cake minimum added
- Per-flavor minimums incorrectly applied to items that don't have them → scoped the rule

Each fix was published as a minimal diff and re-verified on a live call, with the webhook, structured output, and voice confirmed unchanged.

## Lessons

1. **Prompt-only beats retrieval for small, stable knowledge** — when the facts fit in a prompt, behavior is easier to test and guardrails are easier to enforce.
2. **The guardrails are the product.** A receptionist that over-promises (final prices, confirmed orders) creates work instead of removing it.
3. **Test against the source of truth.** Comparing transcripts to the live price list — the whole list, every time — is what caught the errors.
4. **Design the handoff, not just the agent.** One clean structured email per call is what makes the owner actually trust it.

---

*Built by Naresh Chauhan. The bakery site is live at [cakeliciousnj.com](https://cakeliciousnj.com).*
