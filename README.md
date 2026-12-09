# X AI Deal Watch

A Muse skill that watches X for free AI membership, trial and credit offers — and only notifies you about new ones you can actually claim.

## What it does

- Checks every 2 hours on the agent's cloud computer (no phone data or bandwidth used).
- Rotates keyword groups across runs (ChatGPT/Claude, Gemini/Grok/Codex, Chinese deal terms like 薅羊毛/白嫖) to keep each run light and avoid hammering any single source.
- Multi-route search: X site search first; if X blocks direct access (403/login wall), falls back to web search for indexed X posts plus Threads/Instagram/Facebook, and logs which routes worked — never claiming full X coverage when direct access failed.
- Dedupes against a seen log, so the same post or program is never pushed twice.
- Verifies every find against the provider's official terms before notifying: residency/region/student/payment requirements and expiry. Ineligible offers are not pushed as claimable.
