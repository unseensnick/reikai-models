# Reikai models

Model files the [Reikai](https://github.com/unseensnick/Reikai) app downloads, on first use and only after asking, to translate manga pages on the device.

Each release is a fixed set. A file in a release is never replaced: a changed file goes out in a new release. The app pins every file by its SHA-256 and discards a download that does not match.

## models-1

The free page reader: a text detector that finds the lettering on a page, and manga-ocr, which reads it.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `ppocrv5_det.onnx` | 4,826,518 | `a431985659dc921974177a95adcfbb90fd9e51989a5e04d70d0b75f597b6e61d` | Apache-2.0 |
| `mangaocr_encoder_int8.onnx` | 86,967,805 | `2c56cd3466b2671efed0f20e5c53b478ea2d7b0d55cf92c4d31ea08583e27b0d` | Apache-2.0 |
| `mangaocr_decoder_int8.onnx` | 29,627,952 | `8eddd6678ec26b6b66ad9097792f3329717d7ea01c1a1324324c50c037ec138a` | CC BY-SA 4.0 |
| `mangaocr_vocab.txt` | 24,072 | `344fbb6b8bf18c57839e924e2c9365434697e0227fac00b88bb4899b78aa594d` | CC BY-SA 4.0 |

### Sources and changes

- `ppocrv5_det.onnx` is `inference.onnx` from [PaddlePaddle/PP-OCRv5_mobile_det_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx) at revision `e6f4fa85f00e168c862bc462aebca69eef9b3d3d`, unchanged apart from its name.
- `mangaocr_encoder_int8.onnx` and `mangaocr_decoder_int8.onnx` are made from [kha-white/manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) at revision `aa6573bd10b0d446cbf622e29c3e084914df9741` (its `pytorch_model.bin`, SHA-256 `c63e0bb5b3ff798c5991de18a8e0956c7ee6d1563aca6729029815eda6f5c2eb`). Changes: exported to ONNX with `optimum-cli export onnx --task image-to-text`, then the weights quantised to 8 bits with ONNX Runtime's `quantize_dynamic` (`QuantType.QUInt8`).
- `mangaocr_vocab.txt` is the `vocab.txt` of manga-ocr-base at the revision above, which is byte for byte the `vocab.txt` of [cl-tohoku/bert-base-japanese-char-v2](https://huggingface.co/cl-tohoku/bert-base-japanese-char-v2) at revision `e17e40a15857ad47d63f6eb4cc9fb62c136d2301`, unchanged apart from its name.

### Licences and credit

- **PP-OCRv5** by [PaddlePaddle](https://github.com/PaddlePaddle/PaddleOCR), under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).
- **Manga OCR** by [kha-white](https://github.com/kha-white/manga_ocr), published under the Apache License 2.0. Its image encoder starts from [facebook/deit-base-patch16-224](https://huggingface.co/facebook/deit-base-patch16-224) (Apache License 2.0).
- Its text decoder and its vocabulary start from **BERT base Japanese (character tokenization, v2)** by the [Tohoku NLP Group](https://huggingface.co/cl-tohoku), under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The decoder and the vocabulary are shared here under CC BY-SA 4.0 as well, with this credit and the changes listed above.
