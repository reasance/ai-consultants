# Model reference: Artificial Analysis Intelligence Index v5.0.2

Generated from controller-models; snapshot 2026-12-12. Each score belongs to its measured effort and benchmark revision.

| Model | Measured effort | Index v5.0.2 | AA USD/task | Serving evidence |
|---|---|---:|---:|---|
| GPT-6.3 Astra | max | 64 | $6.13 | registered transports |
| GPT-6.3 Astra | xhigh | 62 | $2.74 | registered transports |
| GPT-6.3 Astra | high | 61 | $1.95 | registered transports |
| GPT-6.3 Astra | medium | 57 | $1.01 | registered transports |
| GPT-6.3 Astra | low | 43 | $0.39 | registered transports |
| Claude Fable 5.2 | max | 64.8 | $26.54 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | xhigh | 62.2 | $14.83 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | high | 61.9 | $9.08 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | medium | 56.3 | $3.80 | API / Claude Code >=2.1.321 |
| Claude Fable 5.2 | low | 53.9 | $3.10 | API / Claude Code >=2.1.321 |
| Gemini 4 Neon | xhigh | 61.5 | $6.44 | available |
| Gemini 4 Neon | high | 59.8 | $3.74 | available |
| Gemini 4 Neon | medium | 54.9 | $1.90 | available |
| Gemini 4 Neon | low | 44.1 | $0.75 | available |
| Gemini 4 Carbon | high | 60.1 | $7.76 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Carbon | medium | 58.4 | $6.59 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Carbon | low | 54.2 | $7.19 | agy documented; Ultra/Enterprise; inventory required |
| Gemini 4 Hydrogen | xhigh | 54.1 | $3.16 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | high | 51 | $1.87 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | medium | 41.1 | $0.80 | agy IDs locally observed / API |
| Gemini 4 Hydrogen | low | 26.9 | $0.29 | agy IDs locally observed / API |
| Gemini 4 Argon | high | 50.5 | $9.95 | registered transports |
| Gemini 4 Argon | medium | 47.7 | $8.63 | registered transports |
| Gemini 3.8 Flash | high | 30.7 | $7.77 | registered transports |
| Gemini 3.8 Flash | medium | 30.1 | $6.26 | registered transports |
| Gemini 3.8 Flash | low | 22.5 | unknown | registered transports |
| Qwen4 Max | default | 42.8 | $3.27 | Token Plan API and Qwen Code CLI checked; CLI identity requested-only |
| GLM-5.4 | max | 42 | $5.08 | registered transports |
| MiniMax-M4 | default | 47 | $1.74 | registered transports |
| Qwen4 35B A3B | xhigh | 25 | $0.55 | registered transports |

## Integration decision

Google economy uses Hydrogen/medium, standard high, premium and the default maximum xhigh. Carbon/high is an explicit CLI-only maximum option: set GEMINI_FRONTIER_CLI_MODEL=gemini-4-carbon-high and GEMINI_USE_API=false before selecting max_quality. It is never selected automatically and an unavailable model fails before dispatch. Claude keeps Fable 5.2/high for premium, max for maximum and Opus/medium for standard. Qwen uses final qwen4-max for default/premium and maximum (xhigh); Flash stays standard/economy. QWEN3_* names remain compatible. The API defaults to QwenCloud Token Plan OpenAI compatibility; no preview or pay-as-you-go substitution occurs. Active model pins and explicit efforts stay user-owned.

## Provider contracts

Fable 5.2 uses `claude-fable-5-2`, adaptive thinking always on, and low/medium/high/xhigh/max effort (API default high). Claude Code requires version 2.1.321 or later and an eligible plan or usage credits. Standard API token rates are $8 input / $40 output per million; fast mode costs $16/$80 and is not enabled by this integration. Fable 5.1 remains a supported explicit choice. AA labels its Fable measurements Default Fallback; this does not authorize local silent fallbacks or additional model calls.

Google made `gemini-4-carbon` publicly available on November 10. Only the separate cyber-permissive variant remains allowlisted. The standard model supports low/medium/high thinking, default medium. A high benchmark score therefore requires explicitly requesting high. Google documents agy IDs gemini-4-carbon-low/medium/high. Carbon requires an enabled Ultra/Enterprise account and is absent from the checked local agy 1.5.9 inventory (November 15, 2026). The integrations check the exact requested ID and fail without a substitute.

Hydrogen uses gemini-4-hydrogen on the API and exact level IDs gemini-4-hydrogen-low/medium/high/xhigh on agy. It defaults to high, supports all four thinking levels, and costs $1.50/$7.50 per million input/output tokens at standard API rates. These rates estimate CLI equivalents, not subscription invoices. Argon and Flash stay selectable.

Carbon has a unified 1,048,576-token input/output window. Foreground generation supports up to 65,536 output tokens when streaming and 32,768 when non-streaming in the Cloud contract. These provider API limits are not agy CLI output limits. ai-consultants keeps a configured 32,768-token API budget; Carbon remains CLI-only here. Long decode needs continuation or background support and is not enabled by these integrations. Do not send thinking_budget or MINIMAL; sampling overrides are ignored. Explicit context caching is unsupported.

Argon and Carbon standard API input/output prices are $4/$20 per million tokens from December 1, 2026. The introductory $2/$10 rates ran through November 30. Thinking tokens count as output. AI Consultants uses list rates for conservative estimates. The Delegation Kit catalog uses the rate in effect at generation time. Antigravity subscriptions have separate billing.

Qwen4 uses final `qwen4-max`; `qwen4-max-preview` is separate. The final model supports low/high/xhigh thinking (default high), 1,000,000 total context tokens, and up to 262,144 combined thinking and answer tokens (131,072 output without thinking). The maximum thinking-mode input is 983,616 tokens. OpenAI max_tokens and max_completion_tokens both cap thinking plus answer. Do not reuse the preview model's 393,216-token limit or its effort defaults.

The November 16 authenticated QwenCloud Token Plan request returned HTTP 200, PONG and provider-reported qwen4-max in 4.03 seconds, with thinking disabled and no retries or fallback. This establishes account access on that API, not CLI compatibility or coding quality. AA reports one default variant in the table above. Its effort is undisclosed, so named high and xhigh profiles lack an effort-matched score and an automatic tier.

A separate November 16 check through bottega-kit's actual Claude harness and the QwenCloud Anthropic endpoint used final qwen4-max with requested high effort. It returned the exact hidden code and all five paragraphs in 13.5 seconds, with provider-reported qwen4-max. Claude reported 257 output tokens and no thinking tokens for this short extraction. Its displayed USD 0.0353435 has unknown cost basis, so it is not a Token Plan credit invoice or coding qualification.

QwenCloud Singapore pay-as-you-go prices are $1.50/$4.50 per million input/output tokens, without input-length tiers; Beijing/Global rates are $1.413/$4.24. Token Plan consumes credits instead. ai-consultants retains explicit unpriced/credit disclosure for Qwen rather than presenting list-price estimates as subscription billing. Existing personal model selections and provider credentials are preserved.

Qwen sources: [final model](https://docs.qwencloud.com/developer-guides/getting-started/latest-model), [official pricing](https://docs.qwencloud.com/developer-guides/getting-started/pricing), [AA Qwen4 Max](https://artificialanalysis.ai/models/qwen4-max).

## Comparison scope

AA v5.0.2 uses the same 66 Terminal-Bench tasks with the 4.1 verifiers and regrades FrontierCode-AA 2.0 with updated trajectory scanning and judge review. The paginated language/models/free API reports version 5. The patch revision comes from AA methodology, and the index and task costs are refreshed together for that revision.

AA USD/task is a weighted benchmark cost from the API snapshot. Repository work has its own cost profile. Separate Coding/Agentic Index fields remain unknown where AA returns null; legacy fields are not invented from the overall Intelligence Index.

Under the existing 8/20-point rule, the maximum is 64.8: frontier starts at 56.8 and mid at 44.8. Bands are relative, so an unchanged model can move down when a new leader arrives. In particular Terra/high and Sonnet/high now fall below the mid floor. A generic index is advisory evidence and does not qualify a reviewer for a specific repository.

Sources: [AA methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking), [AA API](https://artificialanalysis.ai/data-api/docs/reference), [Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview), [Carbon API](https://aistudio.google.com/docs/models/gemini-4-carbon), [Carbon Cloud limits](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-carbon), [Carbon pricing](https://aistudio.google.com/docs/pricing#gemini-4-carbon).

## Native Qwen Code check

On November 16, Qwen Code 0.27.1 with an isolated final-model provider configuration at high returned the exact hidden code and all five paragraphs through ai-consultants in 13.2 seconds. The response was structured; CLI identity remains requested-only, and token counts are estimates. Script/SDK retries and model fallbacks were disabled. Two earlier test-wrapper initializations failed; the successful invocation had its own explicit approval. This verifies configuration, dispatch, parsing and context use, not coding quality or an AA score at high/xhigh.
