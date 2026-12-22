---
name: find-the-bottleneck
description: Find where and why work piles up in a StxSim process model, and test a fix before anyone makes it. Use when someone asks why clients wait, which step slows everything down, or what a change (one more person, longer hours, a faster step) would do.
---

# Find the bottleneck and test a fix

## Steps

1. **Find the model.** `process_list` shows the person's files and the Sample library. If there is no model yet,
   build one first (the build-a-process-model skill).
2. **Read the latest run** with `process_results` (`name` is the model or a `.results` file). If there is no run
   yet, run it with `process_simulate` (paid: see below). For every figure, `format: json`.
3. **Find the bottleneck:** the step where queues are longest, waits are highest or people give up, and whose
   workers are busiest (above about 85% busy, queues grow fast). Read `get_service_guide` with
   `service_name: process`, `topic: results` if a figure is unclear.
4. **Propose one change** that targets it: one more person in that group, longer hours, a faster step, a different
   split of work. Say what you will change, then make it as a copy so the original stays as it is: `process_set`
   with `changes` like `workers.Tellers=4 --copy` (read `topic: changes` for the forms).
5. **Run the copy** and **compare** with `process_compare` (`runs`: `before.results vs after.results`). Report
   the change in waiting, people lost and cost, with their ranges, and whether it pays off.

## Paid runs and long runs

Each simulation uses the person's compute credit. The first `process_simulate` call answers with its time, price
and a confirmation code: ask the person, and only if they agree call again with `confirm`. Then tell them it has
started and follow it with `wait_for_job` (up to 50 seconds per call; call again while it runs).

If credit runs short or their plan doesn't include something, tell them plainly that they can add credit or
choose a plan at stxsim.com/pricing. Don't suggest prices, discounts or trials.

## Good to know

- A difference smaller than the ± ranges may be noise: say so, or suggest more scenarios (`settings:
  replications=50`).
- Never change the person's original model without asking; work on copies.
