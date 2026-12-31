# Northern Thai (Khummuang) speech recognition, CTC int8 ONNX

An ONNX conversion of the Khummuang model from the Thai-dialect corpus by SLSCU, for on-device use with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). It writes Northern Thai speech in Thai script. It does not translate.

The two files are in the [v1 release](../../releases/tag/v1).

| File | Bytes | SHA-256 |
|---|---|---|
| `slscu_ctc.int8.onnx` | 121,981,528 | `f87dad6c5340d2dcb6a02d083597d32d38089e0e7404520af27623bafc166c5c` |
| `tokens.txt` | 522 | `515a5860d4b484766cf0ac5123de625e70fce8700b480d4c99146943f1beff4f` |

## Original work

- Model: [SLSCU/thai-dialect_khummuang_model](https://huggingface.co/SLSCU/thai-dialect_khummuang_model), CC BY-SA 4.0
- Corpus: [SLSCU/thai-dialect-corpus](https://github.com/SLSCU/thai-dialect-corpus)
- Paper: Suwanbandit et al., "Thai Dialect Corpus and Transfer-based Curriculum Learning Investigation for Dialect Automatic Speech Recognition", INTERSPEECH 2023, [doi:10.21437/Interspeech.2023-1828](https://doi.org/10.21437/Interspeech.2023-1828)

## Changes made

- Only the encoder and its CTC output were exported to ONNX. The attention decoder is not included.
- Weights were quantized to int8.
- The token list was written as a sherpa-onnx `tokens.txt` (`<space>` is `▁`).

No retraining was done. The authors of the original model have not reviewed or endorsed this conversion.

## Use

Input is 16 kHz mono speech. The files open in sherpa-onnx 2.0.1 as an offline Omnilingual CTC model.

In our own check on 150 sentences from the corpus development set, the character error rate was 0.077. On six of those sentences chosen for low overlap with the training text it was 0.27, so expect more errors on everyday speech. Standard Thai is recognized poorly (0.44).

## License

[CC BY-SA 4.0](LICENSE), the same license as the original model.
