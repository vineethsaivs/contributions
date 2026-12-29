# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 29, 2026 at 12:44 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **724** | **407** | **222** | **81%** | **42** | **201 days** |

_3569 GitHub contributions in the last year · 161 in the last 7 days · 474 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-28 | [unsloth #27802](https://github.com/unslothai/unsloth/pull/27802) | Training a second LoRA after `merge_and_unload()` no longer drops the first one from the exported model. | Merged |
| 2026-12-28 | [unsloth-zoo #4615](https://github.com/unslothai/unsloth-zoo/pull/4615) | Qwen3-VL's eval_loss on a Mac now includes the image features added to the first decoder layers. | Open |
| 2026-12-28 | [unsloth-zoo #4614](https://github.com/unslothai/unsloth-zoo/pull/4614) | Short audio clips in a Phi-4-multimodal batch no longer change with the longest clip beside them. | Open |
| 2026-12-28 | [unsloth-zoo #4605](https://github.com/unslothai/unsloth-zoo/pull/4605) | Preference and GRPO training on a Mac now reads a video's frame rate, as SFT and inference do. | Open |
| 2026-12-27 | [unsloth #27555](https://github.com/unslothai/unsloth/pull/27555) | The frozen teacher of a base-model distillation reads clean embeddings when NEFTune is on. | Merged |
| 2026-12-27 | [unsloth-zoo #4533](https://github.com/unslothai/unsloth-zoo/pull/4533) | gpt-oss fine-tuned on multi-turn chats learns to stop after every answer, not only the last. | Merged |
| 2026-12-27 | [unsloth-zoo #4532](https://github.com/unslothai/unsloth-zoo/pull/4532) | DeepSeek V4 on a Mac no longer loses half of each short-range memory block while it writes. | Merged |
| 2026-12-27 | [unsloth-zoo #4531](https://github.com/unslothai/unsloth-zoo/pull/4531) | DeepSeek V4 on a Mac could read its own answer while it was trained on it; now it cannot. | Merged |
| 2026-12-27 | [unsloth-zoo #4488](https://github.com/unslothai/unsloth-zoo/pull/4488) | Fine-tuning Qwen3, GLM-4.5 or Gemma 4 on multi-turn reasoning chats no longer teaches the model to skip its reasoning in a new chat. | Merged |
| 2026-12-26 | [unsloth-zoo #4483](https://github.com/unslothai/unsloth-zoo/pull/4483) | A fine-tuned Phi-3.5 exported to GGUF gets the prompt tokens it was trained on, not only when its folder is called phi3. | Merged |
| 2026-12-26 | [unsloth-zoo #4482](https://github.com/unslothai/unsloth-zoo/pull/4482) | 16-bit X-rays, scans and depth maps keep their picture in vision training and inference, instead of turning white. | Merged |
| 2026-12-26 | [unsloth-zoo #4469](https://github.com/unslothai/unsloth-zoo/pull/4469) | Small text in training pictures stays readable for tiled vision models, at the same number of tokens. | Merged |
| 2026-12-25 | [unsloth-zoo #4400](https://github.com/unslothai/unsloth-zoo/pull/4400) | A fine-tuned EmbeddingGemma gives the same embeddings in llama.cpp as in Python. | Merged |
| 2026-12-25 | [unsloth-zoo #4396](https://github.com/unslothai/unsloth-zoo/pull/4396) | On a Mac, a mixture-of-experts model keeps sending its tokens to the experts it was trained with. | Merged |
| 2026-12-25 | [unsloth-zoo #4381](https://github.com/unslothai/unsloth-zoo/pull/4381) | A portrait phone photo is trained upright, as the model sees it at inference. | Merged |
| 2026-12-25 | [unsloth-zoo #4376](https://github.com/unslothai/unsloth-zoo/pull/4376) | The time written next to each video frame in a training prompt is now the time of that frame. | Merged |
| 2026-12-25 | [unsloth #26677](https://github.com/unslothai/unsloth/pull/26677) | DoRA training of GPT-2 in bfloat16 works again with gradient checkpointing. | Merged |
| 2026-12-25 | [unsloth-zoo #4371](https://github.com/unslothai/unsloth-zoo/pull/4371) | On a CPU, LayerNorm gradients no longer depend on the number of threads, and LoRA's new tokens learn from every time they appear. | Merged |
| 2026-12-25 | [unsloth #26580](https://github.com/unslothai/unsloth/pull/26580) | NVFP4 exports of Gemma 3 and Llama 3.2 Vision can see again, and W4A16 exports of Gemma 3 and Llama 4 work. | Merged |
| 2026-12-25 | [unsloth #26554](https://github.com/unslothai/unsloth/pull/26554) | Exporting an INT4 model (Gemma 4 QAT, Qwen3) as INT4 again no longer moves its weights. | Merged |
| 2026-12-25 | [unsloth-zoo #4346](https://github.com/unslothai/unsloth-zoo/pull/4346) | Asking a freshly trained model on a Mac the same question twice gives the same greedy answer. | Merged |
| 2026-12-25 | [unsloth-zoo #4344](https://github.com/unslothai/unsloth-zoo/pull/4344) | Training resumed from a checkpoint on a Mac now ends with the same model as a run that was never stopped. | Merged |
| 2026-12-25 | [unsloth-zoo #4339](https://github.com/unslothai/unsloth-zoo/pull/4339) | Clef training on a Mac no longer counts a question four times as much because its record is short. | Merged |
| 2026-12-25 | [unsloth #26465](https://github.com/unslothai/unsloth/pull/26465) | Clef decision models learn as much from a question in a long record as from one in a short record when gradients are accumulated. | Merged |
| 2026-12-25 | [unsloth #26462](https://github.com/unslothai/unsloth/pull/26462) | NEFTune no longer gets louder with every GPU a long row is split over. | Merged |
| 2026-12-25 | [unsloth #26461](https://github.com/unslothai/unsloth/pull/26461) | KTO's KL term compares answers from different prompts again, instead of the very rows it trains on. | Merged |

_Showing the 26 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
