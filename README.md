# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated November 28, 2026 at 12:13 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **594** | **286** | **229** | **78%** | **42** | **170 days** |

_2313 GitHub contributions in the last year · 186 in the last 7 days · 581 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-11-28 | [unsloth #20217](https://github.com/unslothai/unsloth/pull/20217) | SFT now truncates pre-tokenized rows to max_length with padded batches, custom collators and unpacked eval splits. | Open |
| 2026-11-28 | [unsloth #20216](https://github.com/unslothai/unsloth/pull/20216) | Default packing no longer cuts the completion off over-length pre-tokenized rows when truncation_mode is keep_end. | Open |
| 2026-11-28 | [pytorch-lightning #22251](https://github.com/Lightning-AI/pytorch-lightning/pull/22251) | Returning -1 from on_train_batch_start no longer advances step-interval LR schedulers for the skipped batch. | Open |
| 2026-11-28 | [pytorch-lightning #22250](https://github.com/Lightning-AI/pytorch-lightning/pull/22250) | Resuming from a checkpoint saved on an epoch's last batch with StatefulDataLoader now runs the whole next epoch. | Open |
| 2026-11-28 | [flax #5665](https://github.com/google/flax/pull/5665) | bridge.ToNNX now keeps a Linen module's collection updates, such as BatchNorm statistics, inside nnx.jit with graph=False or graph_updates=False. | Open |
| 2026-11-27 | [unsloth-zoo #2952](https://github.com/unslothai/unsloth-zoo/pull/2952) | Prompt / completion rows whose completion is truncated away are now dropped, as TRL does, instead of training as zero-loss steps. | Open |
| 2026-11-27 | [unsloth #20115](https://github.com/unslothai/unsloth/pull/20115) | SFTTrainer with group_by_length=True now trains on Apple Silicon instead of failing with a dataset_order conflict. | Open |
| 2026-11-27 | [pytorch-lightning #22248](https://github.com/Lightning-AI/pytorch-lightning/pull/22248) | Resuming from a checkpoint saved on an epoch's last batch now starts the next epoch at batch 0 for dataloaders without a length. | Open |
| 2026-11-27 | [flax #5664](https://github.com/google/flax/pull/5664) | nnx.cond, switch, while_loop and fori_loop no longer return results from old weights for bound-method branches in the simple and tree modes, and no longer keep every branch alive. | Open |
| 2026-11-27 | [unsloth-zoo #2949](https://github.com/unslothai/unsloth-zoo/pull/2949) | save_pretrained_merged(merged_16bit) now writes the trained label names and count for a classification head the base already had, instead of the base's. | Open |
| 2026-11-27 | [unsloth-zoo #2925](https://github.com/unslothai/unsloth-zoo/pull/2925) | save_pretrained_merged(merged_16bit) no longer raises for RoBERTa, XLM-RoBERTa and Electra classifiers; their trained heads are written with the merged model. | Open |
| 2026-11-27 | [unsloth #20011](https://github.com/unslothai/unsloth/pull/20011) | On Apple Silicon, SFTTrainer now appends EOS to plain string prompt / completion rows, so the model is taught to stop. | Open |
| 2026-11-27 | [pytorch-lightning #22245](https://github.com/Lightning-AI/pytorch-lightning/pull/22245) | Under manual optimization, a hook such as on_before_optimizer_step that logs no longer wipes the metrics training_step logged before it, so epoch values include the first batch. | Merged |
| 2026-11-27 | [unsloth-zoo #2923](https://github.com/unslothai/unsloth-zoo/pull/2923) | train_on_responses_only now trains the answer DeepSeek R1 and V3.1 write after a tool result, instead of masking it out of the loss. | Open |
| 2026-11-26 | [pytorch-lightning #22240](https://github.com/Lightning-AI/pytorch-lightning/pull/22240) | LearningRateFinder and BatchSizeFinder used as callbacks now reach the LR schedulers: fit calls configure_optimizers again after the search, instead of keeping the pre-search schedule. | Open |
| 2026-11-26 | [unsloth-zoo #2853](https://github.com/unslothai/unsloth-zoo/pull/2853) | train_on_responses_only no longer trains Gemma 4 and FunctionGemma models to write the tool results their templates render inside the model turn. | Merged |
| 2026-11-26 | [unsloth #19806](https://github.com/unslothai/unsloth/pull/19806) | save_pretrained_gguf(save_method='lora') now writes adapters that llama.cpp applies as trained for rsLoRA, PiSSA and OLoRA, instead of a silently wrong adapter. | Merged |

_Showing the 17 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
