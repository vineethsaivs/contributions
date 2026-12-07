# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 7, 2026 at 10:44 AM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **633** | **301** | **248** | **78%** | **42** | **179 days** |

_3166 GitHub contributions in the last year · 62 in the last 7 days · 613 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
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
| 2026-12-04 | [unsloth-zoo #3308](https://github.com/unslothai/unsloth-zoo/pull/3308) | With sequence tiling on, output_router_logits returns one [rows, E] router_logits entry per MoE layer again instead of one [tile_rows, E] entry per tile. | Open |
| 2026-12-04 | [unsloth-zoo #3303](https://github.com/unslothai/unsloth-zoo/pull/3303) | The CPU SFTTrainer tokenizes chat-templated text rows with one BOS and no extra EOS, as the GPU route does, instead of stock TRL's doubled tokens. | Open |
| 2026-12-04 | [unsloth-zoo #3302](https://github.com/unslothai/unsloth-zoo/pull/3302) | The CPU backend clamps accelerate's gradient accumulation to 1, so each accumulation step on transformers 5.0 to 5.5 no longer trains with gradients 1/GA too small. | Open |
| 2026-12-04 | [unsloth #21424](https://github.com/unslothai/unsloth/pull/21424) | Studio's embedding training counts the last, partial gradient accumulation window of each epoch, so progress and ETA no longer pass 100%. | Merged |

_Showing the 16 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
