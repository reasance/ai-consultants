# Model reference: Artificial Analysis Intelligence Index v5.1

Generated from controller-models; snapshot 2026-12-22. Each score belongs to its measured effort and benchmark revision.

| Model | Measured effort | Index v5.1 | AA USD/task | Serving evidence |
|---|---|---:|---:|---|
| Claude Opus 5.6 | max | 65 | $11.56 | API / Claude Code >=2.1.354 |
| Claude Opus 5.6 | xhigh | 62 | $3.48 | API / Claude Code >=2.1.354 |
| Claude Opus 5.6 | high | 61 | $2.20 | API / Claude Code >=2.1.354 |
| Claude Opus 5.6 | low | 59 | $1.44 | API / Claude Code >=2.1.354 |
| Claude Opus 5.6 | medium | 59 | $1.62 | API / Claude Code >=2.1.354 |
| Claude Sonnet 5.6 | max | 59 | $7.89 | API / Claude Code >=2.1.354 |
| Claude Sonnet 5.6 | xhigh | 57 | $2.83 | API / Claude Code >=2.1.354 |
| Claude Sonnet 5.6 | high | 54 | $1.42 | API / Claude Code >=2.1.354 |
| Claude Sonnet 5.6 | medium | 49 | $0.74 | API / Claude Code >=2.1.354 |
| Claude Sonnet 5.6 | low | 46 | $0.56 | API / Claude Code >=2.1.354 |
| Kimi K3.2 Flash | default | 43 | unknown | Kimi Code subscription, unnamed AA effort |
| Muse Ember 1.1 | max | 37 | $0.09 | Meta API / Muse Code |
| Muse Ember 1.1 | xhigh | 35 | $0.07 | Meta API / Muse Code |
| Muse Ember 1.1 | high | 34 | $0.06 | Meta API / Muse Code |
| Gemini Helium | xhigh | 55 | $3.80 | Google API and exact agy IDs |
| Gemini Helium | high | 50 | $2.28 | Google API and exact agy IDs |
| Gemini Helium | medium | 40 | $0.91 | Google API and exact agy IDs |
| Gemini Helium | low | 25 | $0.21 | Google API and exact agy IDs |
| Gemini Helium | minimal | 21 | $0.15 | Google API only |
| DeepSeek V4.1 Flash 1214 | max | 38 | $0.97 | registered transports |
| DeepSeek V4.1 Flash 1214 | high | 36 | $0.96 | registered transports |
| Mistral 5 Flash | max | 37 | $0.99 | Mistral API preview |
| Mistral 5 Nano | max | 33 | $0.58 | Mistral API preview |
| Muse Glimmer 1.5 | xhigh | 31 | unknown | Self-hosted weights, benchmark only |
| GPT-6.3 Astra | max | 61 | $8.06 | registered transports |
| GPT-6.3 Astra | xhigh | 59 | $3.37 | registered transports |
| GPT-6.3 Astra | high | 58 | $2.39 | registered transports |
| GPT-6.3 Astra | medium | 54 | $1.20 | registered transports |
| GPT-6.3 Astra | low | 39 | $0.41 | registered transports |
| Claude Fable 5.2 | max | 62 | $32.63 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | xhigh | 59 | $18.26 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | high | 58 | $11.00 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | medium | 54 | $4.61 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | low | 51 | $3.74 | API / Claude Code >=2.1.321 |
| Gemini 4 Neon | xhigh | 59 | $7.52 | available |
| Gemini 4 Neon | high | 57 | $4.39 | available |
| Gemini 4 Neon | medium | 51 | $2.18 | available |
| Gemini 4 Neon | low | 39 | $1.02 | available |
| Gemini 4 Carbon | high | 55 | $8.80 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Carbon | medium | 53 | $7.53 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Carbon | low | 50 | $8.01 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Hydrogen | xhigh | 50 | $3.61 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | high | 47 | $2.17 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | medium | 36 | $0.90 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | low | 22 | $0.41 | agy IDs locally observed / API |
| Qwen4 Max | default | 39 | $3.72 | Token Plan API and Qwen Code CLI checked; CLI identity requested-only |
| GLM-5.4 | max | 37 | $6.62 | registered transports |
| GLM-5.4 | low | 27 | $3.47 | registered transports |
| MiniMax-M4 | max | 43 | $1.91 | registered transports |
| MiniMax-M4 | low | 37 | $1.49 | registered transports |
| Qwen4 35B A3B | xhigh | 24 | $0.71 | registered transports |
| Qwen4 35B A3B | non-reasoning | 14 | $0.94 | registered transports |

## Integration decision

Google economy uses Helium/medium, standard high, premium and the default maximum xhigh. Carbon/high is an explicit CLI-only maximum option: set GEMINI_FRONTIER_CLI_MODEL=gemini-4-carbon-high and GEMINI_USE_API=false before selecting max_quality. It is never selected automatically and an unavailable model fails before dispatch. Claude uses Opus 5.6 at xhigh for premium, max for maximum and high for standard. Qwen uses final qwen4-max for default/premium and maximum (xhigh); Flash stays standard/economy. QWEN3_* names remain compatible. The API defaults to QwenCloud Token Plan OpenAI compatibility; no preview or pay-as-you-go substitution occurs. Active model pins and explicit efforts stay user-owned.

## Provider contracts

Claude Code 2.1.354 introduced [Opus and Sonnet 5.6](https://code.claude.com/docs/en/model-config). Both use always-on thinking. Use the exact IDs `claude-opus-5-6` and `claude-sonnet-5-6` for reproducible selection. Claude 5.5 and Fable remain explicit options.

[Kimi K3.2 Flash](https://www.kimi.com/code/docs/en/kimi-code/models.html) uses `kimi-code/k3.2-flash` with low, high or max on eligible accounts. AA does not name its effort. [Muse Ember 1.1](https://dev.meta.ai/docs/muse-ember) uses `muse-ember-1.1` on Meta API and Muse Code.

Fable 5.2 uses `claude-fable-5-2`, adaptive thinking always on, and low/medium/high/xhigh/max effort (API default high). Claude Code requires version 2.1.321 or later and an eligible plan or usage credits. Standard API token rates are $8 input / $40 output per million; fast mode costs $16/$80 and is not enabled by this integration. Fable 5.1 remains a supported explicit choice. AA labels its Fable measurements Default Fallback; this does not authorize local silent fallbacks or additional model calls.

Google made `gemini-4-carbon` publicly available on November 10. Only the separate cyber-permissive variant remains allowlisted. The standard model supports low/medium/high thinking, default medium. A high benchmark score therefore requires explicitly requesting high. Google documents agy IDs gemini-4-carbon-low/medium/high. Carbon requires an enabled Ultra/Enterprise account. All three IDs appeared in the local agy 1.6.2 inventory (December 22, 2026). The integrations check the exact requested ID and fail without a substitute.

Gemini Helium is the preferred Google model. The API accepts minimal, low, medium, high and xhigh. Antigravity uses the four exact IDs from `gemini-helium-low` through `gemini-helium-xhigh`. Standard API rates are $1.50 input and $7.50 output per million tokens. [Google pricing](https://aistudio.google.com/docs/pricing#gemini-helium)

DeepSeek serves revision 1214 through `deepseek-flash`. Mistral 5 Flash and Nano are API previews. Their benchmark setting is max. Muse Glimmer 1.5 is a self-hosted model with a benchmark entry and unknown cost. [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing/) · [Mistral](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview) · [Meta](https://dev.meta.ai/docs/muse-glimmer)

Hydrogen uses gemini-4-hydrogen on the API and exact level IDs gemini-4-hydrogen-low/medium/high/xhigh on agy. It defaults to high, supports all four thinking levels, and costs $1.50/$7.50 per million input/output tokens at standard API rates. These rates estimate CLI equivalents, not subscription invoices. Argon and Flash stay selectable.

Carbon has a unified 1,048,576-token input/output window. Foreground generation supports up to 65,536 output tokens when streaming and 32,768 when non-streaming in the Cloud contract. These provider API limits are not agy CLI output limits. ai-consultants keeps a configured 32,768-token API budget; Carbon remains CLI-only here. Long decode needs continuation or background support and is not enabled by these integrations. Do not send thinking_budget or MINIMAL; sampling overrides are ignored. Explicit context caching is unsupported.

Argon and Carbon standard API input/output prices are $4/$20 per million tokens from December 1, 2026. The introductory $2/$10 rates ran through November 30. Thinking tokens count as output. AI Consultants uses list rates for conservative estimates. The Delegation Kit catalog uses the rate in effect at generation time. Antigravity subscriptions have separate billing.

Qwen4 uses final `qwen4-max`; `qwen4-max-preview` is separate. The final model supports low/high/xhigh thinking (default high), 1,000,000 total context tokens, and up to 262,144 combined thinking and answer tokens (131,072 output without thinking). The maximum thinking-mode input is 983,616 tokens. OpenAI max_tokens and max_completion_tokens both cap thinking plus answer. Do not reuse the preview model's 393,216-token limit or its effort defaults.

The November 16 authenticated QwenCloud Token Plan request returned HTTP 200, PONG and provider-reported qwen4-max in 4.03 seconds, with thinking disabled and no retries or fallback. This establishes account access on that API, not CLI compatibility or coding quality. AA reports one default variant in the table above. Its effort is undisclosed, so named high and xhigh profiles lack an effort-matched score and an automatic tier.

A separate November 16 check through bottega-kit's actual Claude harness and the QwenCloud Anthropic endpoint used final qwen4-max with requested high effort. It returned the exact hidden code and all five paragraphs in 13.5 seconds, with provider-reported qwen4-max. Claude reported 257 output tokens and no thinking tokens for this short extraction. Its displayed USD 0.0353435 has unknown cost basis, so it is not a Token Plan credit invoice or coding qualification.

QwenCloud Singapore pay-as-you-go prices are $1.50/$4.50 per million input/output tokens, without input-length tiers; Beijing/Global rates are $1.413/$4.24. Token Plan consumes credits instead. ai-consultants retains explicit unpriced/credit disclosure for Qwen rather than presenting list-price estimates as subscription billing. Existing personal model selections and provider credentials are preserved.

Qwen sources: [final model](https://docs.qwencloud.com/developer-guides/getting-started/latest-model), [official pricing](https://docs.qwencloud.com/developer-guides/getting-started/pricing), [AA Qwen4 Max](https://artificialanalysis.ai/models/qwen4-max).

## Comparison scope

AA v5.1 introduces FrontierPhysics, AutomationBench-AA 1.5 and GDP.pdf v1.1. All scores and costs per task use this revision. Missing scores remain unknown.

AA USD/task is a weighted benchmark cost from the API snapshot. Repository work has its own cost profile. Separate Coding/Agentic Index fields remain unknown where AA returns null; legacy fields are not invented from the overall Intelligence Index.

Under the existing 8/20-point rule, the maximum is 65: frontier starts at 57.0 and mid at 45.0. Bands are relative, so an unchanged model can move down when a new leader arrives. A generic index is advisory evidence and does not qualify a reviewer for a specific repository.

Sources: [AA methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking), [AA API](https://artificialanalysis.ai/data-api/docs/reference), [Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview), [Carbon API](https://aistudio.google.com/docs/models/gemini-4-carbon), [Carbon Cloud limits](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-carbon), [Carbon pricing](https://aistudio.google.com/docs/pricing#gemini-4-carbon).

## Native Qwen Code check

On November 16, Qwen Code 0.27.1 with an isolated final-model provider configuration at high returned the exact hidden code and all five paragraphs through ai-consultants in 13.2 seconds. The response was structured; CLI identity remains requested-only, and token counts are estimates. Script/SDK retries and model fallbacks were disabled. Two earlier test-wrapper initializations failed; the successful invocation had its own explicit approval. This verifies configuration, dispatch, parsing and context use, not coding quality or an AA score at high/xhigh.
