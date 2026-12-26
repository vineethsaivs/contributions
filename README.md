# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 25, 2026 at 10:09 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **712** | **376** | **241** | **80%** | **42** | **197 days** |

_3490 GitHub contributions in the last year · 148 in the last 7 days · 460 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-25 | [unsloth-zoo #4400](https://github.com/unslothai/unsloth-zoo/pull/4400) | A fine-tuned EmbeddingGemma gives the same embeddings in llama.cpp as in Python. | Open |
| 2026-12-25 | [unsloth-zoo #4396](https://github.com/unslothai/unsloth-zoo/pull/4396) | On a Mac, a mixture-of-experts model keeps sending its tokens to the experts it was trained with. | Open |
| 2026-12-25 | [unsloth-zoo #4381](https://github.com/unslothai/unsloth-zoo/pull/4381) | A portrait phone photo is trained upright, as the model sees it at inference. | Open |
| 2026-12-25 | [unsloth-zoo #4376](https://github.com/unslothai/unsloth-zoo/pull/4376) | The time written next to each video frame in a training prompt is now the time of that frame. | Open |
| 2026-12-25 | [unsloth #26677](https://github.com/unslothai/unsloth/pull/26677) | DoRA training of GPT-2 in bfloat16 works again with gradient checkpointing. | Open |
| 2026-12-25 | [unsloth-zoo #4371](https://github.com/unslothai/unsloth-zoo/pull/4371) | On a CPU, LayerNorm gradients no longer depend on the number of threads, and LoRA's new tokens learn from every time they appear. | Open |
| 2026-12-25 | [unsloth #26580](https://github.com/unslothai/unsloth/pull/26580) | NVFP4 exports of Gemma 3 and Llama 3.2 Vision can see again, and W4A16 exports of Gemma 3 and Llama 4 work. | Open |
| 2026-12-25 | [unsloth #26554](https://github.com/unslothai/unsloth/pull/26554) | Exporting an INT4 model (Gemma 4 QAT, Qwen3) as INT4 again no longer moves its weights. | Open |
| 2026-12-25 | [unsloth-zoo #4346](https://github.com/unslothai/unsloth-zoo/pull/4346) | Asking a freshly trained model on a Mac the same question twice gives the same greedy answer. | Open |
| 2026-12-25 | [unsloth-zoo #4344](https://github.com/unslothai/unsloth-zoo/pull/4344) | Training resumed from a checkpoint on a Mac now ends with the same model as a run that was never stopped. | Open |
| 2026-12-25 | [unsloth-zoo #4339](https://github.com/unslothai/unsloth-zoo/pull/4339) | Clef training on a Mac no longer counts a question four times as much because its record is short. | Open |
| 2026-12-25 | [unsloth #26465](https://github.com/unslothai/unsloth/pull/26465) | Clef decision models learn as much from a question in a long record as from one in a short record when gradients are accumulated. | Open |
| 2026-12-25 | [unsloth #26462](https://github.com/unslothai/unsloth/pull/26462) | NEFTune no longer gets louder with every GPU a long row is split over. | Open |
| 2026-12-25 | [unsloth #26461](https://github.com/unslothai/unsloth/pull/26461) | KTO's KL term compares answers from different prompts again, instead of the very rows it trains on. | Open |
| 2026-12-24 | [DeepSpeed #9412](https://github.com/deepspeedai/DeepSpeed/pull/9412) | Training no longer hangs in its first step when only some stages of a pipeline model have MoE layers. | Open |
| 2026-12-24 | [unsloth-zoo #4256](https://github.com/unslothai/unsloth-zoo/pull/4256) | KTO on a Mac now trains on good and bad answers mixed, instead of every good answer first and every bad one after. | Open |
| 2026-12-24 | [unsloth #26033](https://github.com/unslothai/unsloth/pull/26033) | Text-diffusion eval_loss now compares checkpoints instead of lucky noise draws. | Merged |
| 2026-12-24 | [unsloth-zoo #4252](https://github.com/unslothai/unsloth-zoo/pull/4252) | Muon on a Mac now trains the experts of a mixture-of-experts model at full strength. | Open |
| 2026-12-24 | [unsloth #26018](https://github.com/unslothai/unsloth/pull/26018) | After a PiSSA fine-tune, the base model in Studio's Compare answers normally instead of with gibberish. | Merged |
| 2026-12-24 | [unsloth #25819](https://github.com/unslothai/unsloth/pull/25819) | Tool-calling finetunes no longer learn to pass every other tool's parameters as null. | Merged |
| 2026-12-24 | [unsloth-zoo #4203](https://github.com/unslothai/unsloth-zoo/pull/4203) | GRPO on a Mac no longer teaches a model to write answers the grader cannot read. | Open |

_Showing the 21 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
