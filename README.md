# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 23, 2026 at 12:26 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **691** | **371** | **228** | **80%** | **42** | **195 days** |

_3426 GitHub contributions in the last year · 146 in the last 7 days · 471 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-23 | [unsloth-zoo #4157](https://github.com/unslothai/unsloth-zoo/pull/4157) | A follow-up Gemma 4 or Gemma 3n chat turn in a speculative batch on a Mac reads its own words. | Open |
| 2026-12-23 | [unsloth-zoo #4155](https://github.com/unslothai/unsloth-zoo/pull/4155) | Fine-tuning FastVLM on a Mac teaches it the answers it is shown. | Open |
| 2026-12-23 | [unsloth-zoo #4154](https://github.com/unslothai/unsloth-zoo/pull/4154) | Gemma 3n answers properly on a Mac, and GRPO samples its rollouts from the model it trains. | Open |
| 2026-12-23 | [unsloth #25522](https://github.com/unslothai/unsloth/pull/25522) | Saving a QLoRA model as merged bitsandbytes 4-bit keeps what it learned. | Open |
| 2026-12-23 | [unsloth #25521](https://github.com/unslothai/unsloth/pull/25521) | A LoRA trained on a Q4 GGUF survives being merged back into a Q4 GGUF of the same size. | Open |
| 2026-12-22 | [unsloth-zoo #4104](https://github.com/unslothai/unsloth-zoo/pull/4104) | Mamba, Jamba, Nemotron 3 Nano and other recurrent models give the same answer in a batch as alone on a Mac, also for GRPO rollouts. | Open |
| 2026-12-22 | [unsloth-zoo #4103](https://github.com/unslothai/unsloth-zoo/pull/4103) | Llama 3, Mistral and other checkpoints saved by transformers 5 load on a Mac with the rotary settings they were trained with. | Open |
| 2026-12-22 | [unsloth #25230](https://github.com/unslothai/unsloth/pull/25230) | Text diffusion training on several GPUs masks different positions on every GPU, so adding GPUs really averages out noise. | Open |
| 2026-12-22 | [unsloth-zoo #4074](https://github.com/unslothai/unsloth-zoo/pull/4074) | Saving a fine-tune as merged 4-bit on a Mac keeps the small LoRA updates that rounding used to erase. | Merged |
| 2026-12-22 | [unsloth #25073](https://github.com/unslothai/unsloth/pull/25073) | NEFTune works again on packed SFT batches, which Unsloth builds by default. | Merged |
| 2026-12-22 | [unsloth-zoo #4061](https://github.com/unslothai/unsloth-zoo/pull/4061) | LoRA with dropout on a Mac trains on the gradient of the loss it computed, also with gradient checkpointing on (the default). | Merged |
| 2026-12-22 | [unsloth-zoo #4058](https://github.com/unslothai/unsloth-zoo/pull/4058) | Distilling into a float16 student on a Mac trains on the real gradient instead of one that is mostly zeros. | Merged |
| 2026-12-21 | [unsloth-zoo #4021](https://github.com/unslothai/unsloth-zoo/pull/4021) | Models saved or pushed by Unsloth's CPU backend ship a left-padded tokenizer for batched generation, as on GPU. | Merged |
| 2026-12-21 | [unsloth #24836](https://github.com/unslothai/unsloth/pull/24836) | Studio's TensorBoard logs land in the run's TensorBoard folder again instead of output_dir/runs. | Merged |
| 2026-12-21 | [unsloth #24834](https://github.com/unslothai/unsloth/pull/24834) | Studio GRPO rewards correct answers on QA datasets that list several accepted answers. | Merged |
| 2026-12-20 | [unsloth #24701](https://github.com/unslothai/unsloth/pull/24701) | Studio SFT no longer drops turns whose role is written human or gpt. | Merged |
| 2026-12-20 | [unsloth #24700](https://github.com/unslothai/unsloth/pull/24700) | Studio preference runs on Alpaca-style rows now train on the instruction together with its input text. | Merged |
| 2026-12-20 | [unsloth-zoo #4003](https://github.com/unslothai/unsloth-zoo/pull/4003) | An MLX adapter with LoRA on lm_head can be reloaded and trained further instead of raising or training nothing. | Merged |

_Showing the 18 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
