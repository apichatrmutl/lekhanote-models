# Lekhanote models

Model files downloaded by the Lekhanote app (Office Apps, Thailand) after install.

## w2v2-th-int8-v1: Thai speech recognition

| File | Size | SHA-256 |
|---|---|---|
| `th-w2v2.int8.onnx` | 355,111,378 B | `174f58743a227ef9637fb4867dddf7728855e226eff087b3314ce9b1588548b7` |
| `th-w2v2-tokens.txt` | 482 B | `ecf6486aa52d0a62e2b4e26e735d048495ed68adfb33432509fb36a227345582` |

Download them from the [w2v2-th-int8-v1 release](../../releases/tag/w2v2-th-int8-v1).

**Source:** [airesearch/wav2vec2-large-xlsr-53-th](https://huggingface.co/airesearch/wav2vec2-large-xlsr-53-th) by AIResearch.in.th and VISTEC-depa, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). That model is fine-tuned from [facebook/wav2vec2-large-xlsr-53](https://huggingface.co/facebook/wav2vec2-large-xlsr-53) (Meta AI, Apache-2.0) on Thai Common Voice 7.0.

**Changes made by Office Apps:**
- exported to ONNX, raw-waveform input with the normalisation inside the graph, CTC logits output;
- int8 dynamic quantization of MatMul/Gemm weights;
- vocabulary written as `tokens.txt` for sherpa-onnx.

The weights were not retrained.

**Licence:** these adapted files are shared under the same licence, [CC BY-SA 4.0](LICENSE). No warranty.
