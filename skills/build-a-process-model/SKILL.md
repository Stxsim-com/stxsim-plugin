---
name: build-a-process-model
description: Turn a description of how work flows through a business (clients arriving, queues, staff or AI agents doing the work, opening hours, demand) into a StxSim process model, check it and run it. Use when someone describes an operation in their own words and wants to see where people wait, how busy staff are, or what it costs.
---

# Build a process model from a description

StxSim simulates operations: items (clients, patients, orders, tickets) arrive, wait in queues, are worked on by
people or AI agents, and leave. A model is a `.process` file written as YAML.

## Steps

1. **Read the notation first.** Call `get_service_guide` with `service_name: process` and `topic: notation`
   (then `elements` and `distributions` when you need detail). Don't guess the syntax.
2. **Ask only what you need.** Arrivals (how many, when), the steps and how long each takes, who does each step
   and how many of them, opening hours. If the person doesn't know a number, use a sensible estimate and say so.
   A sample may already be close: `process_list` shows their files, including the Sample library.
3. **Write the model** and save it with `process_import`: `name` is the file (e.g. `front-desk.process`),
   `body` is the YAML. The reply lists errors and warnings by element: fix them and import again.
4. **Check it** with `process_check`.
5. **Run it** with `process_simulate` (see "Paid runs" and "Long runs" below).
6. **Explain the results** with `process_results`: lead with what matters to the person (waiting, people who
   give up, how busy staff are, cost), in their words, not the model's.

## Paid runs

A simulation uses the person's compute credit. The first `process_simulate` call doesn't run anything: it
answers with the time, the price and a confirmation code. Tell the person the time and price and ask. Only if
they agree, call `process_simulate` again with the same arguments and `confirm` set to the code.

If they don't have enough credit, or their plan doesn't include it, say so plainly and that they can add credit
or choose a plan on the website, stxsim.com/pricing. Don't suggest prices, discounts or trials.

## Long runs

The run starts in the background and the reply says how long it takes. Tell the person it has started, then call
`wait_for_job` with the job id. It waits up to 50 seconds; while the job is still running, say so and call it
again. When it finishes, read the results.

## Good to know

- Every figure has a ± value (the 95% interval over the scenarios). If two figures overlap, the difference may be
  noise: don't present it as a finding.
- Changing an existing model (`process_import` into a file that exists, `process_set`, `process_undo`)
  overwrites it; a revision is kept. Say what you are about to change before you do.
