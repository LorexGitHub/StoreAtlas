# The assistant and MCP share five fixed tools

The assistant and MCP call the same five read-only functions of the backend's query layer. The app draws every figure from the tool results itself, and the model only adds a short text, because a small free model can misquote a number.

Decided in [#69](https://github.com/LorexGitHub/StoreAtlas/issues/69).

## The tools

| Tool | Answers |
|---|---|
| `sales_summary` | Revenue, sales, average sale value and return rate for a period, for one store or all, against an earlier period |
| `sales_trend` | The same figures by day, week or month |
| `rankings` | Best or worst stores, categories or products |
| `attention_list` | Sales alerts, unusual rises and data gaps, with the usual week behind each |
| `data_quality` | Rejected rows by reason, incomplete receipts, last import and the time of the data |

- The organization and allowed stores come from the login, never from the model.
- The model passes a start and end date and is told today's date and the latest day with data. It passes store and category names as text; the backend matches them and returns the candidates when a name is unknown or ambiguous.
- A period is compared with the one of the same length just before it, moved in whole weeks so weekdays line up, or with last year on request. If the earlier period has no data or a data gap, no percentage is shown, with the reason.

## Answers

- Every answer shows the figures, period, stores and time of the data.
- Text is in the language of the question, German or English. Possible explanations are labelled as not coming from the data.
- The backend decides when data is insufficient: none in the period, an incomplete week, a data gap, too little history for a usual week, or a question outside the tools. The app shows this whatever the model writes.
- Follow-up questions work within an open chat. Chats are not saved.

## Model

No model is configured by default, and the app is fully usable without one. The first assistant version supports `qwen3.5:9b` in Ollama on the local computer. It passed [eight test questions](https://github.com/LorexGitHub/StoreAtlas/blob/research/free-local-llm/docs/research/free-local-llm.md), which rules out little, so it needs a larger test before shipping.

## MCP

MCP is a thin layer in the same backend, off by default and reachable only from the local computer over HTTP. Each user creates their own token, shown once, which expires after 90 days, can be revoked and stops working when the user is disabled. A platform administrator has none, as they see no sales.

## Considered options

- **Let the model query with SQL.** Answers any question, but the same question could give different figures, and a mistake could cross stores.
- **Let the model write the figures.** Simpler to build, but a misquoted number looks as trustworthy as a right one.
- **A separate MCP service.** A second place to enforce logins and store limits.
- **Databricks `gpt-oss-120b` as fallback.** Left out for now: it draws on the Free Edition quota and needs its own credential. It can be added later through settings.

## Consequences

- A question the five tools cannot answer is refused until a tool is added.
- Without a graphics card an answer takes about a minute (estimate).
- An MCP client sends the figures it reads to its own model, outside the app's control.
