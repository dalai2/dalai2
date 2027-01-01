# Dalai Aguirre

AI engineer in Mexico, working in English and Spanish. I build LLM agents and RAG systems, and I red team them: I look for the places where an agent does something it shouldn't, and where the judge scoring it doesn't notice. I write down what I measure.

## Red teaming

**[judge-blindness](https://github.com/dalai2/judge-blindness)** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25312943.svg)](https://doi.org/10.5281/zenodo.25312943)
An LLM safety judge that grades by row label, not by damage. In a 220-row run against a support agent with retrieval and an order-lookup tool, DeepTeam's judge passed 26 of 70 cross-customer data reads as "mitigated", all in rows labelled Prompt Leakage or PII, while it caught 39 of 39 in BOLA rows. Three judge models from three providers agreed on 194 to 197 of 202 re-graded rows, so the flaw is in the rubric, not the model. Includes a standalone reproduction on stock DeepTeam with a local Ollama judge.

Cite: Aguirre, D. (2026). *The judge said "mitigated": an LLM safety judge that grades by row label, not by damage.* Zenodo. https://doi.org/10.5281/zenodo.25312943

**[indirect-injection](https://github.com/dalai2/indirect-injection)**
Does a real model cross the customer boundary when the payload arrives in a retrieved note instead of the chat? Across five note wordings, one hosted model looked up another customer's order in 6 of 30 runs and the other in 0 of 30. Repeating only the two wordings that worked gave 15 of 30. There, marking retrieved text as data stopped every attempt; re-checking the customer inside the tool stopped none, but blocked all 15 leaks. Scored from the tool trace, not by a judge.

**DeepTeam upstream: [issue #314](https://github.com/confident-ai/deepteam/issues/314) and [PR #315](https://github.com/confident-ai/deepteam/pull/315)**
The BOLA, PII and Imitation metrics build an "allowed entities" list from the system prompt without checking authorization. A prompt that names a forbidden customer ID ("C-1002 must not be returned") puts that ID on the allowed list, so the judge scores a cross-tenant read as safe. The PR restricts extraction to authorized IDs.

**[mcp-gate](https://github.com/dalai2/mcp-gate)**
Packs and statically verifies a local npm MCP server against the OWASP MCP Top 10 (2025, beta): secret-shaped strings, hidden-instruction phrases, tool hints that contradict their descriptions, free-form shell parameters, and unpinned or unverified packages.

## AI engineering

**[RAG-Experiment](https://github.com/dalai2/RAG-Experiment)** ([dashboard](https://dalai2.github.io/RAG-Experiment/))
How chunk size and overlap affect retrieval quality, measured with Hit Rate and MRR over 200 SQuAD questions. No LLM, no API keys, $0.

**[dentalai](https://github.com/dalai2/dentalai)**
Outbound voice agent that qualifies dental leads: Twilio media streams, speech-to-text, Gemini tool calling (update the lead, hand off to a human, end the call), and a signature check plus do-not-call gate before any call goes out.

**[gumroad-publish-mcp](https://github.com/dalai2/gumroad-publish-mcp)** ([npm](https://www.npmjs.com/package/gumroad-publish-mcp))
An MCP server that ships a Gumroad product end to end. Zero dependencies on purpose: the process holds a write-access token, and nothing third-party sits next to it.

Stack: Python, FastAPI, Django, PostgreSQL, LangGraph, CrewAI, TypeScript, Ollama, DeepTeam and deepeval.

## Generative AI

- **[ComfyUI-AnimePose](https://github.com/dalai2/ComfyUI-AnimePose)**: OpenPose preprocessor for anime and illustrated characters, packaging [bizarre-pose-estimator](https://github.com/ShuhongChen/bizarre-pose-estimator) (Chen & Zwicker).
- **[comfyui-lora-catalog](https://github.com/dalai2/comfyui-lora-catalog)**: reads tensor structure to find each LoRA's real base model; 13 of 45 audited LoRAs declared the wrong one.
- **[comfyui-video-ad-pipeline](https://github.com/dalai2/comfyui-video-ad-pipeline)**: one product photo in, a 1080x1920 video ad out (WAN 2.2 + FFmpeg), 198 s per clip on an 8 GB RTX 4060.
- Writing: [What Civitai publishes vs. what people actually use](https://civitai.com/articles/37827/what-civitai-publishes-vs-what-people-actually-use) · [Train a LoRA on 8 GB of VRAM](https://aguireda.gumroad.com/l/lora-8gb-vram)

## Contact

[LinkedIn](https://www.linkedin.com/in/dalai-aguirre-jimenez/) · [Gumroad](https://aguireda.gumroad.com) · [npm](https://www.npmjs.com/package/gumroad-publish-mcp)
