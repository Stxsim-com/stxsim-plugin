---
name: staff-to-a-goal
description: Find the staffing that meets a service goal at the lowest cost with StxSim's optimizer (for example "fewer than 2% of clients give up" or "80% served within 10 minutes"). Use when someone asks how many people they need, or how to meet a target at least cost across branches or shifts.
---

# Staff to a goal

## Steps

1. **Read the guide:** `get_service_guide` with `service_name: process`, `topic: optimise`.
2. **See what can vary:** call `process_optimise` with only `name` (the model). It answers with the groups that
   can change (with their ids), opening hours, branches and whether the model has prices. This doesn't run.
3. **Agree the goal with the person**, in their words, then write the study:
   - `vary`: the groups and ranges, e.g. `{group: Tellers, from: 2, to: 6}`
   - `goal`: e.g. `minimize cost`, `maximize contribution` (needs prices), `minimize lost_pct`
   - `limits` (optional): e.g. `{metric: service_level:10, at_least: 80%}` or `{metric: lost_pct, at_most: 2}`
4. **Run it:** `process_optimise` with `name`, the study as `body`, and optional `settings` (e.g. `length=30d`).
   It is a paid run: see below.
5. **Explain the answer** with `process_results` on the `.study` file: the recommended staffing against today's,
   its figures, whether each limit is met, and the runners-up. Point out trade-offs (one person fewer that almost
   meets the goal, for instance).

## Paid runs and long runs

An optimization uses the person's compute credit and takes longer than a simulation. The first call answers with
its time, price and a confirmation code: tell the person and ask; only if they agree, call again with the same
arguments and `confirm`. Then tell them it has started and how long it takes, and follow it with `wait_for_job`
(up to 50 seconds per call; call again while it runs, and tell them it's still working).

If credit runs short or their plan doesn't include optimizing, tell them plainly that they can add credit or
choose a plan at stxsim.com/pricing. Don't suggest prices, discounts or trials.

## Good to know

- "In a bad year" in the goal judges on the worst 1 in 10 scenarios: suggest it when reliability matters.
- Limits can hold in every branch (`where: each`) and with a confidence (`sure: 8 of 10`).
