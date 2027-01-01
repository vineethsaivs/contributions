# Open-source contributions

_Vineeth Sai · [@vineethsaivs](https://github.com/vineethsaivs) · auto-updated after every contribution · last updated January 1, 2027 at 4:30 AM PT_

| PRs | Merged | Open | Merge rate | Projects | Streak |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **744** | **422** | **226** | **81%** | **42** | **204 days** |

_3658 GitHub contributions in the last year · 116 in the last 7 days · 528 in the last 30._

## Bug reports

- [peft #4115](https://github.com/huggingface/peft/issues/4115): C3ALinear.forward rebinds x to each adapter's output, so with more than one active adapter the second one convolves the first one's result instead of the layer input.
- [peft #4094](https://github.com/huggingface/peft/issues/4094): reduce_intruder_dimension does not transpose the delta weight for fan_in_fan_out (GPT-2 Conv1D) or nn.Embedding LoRA layers, so the rebuilt adapter is wrong.
- [flax #5594](https://github.com/google/flax/issues/5594): nnx.GRUCell is missing the b_hn bias that its docstring and linen.GRUCell both specify.
- [trl #7221](https://github.com/huggingface/trl/issues/7221): Reproduced NaN entropy for valid zero-probability tokens, including finite float16 inputs; PyTorch categorical entropy remains finite.

## Recent activity

| Date | Project | What | Status |
|---|---|---|---|
| 2027-01-01 | [unsloth-zoo #4872](https://github.com/unslothai/unsloth-zoo/pull/4872) | Mistral Small 4 on a Mac has the attention scale that transformers uses. | Open |
| 2027-01-01 | [unsloth-zoo #4871](https://github.com/unslothai/unsloth-zoo/pull/4871) | Falcon-H1 on a Mac answers and trains as the same model as in transformers. | Open |
| 2027-01-01 | [unsloth-zoo #4870](https://github.com/unslothai/unsloth-zoo/pull/4870) | Batched prompts of Granite 4, Falcon-H1, OLMoE and five more families get the same answers as in transformers. | Open |
| 2027-01-01 | [unsloth-zoo #4869](https://github.com/unslothai/unsloth-zoo/pull/4869) | GLM-4.6V on a Mac gets the same token positions as in transformers. | Open |
| 2026-12-31 | [unsloth #29233](https://github.com/unslothai/unsloth/pull/29233) | `pooling_mode` is respected for encoder models and for inference loads. | Open |
| 2026-12-31 | [unsloth #29232](https://github.com/unslothai/unsloth/pull/29232) | Merging a LoRA trained on `lm_head` of a tied model no longer breaks the model. | Open |
| 2026-12-31 | [unsloth #29250](https://github.com/unslothai/unsloth/pull/29250) | LoRA classifiers on DeBERTa-v3 and on BERTs without a pooler answer the same after a reload. | Open |
| 2026-12-31 | [unsloth-zoo #4835](https://github.com/unslothai/unsloth-zoo/pull/4835) | gpt-oss on a Mac gets the same rotary positions as in transformers, in training and in chat. | Open |
| 2026-12-31 | [unsloth-zoo #4807](https://github.com/unslothai/unsloth-zoo/pull/4807) | Granite 4 LoRAs move between a Mac and PEFT in both directions without losing their MLP half. | Merged |
| 2026-12-31 | [unsloth-zoo #4806](https://github.com/unslothai/unsloth-zoo/pull/4806) | Chat rows with text around their pictures train on a Mac in the same order as in transformers. | Merged |
| 2026-12-31 | [unsloth #28954](https://github.com/unslothai/unsloth/pull/28954) | Exporting to Ollama after loading a LoRA again gives the same Modelfile as in the training session. | Merged |
| 2026-12-31 | [unsloth #28953](https://github.com/unslothai/unsloth/pull/28953) | Embedding models trained on several GPUs no longer see the same batches in every epoch. | Merged |
| 2026-12-30 | [unsloth #28759](https://github.com/unslothai/unsloth/pull/28759) | Fine-tuning Qwen3-ASR now trains on the transcripts, which were silently left out. | Merged |
| 2026-12-30 | [unsloth-zoo #4770](https://github.com/unslothai/unsloth-zoo/pull/4770) | DPO or KTO after SFT on a Mac is no longer pulled back to the untrained base model. | Merged |
| 2026-12-30 | [unsloth-zoo #4772](https://github.com/unslothai/unsloth-zoo/pull/4772) | GGUF files of LFM2, LFM2-MoE, LFM2-VL and Granite 4 H MoE made on a Mac now work in llama.cpp. | Merged |
| 2026-12-30 | [unsloth-zoo #4767](https://github.com/unslothai/unsloth-zoo/pull/4767) | A gpt-oss fine-tuned on a Mac can now be saved for transformers and llama.cpp, and a 16-bit gpt-oss loads. | Merged |

_Showing the 16 most recent. Open `index.html` for the full visual dashboard._

---
_Statuses are refreshed straight from the GitHub API, so this page reflects the live state of every pull request._
