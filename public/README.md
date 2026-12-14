# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 14, 2026 at 11:22 AM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **658** | **329** | **242** | **79%** | **42** | **186 days** |

_3256 GitHub contributions in the last year · 84 in the last 7 days · 558 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-14 | [unsloth-zoo #3761](https://github.com/unslothai/unsloth-zoo/pull/3761) | With save_total_limit=1 the MLX trainer keeps a single checkpoint when the best checkpoint is also the newest, as HF does. | Open |
| 2026-12-14 | [unsloth #23564](https://github.com/unslothai/unsloth/pull/23564) | unsloth train rejects a negative learning rate, batch_size 0, lora_r 0, lora_dropout 1.5 and similar out-of-range numbers with exit 2, as the Studio API does. | Open |
| 2026-12-14 | [unsloth-zoo #3760](https://github.com/unslothai/unsloth-zoo/pull/3760) | FastCPUModel.get_peft_model treats loftq_config = {}, the GPU default for no LoftQ, as no LoftQ, so stacked MoE expert LoRA is no longer blocked. | Open |
| 2026-12-13 | [tunix #3758](https://github.com/google/tunix/pull/3758) | parse_mesh_config raises its documented ValueError, not a raw SyntaxError, for a mesh string with an unclosed bracket. | Open |
| 2026-12-13 | [flax #5691](https://github.com/google/flax/pull/5691) | del l[i], l.pop(i) and del l[a:b] on an nnx.List no longer leave a stale copy of the last item behind. | Open |
| 2026-12-13 | [tunix #3757](https://github.com/google/tunix/pull/3757) | TokenizerAdapter.apply_chat_template keeps multimodal list content as parts and accepts a message with no content key. | Open |
| 2026-12-12 | [tunix #3750](https://github.com/google/tunix/pull/3750) | copy.copy, copy.deepcopy and pickle of a TokenizerAdapter work instead of raising RecursionError. | Open |
| 2026-12-12 | [tunix #3749](https://github.com/google/tunix/pull/3749) | SequenceRewardManager and AgenticSequenceRewardManager accept a functools.partial or a callable object as a reward fn. | Open |
| 2026-12-12 | [flax #5689](https://github.com/google/flax/pull/5689) | copy.deepcopy of an nnx Variable, or of nnx.state(model), now returns Variables instead of bare arrays. | Open |
| 2026-12-11 | [flax #5685](https://github.com/google/flax/pull/5685) | nnx.GRUCell, OptimizedLSTMCell and SimpleCell now build with param_dtype bfloat16 or float16, as LSTMCell already did. | Open |
| 2026-12-11 | [tunix #3730](https://github.com/google/tunix/pull/3730) | The progress bar keeps its metrics when metrics_prefix contains an underscore (for example my_run). | Open |
| 2026-12-11 | [unsloth-zoo #3628](https://github.com/unslothai/unsloth-zoo/pull/3628) | smart_resize no longer returns a zero dimension for a very thin image under a small max_pixels, so fetch_image stops failing in PIL. | Open |
| 2026-12-10 | [flax #5684](https://github.com/google/flax/pull/5684) | nnx.dot_product_attention with is_causal=True now accepts a broadcast key padding mask [batch, 1, 1, kv_len] on the module path, as the jax.nn path already did. | Open |
| 2026-12-10 | [tunix #3704](https://github.com/google/tunix/pull/3704) | Beam search with return_logits=True now returns each row's logits as (length, vocab) instead of one flat vector. | Open |
| 2026-12-10 | [unsloth #22636](https://github.com/unslothai/unsloth/pull/22636) | to_sharegpt read {col:>5} and {col!r} in merged_prompt as columns named 'col:>5' and 'col!r' and raised KeyError; it now takes the name up to the first ! or :. | Open |
| 2026-12-09 | [unsloth-zoo #3521](https://github.com/unslothai/unsloth-zoo/pull/3521) | unsloth_train now treats a logging_steps below 1 as a ratio of the total steps and logging_steps=0 as never, instead of logging every step or raising ZeroDivisionError. | Open |
| 2026-12-09 | [unsloth-zoo #3520](https://github.com/unslothai/unsloth-zoo/pull/3520) | On CPU, from_pretrained(dtype='Float32') no longer silently loads in bfloat16, and an unknown dtype name raises ValueError. | Open |
| 2026-12-09 | [unsloth #22447](https://github.com/unslothai/unsloth/pull/22447) | Hermes-3 now gets the ChatML Ollama template and Tulu-3 is no longer given the Llama-3.1 one, so their Modelfiles stop having the wrong prompt format and stop tokens. | Open |

_Showing the 18 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
