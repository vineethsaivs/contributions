# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 3, 2026 at 4:43 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **617** | **295** | **241** | **78%** | **42** | **175 days** |

_2364 GitHub contributions in the last year · 78 in the last 7 days · 577 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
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
| 2026-11-30 | [unsloth-zoo #3035](https://github.com/unslothai/unsloth-zoo/pull/3035) | CPU `get_peft_model` now honours `finetune_attention_modules` and `finetune_mlp_modules`, and refuses `qat_scheme`. | Open |
| 2026-11-30 | [unsloth-zoo #3034](https://github.com/unslothai/unsloth-zoo/pull/3034) | The CPU SFT trainer now truncates at the model's `max_seq_length` when `max_length` is unset. | Open |
| 2026-11-30 | [unsloth-zoo #3033](https://github.com/unslothai/unsloth-zoo/pull/3033) | Merged export no longer writes DistilBERT's `classifier` head over `pre_classifier.weight` in sharded checkpoints. | Open |
| 2026-11-30 | [pytorch-lightning #22291](https://github.com/Lightning-AI/pytorch-lightning/pull/22291) | `ModelParallelStrategy` no longer leaves gradient sync off after `no_backward_sync(enabled=False)`. | Open |
| 2026-11-30 | [unsloth-zoo #3032](https://github.com/unslothai/unsloth-zoo/pull/3032) | `truncation_mode="keep_end"` now keeps the end of raw text rows in `sft_prepare_dataset`. | Open |

_Showing the 18 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
