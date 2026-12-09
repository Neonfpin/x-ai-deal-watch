# X AI Deal Watch

A Muse skill that watches X for free AI membership, trial and credit offers — and only notifies you about new ones you can actually claim.

## What it does

- Checks every 10 minutes on the agent's cloud computer (no phone data or bandwidth used).
- Rotates keyword groups across runs (ChatGPT/Claude, Gemini/Grok/Codex, Chinese deal terms like 薅羊毛/白嫖) to keep each run light and avoid hammering any single source.
- Multi-route search: X site search first; if X blocks direct access (403/login wall), falls back to web search for indexed X posts plus Threads/Instagram/Facebook, and logs which routes worked — never claiming full X coverage when direct access failed.
- Dedupes against a seen log, so the same post or program is never pushed twice.
- Verifies every find against the provider's official terms before notifying: residency/region/student/employer eligibility, stacking with existing subscriptions, hidden pay-first gates, card binding and auto-renewal, deadlines and quotas.
- Flags card-binding offers prominently in the notification headline instead of presenting them as simply "free".
- Filters out silently: region-locked offers you cannot meet, LinkedIn/foreign-phone requirements, expired offers, invite-only trials with no public entry, and unverifiable engagement bait.
- Never auto-registers, claims, binds a card, or pays. It asks first.

## Files

- `SKILL.md` — the skill instructions
- `skill.yaml` — skill metadata

## Companion skill

Pairs with [x-offer-eligibility-check](https://github.com/Neonfpin/x-offer-eligibility-check), which verifies a single offer post against official terms and your existing accounts before applying.
