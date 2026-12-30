# Open-Weight LLM Ranking — 30 December 2026

## Summary

The open-weight frontier at the end of December 2026 is led in raw intelligence by Moonshot's Kimi K3.1 Pro, followed by DeepSeek V4.1 Flash, GLM-5.4, and Mistral 5 Flash on Artificial Analysis's Intelligence Index v5.1.1. The notable shift is that 1M-token context and native image or video input have become normal even outside the largest models, while several flagship releases now use custom licences with model-as-a-service or revenue thresholds rather than unrestricted MIT/Apache terms. Smaller sparse models — especially Mistral 5 Nano and Qwen4-35B-A3B — have also narrowed the practical gap enough that efficiency and deployability materially change the overall ranking. Models whose weights were merely promised, including Kimi K3.2 Flash, MiniMax M4, and Qwen4 Max, are excluded.

## Weights

- Benchmark performance: 30%
- Efficiency: 15%
- Context length: 8%
- Inference speed: 10%
- Multimodal capability: 7%
- Licence permissiveness: 5%
- Community adoption and ecosystem: 10%
- Fine-tuning / adaptation ease: 7%
- Agentic / tool-use / long-context strength: 5%
- Recency / active development: 3%

Scores are relative to the selected set, from 0–10. Weighted total = sum(score × weight).

## Ranking

| Rank | Model | Parameters: total / active | Size: official / ~4-bit | Bench. 30% | Effic. 15% | Context 8% | Speed 10% | Multi-modal 7% | Licence 5% | Community 10% | Fine-tuning 7% | Agentic 5% | Recency 3% | Weighted total |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | DeepSeek V4.1 Flash 1214 | ~763B / 16B decode | 510GB / ~507GB | 9.3 | 8.0 | 10 | 8.0 | 8.0 | 10 | 9.0 | 5.0 | 9.5 | 10 | **8.68** |
| 2 | Mistral 5 Nano Preview | 95.2B / 6.7B | 63GB / ~53GB | 7.7 | 9.0 | 10 | 9.5 | 8.0 | 6.0 | 5.5 | 7.0 | 8.5 | 10 | **8.04** |
| 3 | Qwen4-35B-A3B | ~57B stored / ~3.8B | 114GB BF16 / 32–37GB | 5.6 | 9.5 | 10 | 8.0 | 9.0 | 10 | 8.0 | 9.0 | 7.0 | 10 | **7.92** |
| 4 | Mistral 5 Flash Preview | 422.1B / 24.1B | 258GB / ~232GB | 8.6 | 7.0 | 10 | 8.0 | 8.0 | 6.0 | 6.0 | 6.0 | 9.0 | 10 | **7.86** |
| 5 | Muse Glimmer 1.5 30B | 29.6B dense | 60GB BF16 / 16–19GB | 7.2 | 7.5 | 10 | 6.5 | 9.0 | 10 | 6.0 | 8.5 | 8.5 | 10 | **7.79** |
| 6 | GLM-5.4 | 754B / ~40B | 780GB FP8 / ~390GB est. | 8.6 | 5.0 | 10 | 6.0 | 9.0 | 7.0 | 7.0 | 5.0 | 8.5 | 10 | **7.49** |
| 7 | Qwen3.8-27B | 27.8B dense | 55GB BF16 / ~17GB | 5.0 | 8.0 | 7.0 | 6.5 | 9.0 | 10 | 10 | 9.5 | 7.5 | 7.0 | **7.29** |
| 8 | Kimi K3.1 Pro | 2.8T / 104B | 1,561GB MXFP4 / native | 10 | 3.0 | 10 | 4.0 | 8.0 | 6.0 | 7.0 | 4.0 | 10 | 9.0 | **7.26** |
| 9 | MiMo-V2.6-Pro | 1.02T / 42B | 566–573GB native / native | 7.0 | 5.0 | 10 | 5.0 | 10 | 10 | 6.0 | 5.0 | 8.0 | 8.0 | **6.94** |
| 10 | Amazon Ergo 1.0 | 1.1T / 55B | 626GB MXFP4 / native | 8.1 | 4.5 | 10 | 9.0 | 2.0 | 6.0 | 5.0 | 5.0 | 8.0 | 10 | **6.79** |
| 11 | Tencent Hy4 | 770B / 49B | 1,550GB BF16; 790GB FP8 / ~390GB est. | 7.4 | 5.0 | 10 | 6.0 | 9.0 | 6.0 | 5.0 | 5.0 | 7.5 | 9.0 | **6.79** |

## Notes

- **Size definition:** “Official” is the publisher's reference/native checkpoint download; its precision varies by model and is named where it is not the obvious reference format. “~4-bit” is a typical Q4/GGUF-class download where that differs materially; figures marked “est.” are calculated from parameter count rather than taken from a named build. Sizes exclude KV cache, runtime, and optional vision/drafter sidecars, so resident memory will be higher.

- **Weights:** The suggested weights are used unchanged. Consequently, this is a balanced deployability ranking, not a pure-intelligence ranking. Kimi K3.1 Pro is first on benchmark and agentic performance, but its 2.8T parameters, 104B active parameters, and roughly 1.56TB checkpoint sharply reduce its efficiency, speed, and fine-tuning scores.
- **Why DeepSeek wins overall:** It is second in raw benchmark performance while activating only 16B parameters during decoding, supporting 1M context and image input, and using an unrestricted MIT licence. Its principal weakness is that all roughly 763B stored parameters still require server-class memory.
- **Efficiency leaders:** Mistral 5 Nano scores 33 on Artificial Analysis v5.1 despite only 6.7B active parameters. Qwen4-35B-A3B is substantially weaker intellectually, but combines approximately 3.8B active parameters, 1M context, text/image/video input, Apache 2.0 licensing, and day-zero support across major inference and training stacks.
- **Mistral and GLM licence deductions:** Both Mistral 5 models have 1M context and image input, but their modified-MIT licence imposes separate commercial terms for model-as-a-service operators and organisations above $1B in revenue. GLM-5.4 likewise adds a security-review requirement for model-as-a-service businesses above $1B, although most other users receive MIT-like rights.
- **Multimodal differences:** MiMo-V2.6-Pro receives the only 10 because it accepts text, image, video, and audio under MIT. Amazon Ergo receives 2 because this release is text-only, despite Amazon reporting approximately 400 output tokens per second on Bedrock.
- **Community scores:** Qwen3.8-27B and Gemma 4 31B remain the download leaders among readily runnable official releases, at roughly 3.2M and 4.48M Hugging Face downloads in the preceding month, respectively. Qwen3.8-27B is included rather than Gemma 4 31B because of its stronger coding/tool-use profile; Gemma would be the next local-model contender. New December releases receive lower community scores because their ecosystems are still forming, regardless of launch attention.
- **Fine-tuning scores:** Dense 27–30B Apache-licensed models score highest because LoRA/QLoRA and full fine-tuning are feasible on workstation hardware. The trillion-parameter MoE models score lower primarily because of memory, distributed-training, and checkpoint-handling costs — not because fine-tuning is prohibited.
- **Close calls:** Qwen4, Mistral 5 Flash, and Muse Glimmer 1.5 are effectively a close group; choosing among them should depend on whether intelligence, licence freedom, or local operation matters most. Amazon Ergo and Tencent Hy4 tie before rounding, with Ergo placed first under the benchmark-performance tie-breaker.
- **Practical implication for a 24GB GPU:** Muse Glimmer 1.5 and Qwen3.8-27B are the most straightforward fits at 4-bit precision; Qwen4-35B-A3B is possible with suitable quantization/offloading but has a larger stored footprint than its name suggests. The other ranked models are primarily hosted-API or multi-GPU/server models.
- **Limitations:** Scores are relative to this selected set and based on public information available on 30 December 2026. Benchmark scoring primarily anchors on Artificial Analysis v5.1/v5.1.1, supplemented by Arena and model-specific coding, tool-use, and multimodal results; scores from different Artificial Analysis index versions are not directly comparable. Speed is necessarily approximate because hosted throughput, reasoning effort, quantization, batching, and hardware differ substantially across reports.

## Multimodal and voice

Among the ranked models:

- **Image input:** DeepSeek V4.1 Flash 1214, Mistral 5 Nano Preview, and Mistral 5 Flash Preview.
- **Image + video input:** Qwen4-35B-A3B, Muse Glimmer 1.5 30B, GLM-5.4, Qwen3.8-27B, Kimi K3.1 Pro, and Tencent Hy4.
- **Image + video + audio input:** MiMo-V2.6-Pro only. It accepts speech/audio but returns text only; Xiaomi's text-to-speech is a separate, API-only product, while its speech recognition is open-source.
- **Text only:** Amazon Ergo 1.0.
- **Speech output:** none of the 11 ranked models speaks back natively; all are text-output models.

True voice models outside this ranking:

- **Qwen3-Omni-30B-A3B-Instruct** — the strongest open omni option: text, image, audio, and video input with streaming speech output, Apache 2.0, roughly 30B total / 3B active parameters. A 4-bit build is the plausible route on a 24GB RTX 3090, although serving-stack support for its speech “Talker” component is still uneven.
- **MiniCPM-o 4.5** — 9B, full-duplex voice plus video, Apache 2.0, about 11GB in int4, so it fits comfortably on a 24GB RTX 3090.
- **Haru-4B** — newer full-duplex speech model, Apache 2.0, about 12GB of GPU memory, nine languages.

Short version: for frontier audio *understanding*, MiMo-V2.6-Pro; for a local model that actually *talks*, MiniCPM-o 4.5 today, or Qwen3-Omni for the smarter omni model if the setup friction is acceptable.

## Sources

- Artificial Analysis Intelligence Index v5.1: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1?ref=edgewisely.com
- Artificial Analysis on Mistral 5 Flash and Nano: https://artificialanalysis.ai/articles/mistral-5-flash-and-nano
- Open-weight standings and licences, 23 December 2026: http://fibonaccilabs.com/blog/open-weight-llms-2026
- Best open-weight models, December 2026: https://travis.media/blog/best-open-weight-models/
- DeepSeek V4.1 Flash 1214 checkpoint size: https://qdna.fr/en/blog/deepseek-v4-1-flash-1214
- MiMo-V2.6-Pro checkpoint size: https://ai.satyajit.si/articles/mimo-v2-6
- Qwen4-35B-A3B download sizes: https://huiahub.com/blog/run-qwen4-locally
- Mistral 5 and Muse Glimmer 1.5 sizes: https://pimento.cloud/en/blog/muse-glimmer-1-5-vs-mistral-5
- MiMo-V2.6 voice stack and modalities: https://aitooltier.com/tools/mimo
- Qwen3-Omni open-weights overview: https://artrealmai.com/article/qwen3-omni-open-weights-omni-modal-llm
- Open-source speech-to-speech models compared: https://vdf.ai/blog/open-source-speech-to-speech-models/
