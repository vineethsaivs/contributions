# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 18, 2026 at 10:36 AM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **670** | **358** | **222** | **80%** | **42** | **190 days** |

_3337 GitHub contributions in the last year · 126 in the last 7 days · 541 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-18 | [unsloth-zoo #3986](https://github.com/unslothai/unsloth-zoo/pull/3986) | CPU LoRA with default targets on DeepSeek style MoE models keeps training the dense and shared expert MLPs when lora_dropout, DoRA or a layer filter is set. | Open |
| 2026-12-18 | [unsloth-zoo #3984](https://github.com/unslothai/unsloth-zoo/pull/3984) | train_on_responses_only no longer trains on padding when a numpy-formatted split has rows of unequal length. | Open |
| 2026-12-18 | [unsloth #24431](https://github.com/unslothai/unsloth/pull/24431) | Studio DPO, ORPO, KTO and GRPO runs now train with each row's system column instead of dropping it. | Open |
| 2026-12-17 | [unsloth #24220](https://github.com/unslothai/unsloth/pull/24220) | Studio GRPO progress shows the step total TRL actually runs, not one step too many per epoch. | Merged |
| 2026-12-17 | [unsloth #24219](https://github.com/unslothai/unsloth/pull/24219) | Studio GRPO numeric_match scores -$5 and the Unicode minus as negative numbers instead of positive ones. | Merged |
| 2026-12-17 | [unsloth #24216](https://github.com/unslothai/unsloth/pull/24216) | Studio GRPO and DPO, ORPO and KTO datasets with User, Assistant or System roles are read the same as lowercase ones. | Merged |
| 2026-12-16 | [unsloth #24004](https://github.com/unslothai/unsloth/pull/24004) | RawTextDataLoader tokenized chunks start with BOS, so continued pretraining no longer trains without it. | Merged |
| 2026-12-16 | [unsloth #24002](https://github.com/unslothai/unsloth/pull/24002) | Studio keeps the system prompt of datasets that name the column system_prompt or system_instruction. | Merged |
| 2026-12-16 | [unsloth-zoo #3881](https://github.com/unslothai/unsloth-zoo/pull/3881) | MLX get_peft_model skips wrapping when the model already has LoRA adapters, so a reloaded adapter can be trained and saved again. | Merged |
| 2026-12-15 | [unsloth-zoo #3793](https://github.com/unslothai/unsloth-zoo/pull/3793) | MLX get_peft_model raises a clear ValueError for r=0, a negative r or a non-integer r, as the CPU path does. | Merged |
| 2026-12-15 | [unsloth-zoo #3792](https://github.com/unslothai/unsloth-zoo/pull/3792) | On the MLX trainer, report_to wandb names the run from run_name and report_to tensorboard writes to logging_dir. | Merged |
| 2026-12-15 | [unsloth #23708](https://github.com/unslothai/unsloth/pull/23708) | Studio's audio training path uses warmup_ratio when no warmup_steps is given, as the text, embedding, decision and MLX paths do. | Merged |
| 2026-12-14 | [unsloth-zoo #3761](https://github.com/unslothai/unsloth-zoo/pull/3761) | With save_total_limit=1 the MLX trainer keeps a single checkpoint when the best checkpoint is also the newest, as HF does. | Merged |
| 2026-12-14 | [unsloth #23564](https://github.com/unslothai/unsloth/pull/23564) | unsloth train rejects a negative learning rate, batch_size 0, lora_r 0, lora_dropout 1.5 and similar out-of-range numbers with exit 2, as the Studio API does. | Merged |
| 2026-12-14 | [unsloth-zoo #3760](https://github.com/unslothai/unsloth-zoo/pull/3760) | FastCPUModel.get_peft_model treats loftq_config = {}, the GPU default for no LoftQ, as no LoftQ, so stacked MoE expert LoRA is no longer blocked. | Merged |
| 2026-12-13 | [tunix #3758](https://github.com/google/tunix/pull/3758) | parse_mesh_config raises its documented ValueError, not a raw SyntaxError, for a mesh string with an unclosed bracket. | Open |
| 2026-12-13 | [flax #5691](https://github.com/google/flax/pull/5691) | del l[i], l.pop(i) and del l[a:b] on an nnx.List no longer leave a stale copy of the last item behind. | Open |
| 2026-12-13 | [tunix #3757](https://github.com/google/tunix/pull/3757) | TokenizerAdapter.apply_chat_template keeps multimodal list content as parts and accepts a message with no content key. | Open |

_Showing the 18 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
