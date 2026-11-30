# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated November 30, 2026 at 1:35 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **604** | **293** | **230** | **78%** | **42** | **172 days** |

_2341 GitHub contributions in the last year · 150 in the last 7 days · 593 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-11-30 | [unsloth-zoo #3035](https://github.com/unslothai/unsloth-zoo/pull/3035) | CPU `get_peft_model` now honours `finetune_attention_modules` and `finetune_mlp_modules`, and refuses `qat_scheme`. | Open |
| 2026-11-30 | [unsloth-zoo #3034](https://github.com/unslothai/unsloth-zoo/pull/3034) | The CPU SFT trainer now truncates at the model's `max_seq_length` when `max_length` is unset. | Open |
| 2026-11-30 | [unsloth-zoo #3033](https://github.com/unslothai/unsloth-zoo/pull/3033) | Merged export no longer writes DistilBERT's `classifier` head over `pre_classifier.weight` in sharded checkpoints. | Open |
| 2026-11-30 | [pytorch-lightning #22291](https://github.com/Lightning-AI/pytorch-lightning/pull/22291) | `ModelParallelStrategy` no longer leaves gradient sync off after `no_backward_sync(enabled=False)`. | Open |
| 2026-11-30 | [unsloth-zoo #3032](https://github.com/unslothai/unsloth-zoo/pull/3032) | `truncation_mode="keep_end"` now keeps the end of raw text rows in `sft_prepare_dataset`. | Open |
| 2026-11-29 | [pytorch-lightning #22284](https://github.com/Lightning-AI/pytorch-lightning/pull/22284) | Resuming a `ModelPruning` run now keeps pruned weights pruned. | Open |
| 2026-11-29 | [unsloth #20314](https://github.com/unslothai/unsloth/pull/20314) | A 16-bit merged or GGUF export of the old wrapper after `merge_and_unload()` now raises instead of writing the base model. | Merged |
| 2026-11-29 | [unsloth #20313](https://github.com/unslothai/unsloth/pull/20313) | GGUF export now converts the merged model, not the local base folder, after `merge_and_unload()` or `unload()`. | Merged |
| 2026-11-29 | [unsloth-zoo #3017](https://github.com/unslothai/unsloth-zoo/pull/3017) | `train_on_responses_only` auto-detection now trains Qwen3.8 turns that carry `reasoning_content`. | Open |
| 2026-11-29 | [pytorch-lightning #22283](https://github.com/Lightning-AI/pytorch-lightning/pull/22283) | `fabric.load` of a sharded checkpoint now calls `load_state_dict` on schedulers and other stateful objects. | Open |
| 2026-11-28 | [unsloth #20217](https://github.com/unslothai/unsloth/pull/20217) | SFT now truncates pre-tokenized rows to max_length with padded batches, custom collators and unpacked eval splits. | Merged |
| 2026-11-28 | [unsloth #20216](https://github.com/unslothai/unsloth/pull/20216) | Default packing no longer cuts the completion off over-length pre-tokenized rows when truncation_mode is keep_end. | Merged |
| 2026-11-28 | [pytorch-lightning #22251](https://github.com/Lightning-AI/pytorch-lightning/pull/22251) | Returning -1 from on_train_batch_start no longer advances step-interval LR schedulers for the skipped batch. | Open |
| 2026-11-28 | [pytorch-lightning #22250](https://github.com/Lightning-AI/pytorch-lightning/pull/22250) | Resuming from a checkpoint saved on an epoch's last batch with StatefulDataLoader now runs the whole next epoch. | Open |
| 2026-11-28 | [flax #5665](https://github.com/google/flax/pull/5665) | bridge.ToNNX now keeps a Linen module's collection updates, such as BatchNorm statistics, inside nnx.jit with graph=False or graph_updates=False. | Open |
| 2026-11-27 | [unsloth-zoo #2952](https://github.com/unslothai/unsloth-zoo/pull/2952) | Prompt / completion rows whose completion is truncated away are now dropped, as TRL does, instead of training as zero-loss steps. | Open |
| 2026-11-27 | [unsloth #20115](https://github.com/unslothai/unsloth/pull/20115) | SFTTrainer with group_by_length=True now trains on Apple Silicon instead of failing with a dataset_order conflict. | Merged |
| 2026-11-27 | [pytorch-lightning #22248](https://github.com/Lightning-AI/pytorch-lightning/pull/22248) | Resuming from a checkpoint saved on an epoch's last batch now starts the next epoch at batch 0 for dataloaders without a length. | Open |
| 2026-11-27 | [flax #5664](https://github.com/google/flax/pull/5664) | nnx.cond, switch, while_loop and fori_loop no longer return results from old weights for bound-method branches in the simple and tree modes, and no longer keep every branch alive. | Open |
| 2026-11-27 | [unsloth-zoo #2949](https://github.com/unslothai/unsloth-zoo/pull/2949) | save_pretrained_merged(merged_16bit) now writes the trained label names and count for a classification head the base already had, instead of the base's. | Open |
| 2026-11-27 | [unsloth-zoo #2925](https://github.com/unslothai/unsloth-zoo/pull/2925) | save_pretrained_merged(merged_16bit) no longer raises for RoBERTa, XLM-RoBERTa and Electra classifiers; their trained heads are written with the merged model. | Open |
| 2026-11-27 | [unsloth #20011](https://github.com/unslothai/unsloth/pull/20011) | On Apple Silicon, SFTTrainer now appends EOS to plain string prompt / completion rows, so the model is taught to stop. | Merged |
| 2026-11-27 | [pytorch-lightning #22245](https://github.com/Lightning-AI/pytorch-lightning/pull/22245) | Under manual optimization, a hook such as on_before_optimizer_step that logs no longer wipes the metrics training_step logged before it, so epoch values include the first batch. | Merged |
| 2026-11-27 | [unsloth-zoo #2923](https://github.com/unslothai/unsloth-zoo/pull/2923) | train_on_responses_only now trains the answer DeepSeek R1 and V3.1 write after a tool result, instead of masking it out of the loss. | Open |

_Showing the 24 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
