# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 24, 2026 at 9:27 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **698** | **372** | **232** | **80%** | **42** | **196 days** |

_3459 GitHub contributions in the last year · 153 in the last 7 days · 462 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-24 | [DeepSpeed #9412](https://github.com/deepspeedai/DeepSpeed/pull/9412) | Training no longer hangs in its first step when only some stages of a pipeline model have MoE layers. | Open |
| 2026-12-24 | [unsloth-zoo #4256](https://github.com/unslothai/unsloth-zoo/pull/4256) | KTO on a Mac now trains on good and bad answers mixed, instead of every good answer first and every bad one after. | Open |
| 2026-12-24 | [unsloth #26033](https://github.com/unslothai/unsloth/pull/26033) | Text-diffusion eval_loss now compares checkpoints instead of lucky noise draws. | Open |
| 2026-12-24 | [unsloth-zoo #4252](https://github.com/unslothai/unsloth-zoo/pull/4252) | Muon on a Mac now trains the experts of a mixture-of-experts model at full strength. | Open |
| 2026-12-24 | [unsloth #26018](https://github.com/unslothai/unsloth/pull/26018) | After a PiSSA fine-tune, the base model in Studio's Compare answers normally instead of with gibberish. | Open |
| 2026-12-24 | [unsloth #25819](https://github.com/unslothai/unsloth/pull/25819) | Tool-calling finetunes no longer learn to pass every other tool's parameters as null. | Open |
| 2026-12-24 | [unsloth-zoo #4203](https://github.com/unslothai/unsloth-zoo/pull/4203) | GRPO on a Mac no longer teaches a model to write answers the grader cannot read. | Open |
| 2026-12-23 | [unsloth-zoo #4157](https://github.com/unslothai/unsloth-zoo/pull/4157) | A follow-up Gemma 4 or Gemma 3n chat turn in a speculative batch on a Mac reads its own words. | Open |
| 2026-12-23 | [unsloth-zoo #4155](https://github.com/unslothai/unsloth-zoo/pull/4155) | Fine-tuning FastVLM on a Mac teaches it the answers it is shown. | Open |
| 2026-12-23 | [unsloth-zoo #4154](https://github.com/unslothai/unsloth-zoo/pull/4154) | Gemma 3n answers properly on a Mac, and GRPO samples its rollouts from the model it trains. | Open |
| 2026-12-23 | [unsloth #25522](https://github.com/unslothai/unsloth/pull/25522) | Saving a QLoRA model as merged bitsandbytes 4-bit keeps what it learned. | Closed, superseded |
| 2026-12-23 | [unsloth #25521](https://github.com/unslothai/unsloth/pull/25521) | A LoRA trained on a Q4 GGUF survives being merged back into a Q4 GGUF of the same size. | Closed, superseded |
| 2026-12-22 | [unsloth-zoo #4104](https://github.com/unslothai/unsloth-zoo/pull/4104) | Mamba, Jamba, Nemotron 3 Nano and other recurrent models give the same answer in a batch as alone on a Mac, also for GRPO rollouts. | Open |
| 2026-12-22 | [unsloth-zoo #4103](https://github.com/unslothai/unsloth-zoo/pull/4103) | Llama 3, Mistral and other checkpoints saved by transformers 5 load on a Mac with the rotary settings they were trained with. | Open |
| 2026-12-22 | [unsloth #25230](https://github.com/unslothai/unsloth/pull/25230) | Text diffusion training on several GPUs masks different positions on every GPU, so adding GPUs really averages out noise. | Open |
| 2026-12-22 | [unsloth-zoo #4074](https://github.com/unslothai/unsloth-zoo/pull/4074) | Saving a fine-tune as merged 4-bit on a Mac keeps the small LoRA updates that rounding used to erase. | Merged |
| 2026-12-22 | [unsloth #25073](https://github.com/unslothai/unsloth/pull/25073) | NEFTune works again on packed SFT batches, which Unsloth builds by default. | Merged |
| 2026-12-22 | [unsloth-zoo #4061](https://github.com/unslothai/unsloth-zoo/pull/4061) | LoRA with dropout on a Mac trains on the gradient of the loss it computed, also with gradient checkpointing on (the default). | Merged |
| 2026-12-22 | [unsloth-zoo #4058](https://github.com/unslothai/unsloth-zoo/pull/4058) | Distilling into a float16 student on a Mac trains on the real gradient instead of one that is mostly zeros. | Merged |

_Showing the 19 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
