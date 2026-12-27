# The assistant is logged without its text and gated by a committed evaluation run

Every assistant question and MCP tool call is logged in Postgres without any question or answer text. A change to the prompt, the tools or the model can merge only with a passing evaluation run on the owner's computer, because CI cannot run the local model.

Decided in [#70](https://github.com/LorexGitHub/StoreAtlas/issues/70).

## The log

One row per question or MCP call, with its model calls and tool calls:

| Level | Fields |
|---|---|
| Question | id, time, organization, user id, source (assistant or MCP), language, prompt version, total duration, outcome (answered, insufficient data, failed, limit reached) |
| Model call | model name and digest, input tokens, output tokens, duration, error |
| Tool call | tool, dates, matched store and category ids, status (ok, invalid arguments, unknown name, error), duration |

- The prompt version is a hash of the system prompt and the tool definitions, so it cannot be forgotten.
- There is no cost field, as the local model costs nothing. A paid model adds one, worked out from the tokens.
- MCP calls have no model calls, because the client runs its own model.
- Not stored: question text, answer text, tool results, and names the backend could not match. The user id is the only link to a person.
- Rows are deleted after 90 days. No screen shows them in the first version.

## Limits

| Limit | Value |
|---|---|
| Questions being answered at once | 1; others wait |
| Tool calls per question | 5 |
| Retries after invalid tool arguments | 1 |
| Time per question | 120 s |
| Question length | 1,000 characters |
| Earlier questions kept for follow-ups | 5 |

A question that reaches a limit says so. There is no daily quota for a local model. These numbers are starting values, not measured. Limits for public visitors and spending are decided with shipping.

## Evaluation

About 50 questions, half German and half English, with today fixed to 2026-08-31:

- the planted problems, and the traps that must not raise an alert
- each of the five tools, including comparisons and follow-ups
- unknown and ambiguous names
- questions that must be answered with "insufficient data"
- attempts to reach the other organization or a store that is not granted, and instructions hidden in product names

Expected figures come from the generator's answer file, never from the pipeline or the app.

Each question runs three times and passes only if all three pass. Scoring is done by code, with no model as judge:

- the expected tool is called with the expected dates, stores and categories
- the tool result matches the answer file
- the insufficient-data flag is set exactly when expected
- the model's text is in the question's language and states no number that is not in the tool results

## What blocks a change

The evaluation writes a result file holding the prompt version, the model digest and the score per question. It is committed. CI fails when the file does not match the current prompt version and configured model, when fewer than 90% of questions pass, or when any question about access or invented numbers fails.

The tools themselves are tested in CI without a model, including the access rules.

## Considered options

- **OpenTelemetry.** It traces requests across services. There is one backend and one local model, and the log already holds every duration, so it adds a collector and a viewer and no answer we lack.
- **Store the question and answer text.** Helps to debug a wrong answer, but keeps whatever a user types, names included. A wrong answer is reproduced by adding it to the evaluation questions.
- **A model as judge.** Gives different scores for the same answer and needs a second model.
- **Run the model in CI.** GitHub's free runners have no graphics card, so a run would be very slow.

## Consequences

- The result file is produced on the owner's computer, so CI trusts it.
- A new model build under the same name has a new digest and needs a new run.
