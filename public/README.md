# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated December 30, 2026 at 12:52 PM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **732** | **412** | **225** | **81%** | **42** | **202 days** |

_3625 GitHub contributions in the last year · 144 in the last 7 days · 511 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2026-12-30 | [unsloth #28759](https://github.com/unslothai/unsloth/pull/28759) | Fine-tuning Qwen3-ASR now trains on the transcripts, which were silently left out. | Open |
| 2026-12-30 | [unsloth-zoo #4770](https://github.com/unslothai/unsloth-zoo/pull/4770) | DPO or KTO after SFT on a Mac is no longer pulled back to the untrained base model. | Open |
| 2026-12-30 | [unsloth-zoo #4772](https://github.com/unslothai/unsloth-zoo/pull/4772) | GGUF files of LFM2, LFM2-MoE, LFM2-VL and Granite 4 H MoE made on a Mac now work in llama.cpp. | Open |
| 2026-12-30 | [unsloth-zoo #4767](https://github.com/unslothai/unsloth-zoo/pull/4767) | A gpt-oss fine-tuned on a Mac can now be saved for transformers and llama.cpp, and a 16-bit gpt-oss loads. | Open |
| 2026-12-29 | [unsloth-zoo #4689](https://github.com/unslothai/unsloth-zoo/pull/4689) | SFT now says when a base model's end-of-turn token cannot be learned by a LoRA, and prints the setting that fixes it. | Open |
| 2026-12-29 | [unsloth-zoo #4688](https://github.com/unslothai/unsloth-zoo/pull/4688) | A model merged to 16-bit on a Mac now opens in transformers with its trained weights and not random ones. | Merged |
| 2026-12-29 | [unsloth-zoo #4684](https://github.com/unslothai/unsloth-zoo/pull/4684) | Llama 4's picture placeholder tokens are now left out of the labels, as for the other vision models. | Merged |
| 2026-12-29 | [unsloth #28202](https://github.com/unslothai/unsloth/pull/28202) | GKD with the Liger kernel and `teacher_model = "base"` now learns from the base model and not from itself. | Open |
| 2026-12-28 | [unsloth #27802](https://github.com/unslothai/unsloth/pull/27802) | Training a second LoRA after `merge_and_unload()` no longer drops the first one from the exported model. | Merged |
| 2026-12-28 | [unsloth-zoo #4615](https://github.com/unslothai/unsloth-zoo/pull/4615) | Qwen3-VL's eval_loss on a Mac now includes the image features added to the first decoder layers. | Merged |
| 2026-12-28 | [unsloth-zoo #4614](https://github.com/unslothai/unsloth-zoo/pull/4614) | Short audio clips in a Phi-4-multimodal batch no longer change with the longest clip beside them. | Merged |
| 2026-12-28 | [unsloth-zoo #4605](https://github.com/unslothai/unsloth-zoo/pull/4605) | Preference and GRPO training on a Mac now reads a video's frame rate, as SFT and inference do. | Merged |
| 2026-12-27 | [unsloth #27555](https://github.com/unslothai/unsloth/pull/27555) | The frozen teacher of a base-model distillation reads clean embeddings when NEFTune is on. | Merged |
| 2026-12-27 | [unsloth-zoo #4533](https://github.com/unslothai/unsloth-zoo/pull/4533) | gpt-oss fine-tuned on multi-turn chats learns to stop after every answer, not only the last. | Merged |
| 2026-12-27 | [unsloth-zoo #4532](https://github.com/unslothai/unsloth-zoo/pull/4532) | DeepSeek V4 on a Mac no longer loses half of each short-range memory block while it writes. | Merged |
| 2026-12-27 | [unsloth-zoo #4531](https://github.com/unslothai/unsloth-zoo/pull/4531) | DeepSeek V4 on a Mac could read its own answer while it was trained on it; now it cannot. | Merged |
| 2026-12-27 | [unsloth-zoo #4488](https://github.com/unslothai/unsloth-zoo/pull/4488) | Fine-tuning Qwen3, GLM-4.5 or Gemma 4 on multi-turn reasoning chats no longer teaches the model to skip its reasoning in a new chat. | Merged |

_Showing the 17 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
