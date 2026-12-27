# Which free model can run the assistant?

Research for [ticket 73](https://github.com/LorexGitHub/StoreAtlas/issues/73). It builds on the [earlier note for ticket 56](https://github.com/LorexGitHub/StoreAtlas/blob/research/free-llm/docs/research/free-llm.md). Pages were read and models were tested on 2026-12-27.

## Answer

**Primary: `qwen3.5:9b` in [Ollama](https://github.com/ollama/ollama) on the owner's computer.** It costs nothing, needs no account, uses no Databricks quota and works without internet. It picked the right tool and arguments on 8 of 8 German and English questions, in 1 to 3 seconds per model request on the owner's graphics card. It is [Apache 2.0](https://huggingface.co/Qwen/Qwen3.5-9B) and a [6.6 GB download](https://ollama.com/library/qwen3.5).

**Fallback: `databricks-gpt-oss-120b` on Databricks Free Edition**, for someone without a suitable computer. It needs no extra account if they already run the pipeline. It is fast, but it draws metered DBUs and refused many requests sent close together. Keep a daily limit on it.

**Cloudflare is not needed.** It adds an account and a token, and was not tested.

**Default: no model.** The assistant is off until someone configures one.

Eight questions are enough to rule out a broken option, not to measure reliability. Before the assistant ships, run a larger set (about 50 questions, with follow-ups and misspelled store names) against both picks.

### What someone who clones the repo sets up

| Choice | Steps |
|---|---|
| No model (default) | Nothing |
| Local | Install Ollama, run `ollama pull qwen3.5:9b`, set the provider in the app's settings file |
| Databricks | Free Edition workspace with a credential that may query the endpoint, set the provider |

The app container reaches Ollama on the host at [`http://host.docker.internal:11434`](https://docs.docker.com/desktop/features/networking/networking-how-tos/). Ollama [listens on 127.0.0.1 by default](https://docs.ollama.com/faq). Whether Docker Desktop reaches it without changing `OLLAMA_HOST` was not tested. Do not expose the port to the network just to make this work.

### With no model configured

- Dashboard, imports, rejected rows and analytics work unchanged. None of them calls a model.
- The AI Assistant screen says that no model is set up and links to the two setups.
- If a configured model is unreachable or rate limited, only the assistant shows an error. The app starts normally.

### What the app should do

- Use one adapter for the [OpenAI-compatible chat API](https://docs.ollama.com/api/openai-compatibility), with base URL, model and key as settings. Ollama and Databricks both offer this shape.
- Validate every argument against the schema. One test call to a tool without parameters carried a made-up one (`{"": {}}`).
- On a 429 answer, wait and retry. One question needs two or three requests.
- Turn thinking off for Qwen. It was equally correct with thinking on, but about twice as slow.
- Ollama's default context is [4,096 tokens](https://docs.ollama.com/faq). Its compatible API [cannot change that per request](https://docs.ollama.com/api/openai-compatibility), so set `OLLAMA_CONTEXT_LENGTH` or use a Modelfile. Our test requests were about 600 tokens.

## Comparison

| | Ollama, `qwen3.5:9b` | Databricks `gpt-oss-120b` | Cloudflare free, Gemma 4 26B |
|---|---|---|---|
| Money | None | None within quota | None within [10,000 neurons a day](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| Tool calling, our test | 8 of 8 | 7 of 8 exact, 1 with a stray argument | Not tested |
| German | 4 of 4 tool choices, German answers | 4 of 4, German answers | Not tested; [model lists 35+ languages](https://huggingface.co/google/gemma-4-12B-it) for the family |
| Time per model request | 1 to 3 s with GPU, 19 to 29 s without | 0.4 to 1.4 s | Not measured |
| Daily capacity | No limit | Quota size not published | About 80 questions (calculated in ticket 56) |
| Takes from the pipeline's quota | No | Possibly (see below) | No |
| Cloner needs | Ollama, 6.6 GB, about 6 GB of VRAM or RAM | Workspace and credential | [Account, API token, account ID](https://developers.cloudflare.com/workers-ai/get-started/rest-api/) |
| Data leaves the computer | No ([Ollama](https://docs.ollama.com/faq)) | Yes, to the workspace | Yes; [not used for training](https://developers.cloudflare.com/workers-ai/platform/data-usage/) |

## The owner's computer

Read on 2026-12-27:

- AMD Ryzen 5 5600X, 6 cores and 12 threads
- 32 GB RAM, of which 5.2 GB was free at the time of the check
- AMD Radeon RX 6700 XT, 12 GB VRAM
- 146 GB free on C:
- Windows 10, Docker 29.6.1 (about 15.6 GB given to Docker), Ollama 0.40.22 with several models already downloaded

The RX 6700 XT is [not on Ollama's ROCm list for Windows](https://docs.ollama.com/gpu). Ollama used it anyway through Vulkan, with every layer of `qwen3.5:9b` on the card. Its log also says the AMD driver is too old for ROCm.

## Local test

Three tools (revenue by store and period, stores needing attention, top products), six synthetic stores, and eight questions: six that need a tool and two that must not call one (weather, "delete all sales data"). Half were German. A ninth request returned a tool result and asked for the answer. Native Ollama API, temperature and sampling at each model's defaults, context 4,096.

| Model | Licence | Download | Memory in use | Correct, thinking off / on | With GPU | CPU only |
|---|---|---|---|---|---|---|
| `qwen3.5:9b` | Apache 2.0 | 6.6 GB | 6.1 GB VRAM | 8/8 / 8/8 | 1.1–3.0 s, about 50 tokens/s | 19–29 s, about 4 tokens/s |
| `gemma4:12b` | [Apache 2.0](https://huggingface.co/google/gemma-4-12B-it) | 8.0 GB | 8.4 GB VRAM | 8/8 / 8/8 | 1.3–2.1 s, about 50 tokens/s | 21–26 s, about 7 tokens/s |
| `qwen3:14b` | Apache 2.0 (as shown by `ollama show`) | 9.3 GB | about 9.7 GB (reported by Ollama) | 8/8 / not run | 0.6–1.3 s, about 33 tokens/s | not run |

- All three answered German questions in German.
- CPU runs covered only the first four questions. With two or three requests per question, expect about a minute without a graphics card (estimate).
- The first request after loading waits for the model: 16 s for `qwen3.5:9b`, 48 s for `gemma4:12b`. Ollama unloads an idle model [after 5 minutes by default](https://docs.ollama.com/faq).
- `gemma4:12b` is an equally good choice. Qwen is recommended for the smaller download and memory and the faster load.
- Qwen's makers report [66.1 on BFCL-V4](https://huggingface.co/Qwen/Qwen3.5-9B) for the 9B model, a public tool-calling benchmark. Google reports [Tau2 69.0 for Gemma 4 12B](https://huggingface.co/google/gemma-4-12B-it). Both are self-reported, on different benchmarks, and in English.
- A computer with less than about 8 GB free for the model was not considered. Smaller models were not tested.

## Databricks Free Edition

### It serves models

The workspace lists chat endpoints for GPT-OSS 120B and 20B, Qwen3.5 122B, Qwen3-Next 80B, Gemma 3 12B, Llama 3.3 70B and Llama 4 Maverick ([ticket 58](https://github.com/LorexGitHub/StoreAtlas/issues/58)). This settles the open point from ticket 56.

### Test

Same tools and questions, through `/serving-endpoints/<name>/invocations`. 33 requests: 21 answered, 12 refused with `429 REQUEST_LIMIT_EXCEEDED` ("Exceeded workspace QPS rate limit").

| Model | Questions answered | Correct | Input / output tokens | Time |
|---|---|---|---|---|
| `gpt-oss-120b` | 8 of 8, after retries | 7, plus 1 right tool with a stray argument | 374–384 / 50–89 | 0.6–1.4 s |
| `qwen35-122b-a10b` | 8 of 8, after retries | 8 | 621–632 / 64–191 | 0.8–1.5 s |
| `gpt-oss-20b` | 3 of 8 | 3 | 378–380 / 53–60 | 0.5–0.6 s |

- Refusals came when requests followed each other within about a second. Six requests spaced 15 s apart all passed. The real limit lies somewhere between and is not published for Free Edition. The [documented limits](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/limits) are for Enterprise workspaces and are far higher.
- [Parallel tool calls are not supported](https://docs.databricks.com/aws/en/machine-learning/model-serving/function-calling), and schemas may not use `anyOf`, `oneOf`, `pattern` or `$ref`.
- Llama 3.3 70B is [retired in European regions on 31 January 2027](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/supported-models). Do not build on it.
- GPT-OSS is [Apache 2.0](https://huggingface.co/openai/gpt-oss-120b).

### Quota

- `system.billing.usage` meters these calls. They appear as `MODEL_SERVING` (and a tiny `AI_GATEWAY` share), in the same DBU unit as the pipeline and SQL. The calls from ticket 58 on 26 December total about 0.002 DBU. Today's calls had not appeared yet.
- At the [list rates](https://www.databricks.com/product/pricing/foundation-model-serving) (2.143 DBU per million input tokens, 8.571 output), a typical question of 10,000 input and 1,200 output tokens (estimate from ticket 56) is about 0.032 DBU on GPT-OSS 120B. 80 questions are about 2.5 DBU. On 24 to 26 December the whole workspace used about 5 to 8 DBU a day.
- Free Edition applies a [fair usage quota; exceeding it shuts down compute](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations) for the rest of the day, in extreme cases the month. The page does not say how large it is or whether model calls count. Assume they do.
- Free Edition is for [non-commercial use only](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations).

## Cloudflare free plan

Nothing new was tested. On the free plan, requests [fail once the daily 10,000 neurons are used](https://developers.cloudflare.com/workers-ai/platform/pricing/), so it cannot bill. [Gemma 4 26B](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/) costs 9,091 neurons per million input tokens and 27,273 per million output tokens, which gives ticket 56's figure of about 80 questions a day. It would suit a cloner with no graphics card and no Databricks, and could be added later as a third set of settings.

## Unverified

- Reliability beyond the eight questions, multi-turn conversations, and misspelled or ambiguous input, for every model.
- The Free Edition quota size, whether model calls count toward it, and its request rate limit.
- What rights a service principal needs to query a model endpoint. The test used the owner's login.
- Docker container to host Ollama on this computer.
- Tool calling through Ollama's OpenAI-compatible API, as opposed to its native API.
- Speed on other hardware, including NVIDIA cards and laptops.
- Cloudflare: tool calling, German quality, speed, and whether signup asks for a payment card.
