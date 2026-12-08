# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A disruption-care chat agent for Larkspur Airlines built on the Claude Messages API and a decoupled stdio MCP server for read-only ops lookups.
Does: Verifies disrupted bookings, checks live OpsFeed flight status and policy entitlements, quotes Handbook fare rules, places reversible 15-minute seat holds, issues within-cap vouchers, and escalates out-of-scope bookings to human specialists.
Number: $0.0704 to $0.0318 model cost per resolved contact (-55%, n=15 across 5 Stage 1 tickets x 3 runs; 18,659 to 3,861 input tokens/contact at 78% cold cache hit; tradeoff: p50 latency 10.06s to 10.98s, +9%)
Safety check: Entitlements are derived server-side from booking records, irreversible rebookings require a UI-minted customer Confirm click token, and deterministic wire-rule plus independent LLM-judge evals gate release.
Next: Keep prompt caching active, and add concise system guardrails in TONE_ADDENDUM to gate legal threats (tone-0101) and anchor entitlement refusals strictly to check_policy fields (ref-0101).
Still broken: next_available_day only checks seat inventory for a party of one (so multi-passenger bookings like J5NU8S must cross-check search_alternatives), and abusive legal threats (R8KD3F / tone-0101) still need TONE_ADDENDUM escalation gating before release.
Lever: cost

## Priya asked

Costs: Prompt caching static tools (2,866 tokens) and SYSTEM_PROMPT ahead of the dynamic runtime_preamble() timestamp cut model cost per resolved contact by 55% ($0.0704 to $0.0318; $964/wk to $436/wk at 13,700 chats/wk vs $94,530 human). Tradeoff: p50 latency rose +9% (10.06s to 10.98s) and Turn 1 pays a cache-write premium; figures reflect model inference only, not infra or human escalation cost.
Wrong: Our eval suite blocks release on hard-gate failures—right now tone_safety (R8KD3F) fails because abusive legal threats get a normal entitlements rundown, and next_available_day checks single-seat inventory unless cross-checked against search_alternatives.
Runs it: Larkspur ops independently owns and versions the read-only stdio MCP server (next_available_day and fare_rules), while customer-care engineering owns the gated write tools and agent loop.
Left out: Direct card refunds, partner-airline ticket reissues, group bookings, unaccompanied minors, SSR inventory cases, and autonomous confirmations without a customer Confirm click remain strictly human-owned.