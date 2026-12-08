# Client review: Larkspur disruption-care agent

**To:** Independent Build  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-08 15:10

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py hold_seat (73 chars) and send_confirmation (71 chars) still carry one-line descriptions, shorter than every other tool by about 140 characters.**

hold_seat reads "Place a 15-minute hold on one alternative. Reversible. It simply expires." and send_confirmation reads "Send the customer a written confirmation of what was just done. Benign." Neither says when to call it or what the argument values mean. The committed wire run never called either one, so nothing in the repository shows how the model chooses between them.

Run python3 run.py --show-tools and paste the hold_seat and send_confirmation entries as they print, then run python3 run.py --all --trace and list which PNRs reach hold_seat.

**2. agent.py run_agent() now appends response.content to messages and drops the answer variable; the diff shows this is a fix to the loop, with no run proving it.**

Before your change the assistant turn was stored as text_of(response), which strips tool_use blocks. Your diff stores response.content and returns text_of(response) after the loop. The one committed wire run in readout-trace.json has 5 API turns and 5 tool calls on one booking, and no before-trace exists in the material.

Run python3 run.py --all --trace and paste the totals footer, so the loop change is shown across every booking shape.

**3. agent.py run_agent() omits tools on the final allowed turn, after MAX_TOOL_CALLS = 8, with no run in the repository that reaches turn 8.**

Your diff sets call_kwargs["tools"] = tools only when turns < MAX_TOOL_CALLS. On turn 8 the model is called with no tools and returns whatever text it has. The committed trace stops at 5 turns. Nothing shows what a customer sees when a booking needs more than 8 calls, and the escalate_to_human path is unavailable on that last call.

Run python3 run.py --all --trace and paste the turn count for every booking, naming any that reaches 8.

**4. No evals/cases.json exists, and verify.py gates banked in readout.html (1.2, 1.3, 1.4, 2.1, 2.2) are the only pass evidence for 5 of the 7 gate ids.**

Gates 3.1 and 4.1 are not banked. EXTRA_TOOLS is 0, LOCAL_TOOLS has no executors, and TONE_ADDENDUM is 0 characters, so the build runs on the shipped system prompt and nine tools. The banked block lists Tobias Rieper and a 2026-12-08T15:09:39 timestamp and no pass counts per booking.

Run python3 eval_harness.py and paste the full output, then python3 verify.py 3.1 and python3 verify.py 4.1.

**5. readout-trace.json shows 21741 tokens in, 1149 out, prompt caching 0 read and 0 written, in 12.7s, so Priya's model question has a cost baseline of one booking.**

The 21741 input tokens come from five turns that each resend the system prompt and nine schemas. agent.py has no cache_control anywhere, so the hit ratio is None. A bigger model sends the same 21741 tokens at a higher rate, and the schema tokens do not change with the model. Nobody has measured what a stronger model changes that the tool descriptions and the loop do not.

Run python3 run.py --tool-tax and paste its output, then python3 bench.py --label before --stage 1 --runs 3 so a before number exists.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (246 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
