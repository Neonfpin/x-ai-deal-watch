# X AI membership deal watch

Monitor X for posts about free or discounted AI memberships, trials, credits and programs (ChatGPT Plus/Pro, Claude, Gemini/Google AI Pro, Grok, Codex, API credits), verify each find, and notify the user only about new offers they can actually claim. Runs on the agent's cloud computer every 10 minutes; uses no user device data or bandwidth.

## Cadence and load discipline

- Check every 10 minutes, but keep each run light: rotate keyword groups across runs instead of running every query every time (e.g. ChatGPT/Claude one run, Gemini/Grok/Codex the next, Chinese deal terms the next), so no single source is hammered.
- Look back about 15 minutes (slightly more than the cadence) to avoid gaps; dedupe handles overlap.
- If a source rate-limits or blocks (HTTP 403/429), note it in the log, switch to fallback routes for that run, and do not retry the blocked route repeatedly within the same run.

## Search routes (use several; X often blocks direct access)

- Try X site search (Latest) in the live browser with Chinese and English keywords: 薅羊毛、白嫖、免费领取、免费试用、free trial、free credits, paired with ChatGPT Plus, Claude Pro, Gemini, Grok Ultra, Codex.
- If x.com returns 403 or a login wall, fall back to web search for indexed X posts and deal coverage (browser.search with the same keywords plus x.com), and to social.search on Threads/Instagram/Facebook as a supplement. Record which routes worked and which were blocked; never claim full X coverage when direct access failed.
- Prefer recent posts; note each post's time and link. Only keep finds that can be opened and checked.

## Dedupe

- Maintain `~/workspace/goals/x-ai/hidden_files/seen.md`: append check time, routes used/blocked, every post or program seen, and the reason it was notified or filtered out.
- Never re-notify a post or program already recorded, including ones the user already applied for or abandoned.

## Verify before notifying

- Apply the X offer eligibility check skill: official terms over post claims, residency/region/student/employer requirements, stacking with existing subscriptions, hidden pay-first gates, card binding and auto-renewal, deadline and quota.
- Card-binding flag: if claiming requires binding a card or starting a plan that auto-renews (even with a free first month), say so prominently in the notification headline so the user can decide at a glance. The user has repeatedly declined card-binding offers; never present them as simply "free".
- Filter out silently: region-locked offers the user cannot meet, offers requiring LinkedIn or a foreign phone number, expired offers, invite-only trials with no public entry, and unverifiable engagement bait.

## Notify

- Notify in Chinese only when an offer is new, officially verifiable, likely eligible for the user, and worth claiming. Include the benefit, post link, official verification result, eligibility and card/auto-renewal risks, and deadline; ask whether to apply.
- Never auto-register, claim, bind a card, or pay. Wait for the user's explicit yes, then follow the eligibility-check skill's confirm-and-submit steps.
- When nothing qualifies, stay silent; the seen.md log is the record.
