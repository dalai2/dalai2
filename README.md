# Dalai Aguirre

I build local-first AI tooling and write down what I measure. Most of it runs on a single RTX 4060 with 8 GB of VRAM, so the numbers in these repos are for modest hardware, not a datacenter.

## Selected work

**[ComfyUI-AnimePose](https://github.com/dalai2/ComfyUI-AnimePose)**
Pose estimation for anime and illustrated characters, as a ControlNet OpenPose preprocessor for ComfyUI. It uses a model trained on illustrations instead of photographs, and it is confidence-gated: it emits a partial skeleton rather than hallucinated joints. Wraps [bizarre-pose-estimator](https://github.com/ShuhongChen/bizarre-pose-estimator) (Chen & Zwicker); the research is theirs, the packaging is mine.

**[comfyui-lora-catalog](https://github.com/dalai2/comfyui-lora-catalog)**
Two ComfyUI nodes that tell you the trigger word, purpose and real base model of every LoRA in your folder. It reads tensor structure instead of trusting metadata: in a 45-LoRA audit, 13 declared plain SDXL while having been trained on Illustrious or NoobAI derivatives.

**[comfyui-video-ad-pipeline](https://github.com/dalai2/comfyui-video-ad-pipeline)**
One product photo in, a finished 1080x1920 vertical video ad out: ComfyUI (WAN 2.2) over its HTTP API, then FFmpeg. 198 s per clip, measured end to end on the 4060.

**[gumroad-publish-mcp](https://github.com/dalai2/gumroad-publish-mcp)** ([npm](https://www.npmjs.com/package/gumroad-publish-mcp))
An MCP server that can ship a Gumroad product end to end: upload, create, cover, publish. Zero dependencies, MIT.

**[RAG-Experiment](https://github.com/dalai2/RAG-Experiment)** ([dashboard](https://dalai2.github.io/RAG-Experiment/))
How chunk size and overlap affect retrieval quality, measured with Hit Rate and MRR. No LLM, no API keys, $0.

## Writing

- [What Civitai publishes vs. what people actually use](https://civitai.com/articles/37827/what-civitai-publishes-vs-what-people-actually-use): a count of 2,224 LoRAs and 2,190 generated images, and the ways the sample disagreed with itself.
- [Train a LoRA on 8 GB of VRAM](https://aguireda.gumroad.com/l/lora-8gb-vram): a paid guide, in English and Spanish, with the scripts included.

## Elsewhere

[Civitai](https://civitai.com/user/mr_p_m) · [Gumroad](https://aguireda.gumroad.com) · [npm](https://www.npmjs.com/package/gumroad-publish-mcp)
