# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 4, 2026 at 11:48 AM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **621** | **295** | **245** | **78%** | **42** | **176 days** |

_2373 GitHub contributions in the last year · 67 in the last 7 days · 568 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-04 | [unsloth-zoo #3308](https://github.com/unslothai/unsloth-zoo/pull/3308) | With sequence tiling on, output_router_logits returns one [rows, E] router_logits entry per MoE layer again instead of one [tile_rows, E] entry per tile. | Open |
| 2026-12-04 | [unsloth-zoo #3303](https://github.com/unslothai/unsloth-zoo/pull/3303) | The CPU SFTTrainer tokenizes chat-templated text rows with one BOS and no extra EOS, as the GPU route does, instead of stock TRL's doubled tokens. | Open |
| 2026-12-04 | [unsloth-zoo #3302](https://github.com/unslothai/unsloth-zoo/pull/3302) | The CPU backend clamps accelerate's gradient accumulation to 1, so each accumulation step on transformers 5.0 to 5.5 no longer trains with gradients 1/GA too small. | Open |
| 2026-12-04 | [unsloth #21424](https://github.com/unslothai/unsloth/pull/21424) | Studio's embedding training counts the last, partial gradient accumulation window of each epoch, so progress and ETA no longer pass 100%. | Open |
| 2026-12-03 | [unsloth #21296](https://github.com/unslothai/unsloth/pull/21296) | FastSentenceTransformer on the FastModel route keeps the checkpoint's padding side, so CLS-pooled embeddings no longer read pad tokens. | Open |
| 2026-12-03 | [unsloth #21295](https://github.com/unslothai/unsloth/pull/21295) | Automatic context extension now multiplies a checkpoint's own linear RoPE factor instead of replacing it (deepseek-coder at 32K: 8, not 2). | Open |
| 2026-12-03 | [Ray #68806](https://github.com/ray-project/ray/pull/68806) | PB2's Gaussian process learns an observation noise variance again, so noisy rewards no longer collapse its kernel and scatter its suggestions. | Open |
| 2026-12-03 | [unsloth #21294](https://github.com/unslothai/unsloth/pull/21294) | LoRA GGUF export of GPT-2 (Conv1D) adapters now writes the trained update instead of its transpose. | Open |
| 2026-12-03 | [unsloth-zoo #3290](https://github.com/unslothai/unsloth-zoo/pull/3290) | MLX GLM-OCR training now gives every image in a row its 3D mRoPE positions, not only the first. | Open |
| 2026-12-02 | [unsloth-zoo #3191](https://github.com/unslothai/unsloth-zoo/pull/3191) | CPU `save_pretrained_merged(push_to_hub=True)` now uploads instead of only saving locally. | Open |
| 2026-12-02 | [unsloth-zoo #3190](https://github.com/unslothai/unsloth-zoo/pull/3190) | `train_on_responses_only` no longer trains Phi-4-mini tool results. | Open |
| 2026-12-02 | [unsloth-zoo #3189](https://github.com/unslothai/unsloth-zoo/pull/3189) | `unsloth_train` now shuffles the training data every epoch instead of reading it in stored order. | Open |
| 2026-12-02 | [unsloth-zoo #3188](https://github.com/unslothai/unsloth-zoo/pull/3188) | CPU `save_pretrained_gguf` now applies `imatrix_file` instead of silently dropping it. | Open |
| 2026-12-01 | [unsloth-zoo #3065](https://github.com/unslothai/unsloth-zoo/pull/3065) | MLX `get_peft_model` now refuses `layers_to_transform` and other PEFT options instead of ignoring them. | Open |
| 2026-12-01 | [unsloth-zoo #3064](https://github.com/unslothai/unsloth-zoo/pull/3064) | MLX `SFTTrainer` eval no longer leaves the longest rows out of `eval_loss`. | Open |
| 2026-12-01 | [unsloth #20568](https://github.com/unslothai/unsloth/pull/20568) | The CPU backend now reloads a PiSSA LoRA adapter with the init that made it. | Merged |
| 2026-12-01 | [unsloth #20562](https://github.com/unslothai/unsloth/pull/20562) | CPU `UnslothTrainer` with `embedding_learning_rate` no longer turns off bfloat16 stochastic rounding. | Merged |

_Showing the 17 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
