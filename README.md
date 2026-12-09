# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 8, 2026 at 8:43 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **640** | **306** | **250** | **78%** | **42** | **180 days** |

_3182 GitHub contributions in the last year · 68 in the last 7 days · 621 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-08 | [unsloth-zoo #3489](https://github.com/unslothai/unsloth-zoo/pull/3489) | The vLLM max LoRA rank error now names the supported ranks instead of printing a literal placeholder. | Open |
| 2026-12-08 | [unsloth #22333](https://github.com/unslothai/unsloth/pull/22333) | offload_to_disk keeps its files under temporary_location when the model path is local, instead of ignoring it. | Open |
| 2026-12-08 | [unsloth #22332](https://github.com/unslothai/unsloth/pull/22332) | The final norm in Gemma and Gemma2 prefill no longer rounds 1 + weight to the half-precision weight dtype, so it matches transformers. | Open |
| 2026-12-08 | [unsloth-zoo #3474](https://github.com/unslothai/unsloth-zoo/pull/3474) | MLX get_peft_model no longer refuses loftq_config = {}, the GPU default, as if it asked for LoftQ. | Open |
| 2026-12-08 | [unsloth-zoo #3473](https://github.com/unslothai/unsloth-zoo/pull/3473) | MLX from_pretrained now accepts torch dtypes, any-case names and torch_dtype for dtype, and a bad dtype raises the intended ValueError instead of a TypeError. | Open |
| 2026-12-08 | [unsloth #22260](https://github.com/unslothai/unsloth/pull/22260) | A JSON or JSONL row whose first text field is empty now falls through to the next text field instead of being dropped from the training text. | Open |
| 2026-12-08 | [unsloth-zoo #3472](https://github.com/unslothai/unsloth-zoo/pull/3472) | On CPU, from_pretrained(rope_scaling=...) no longer crashes on transformers 5: the override keeps the checkpoint's rope_theta and accepts the 'type' spelling. | Open |
| 2026-12-07 | [unsloth #22074](https://github.com/unslothai/unsloth/pull/22074) | Studio's speculative-decoding drafter used seed 3407 when the run's Random Seed was 0, because 0 was treated as unset. | Open |
| 2026-12-07 | [unsloth-zoo #3444](https://github.com/unslothai/unsloth-zoo/pull/3444) | get_quant_type now returns the method for a quantization config object (BitsAndBytesConfig and others), as it already did for a dict. | Open |
| 2026-12-07 | [unsloth-zoo #3443](https://github.com/unslothai/unsloth-zoo/pull/3443) | On CPU, get_peft_model(finetune_last_n_layers=n) now trains adapters on the last n blocks instead of crashing in LoraConfig. | Open |
| 2026-12-07 | [unsloth-zoo #3442](https://github.com/unslothai/unsloth-zoo/pull/3442) | On CPU, save_pretrained_gguf(save_method='lora') now refuses instead of silently exporting the full merged model. | Open |
| 2026-12-06 | [unsloth-zoo #3400](https://github.com/unslothai/unsloth-zoo/pull/3400) | On MLX, model.generate(repetition_penalty=...) now penalizes the whole prompt and reply, not just the last 20 tokens. | Open |
| 2026-12-06 | [unsloth-zoo #3399](https://github.com/unslothai/unsloth-zoo/pull/3399) | On CPU, save_pretrained_gguf(push_to_hub=True) now raises instead of silently exporting a local file only. | Open |
| 2026-12-06 | [unsloth-zoo #3398](https://github.com/unslothai/unsloth-zoo/pull/3398) | On CPU, the merged and GGUF exports no longer run on every rank of a distributed job. | Open |
| 2026-12-06 | [unsloth-zoo #3397](https://github.com/unslothai/unsloth-zoo/pull/3397) | On Apple silicon, a LoRA merge into a bf16 or fp16 base no longer returns garbage weights. | Open |
| 2026-12-05 | [unsloth #21661](https://github.com/unslothai/unsloth/pull/21661) | The CPU backend now repairs byte-level tokenizers on load, so training text keeps its spaces and newlines. | Merged |
| 2026-12-05 | [unsloth #21656](https://github.com/unslothai/unsloth/pull/21656) | With UNSLOTH_GLOBAL_BATCH_SIZE set, default packing no longer leaves a single-GPU epoch run with far fewer optimizer steps. | Merged |
| 2026-12-05 | [unsloth-zoo #3350](https://github.com/unslothai/unsloth-zoo/pull/3350) | On M1/M2, embed_tokens or lm_head trained as a full module no longer turns NaN on the first step. | Open |
| 2026-12-05 | [unsloth-zoo #3347](https://github.com/unslothai/unsloth-zoo/pull/3347) | With mask_truncated_completions=True the MLX GRPO dapo loss normalizer counts only the tokens the loss keeps, as TRL 1.9+ does. | Open |

_Showing the 19 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
