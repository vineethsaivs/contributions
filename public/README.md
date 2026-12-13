# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 13, 2026 at 12:48 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **655** | **309** | **262** | **79%** | **42** | **185 days** |

_3228 GitHub contributions in the last year · 67 in the last 7 days · 537 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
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
| 2026-12-08 | [unsloth-zoo #3489](https://github.com/unslothai/unsloth-zoo/pull/3489) | The vLLM max LoRA rank error now names the supported ranks instead of printing a literal placeholder. | Open |
| 2026-12-08 | [unsloth #22333](https://github.com/unslothai/unsloth/pull/22333) | offload_to_disk keeps its files under temporary_location when the model path is local, instead of ignoring it. | Open |
| 2026-12-08 | [unsloth #22332](https://github.com/unslothai/unsloth/pull/22332) | The final norm in Gemma and Gemma2 prefill no longer rounds 1 + weight to the half-precision weight dtype, so it matches transformers. | Open |
| 2026-12-08 | [unsloth-zoo #3474](https://github.com/unslothai/unsloth-zoo/pull/3474) | MLX get_peft_model no longer refuses loftq_config = {}, the GPU default, as if it asked for LoftQ. | Open |
| 2026-12-08 | [unsloth-zoo #3473](https://github.com/unslothai/unsloth-zoo/pull/3473) | MLX from_pretrained now accepts torch dtypes, any-case names and torch_dtype for dtype, and a bad dtype raises the intended ValueError instead of a TypeError. | Open |
| 2026-12-08 | [unsloth #22260](https://github.com/unslothai/unsloth/pull/22260) | A JSON or JSONL row whose first text field is empty now falls through to the next text field instead of being dropped from the training text. | Merged |
| 2026-12-08 | [unsloth-zoo #3472](https://github.com/unslothai/unsloth-zoo/pull/3472) | On CPU, from_pretrained(rope_scaling=...) no longer crashes on transformers 5: the override keeps the checkpoint's rope_theta and accepts the 'type' spelling. | Open |

_Showing the 22 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
