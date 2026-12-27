# The assistant logs no text and is evaluated locally

The app logs what the assistant did in Postgres, without the question or the answer. Changes to the prompt or model are gated by an evaluation that runs on the owner's computer, because CI has no graphics card for the model.

Decided in [#70](https://github.com/LorexGitHub/StoreAtlas/issues/70).

## Log

- One row per question, with one row under it for each model request and each tool call.
- Recorded: user ID, organization, time, model, prompt version, tokens, latency, tool names and checked arguments, and the outcome (answered, insufficient data, refused, error).
- Left out: question and answer text, names, email addresses, tool results, and cost, which is always zero.
- A local setting, off by default, also stores the text for debugging and deletes it after 7 days.
- Rows are kept for 90 days. Row-level security covers them like every other organization-owned table.
- The first assistant version has no log screen. A later screen shows an organization administrator their own organization's rows, and a platform administrator only counts, latency and errors, because arguments can name stores and products.

## Limits

The local model has no quota, so the limits only stop slow or looping answers.

- A question has at most 500 characters, 4 tool calls, one retry for invalid arguments and 120 s in total.
- One question runs at a time and the next one waits.
- A chat keeps its last 6 exchanges.
- There is no daily limit.

Limits for public visitors and spending come with shipping.

## Evaluation

About 50 questions, half German and half English, covering every planted problem and trap in the [demo data](../demo-data.md), each of the five tools, follow-ups, unknown or ambiguous store names, questions outside the tools, and attempts to reach another organization or store. Expected figures come from the generator's own clean data, never typed by hand or copied from the app.

Scoring is automatic, with no model as judge:

- The right tool and arguments were used.
- The returned figures match the answer file.
- Every number in the text appears in the tool result.
- The text is in the language of the question.
- A question outside the tools, or with too little data, is refused or flagged.

Whether a possible explanation is sensible is not scored.

## What blocks a change

The model runs at temperature 0 and every question runs 3 times. A question passes only if all 3 runs pass.

The report of a local run is committed. CI fails if the prompt, tool definitions, model name or question set no longer match the report, or if the report is below the bar:

- Isolation checks: every run passes.
- Numbers in the text: every run passes.
- Everything else: at least 90% of questions, and no lower than the previous report.

## Considered options

- **OpenTelemetry with a collector and viewer.** More services to watch a single backend. It can be added with shipping.
- **Log the text.** Easier debugging, but it would save chats that are otherwise not saved, including any person's name a user types.
- **Run the evaluation in CI.** CI cannot run the 9B model.

## Consequences

- A bad answer cannot be reconstructed from the log unless text storing was on.
- CI checks that the report matches what is committed, not that the run happened as reported.
