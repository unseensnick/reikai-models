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

## models-2

SAM 2.1 tiny, which cuts out each bubble's shape so the page's lettering can be cleaned without touching its outline. Each model file is beside the weights file it names, so all four keep the names they were published under.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `vision_encoder_int8.onnx` | 440,423 | `d848e08b747ba44ee59b31246988528d5ecc67d1e1c0a2f5c08395c86d92176f` | Apache-2.0 |
| `vision_encoder_int8.onnx_data` | 52,573,088 | `4359d45f8aafcbc69f945e714af7fb06b74b24c753b5af86b6a230ecd0e737bc` | Apache-2.0 |
| `prompt_encoder_mask_decoder_int8.onnx` | 289,885 | `e53727dc441a3c8716dd4a606d5bbf920e33e7545d1a6ff843c9fb804c7d19b6` | Apache-2.0 |
| `prompt_encoder_mask_decoder_int8.onnx_data` | 8,662,016 | `fdb3179a32388267a944a416c0f992c77a138b69a4bfd94f0bbf7089430d7489` | Apache-2.0 |

### Sources and changes

- All four are the files of the same names in `onnx/` of [onnx-community/sam2.1-hiera-tiny-ONNX](https://huggingface.co/onnx-community/sam2.1-hiera-tiny-ONNX) at revision `b9034919d2d898944252ac8984061e0efa48ed21`, unchanged. That repository exported and compressed [facebook/sam2.1-hiera-tiny](https://huggingface.co/facebook/sam2.1-hiera-tiny) (revision `de431c4043854a71d8101e17995dfe596bf101a5`).

### Licences and credit

- **SAM 2.1** by [Meta](https://github.com/facebookresearch/sam2), under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)), in the ONNX export and int8 compression by [onnx-community](https://huggingface.co/onnx-community), under the same licence.

## models-3

LaMa tuned on manga and anime, which fills the art behind lettering a page erase took away.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `lama_manga.onnx` | 208,244,411 | `d88053fe8a1b412f67af091dd84bfd02dd7a0750d153f5d9aad55a84662472d5` | MIT and Apache-2.0 |

### Sources and changes

- `lama_manga.onnx` is made from `lama_large_512px.ckpt` of [dreMaz/AnimeMangaInpainting](https://huggingface.co/dreMaz/AnimeMangaInpainting) at revision `2953a4e935bf01ad1471f6cbfd26ab81abeeb92d` (SHA-256 `11d30fbb3000fb2eceae318b75d9ced9229d99ae990a7f8b3ac35c8d31f2c935`). Changes: exported to ONNX with its input size left open (height and width each a multiple of 32), and each Fourier layer written as matrix products built from the input's size in place of its FFT, which ONNX Runtime runs slowly at sizes that are not a power of two. The weights are unchanged; on a random 512 x 512 test its output is within 0.001 of the original's, on a 0 to 255 scale.
- Inputs: `image` (1, 3, H, W) RGB in 0 to 1, `mask` (1, 1, H, W) of 0 or 1. Output (1, 3, H, W) RGB in 0 to 255.

### Licences and credit

- The manga and anime fine-tune by [dreMaz](https://huggingface.co/dreMaz), under the MIT License ([LICENSES/MIT.txt](LICENSES/MIT.txt)).
- It starts from **Big LaMa** by [Roman Suvorov et al.](https://github.com/advimman/lama), under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).

## models-4

PP-OCRv5's text recogniser, which reads the original lettering a second time so a misreading by the model that reads the page can be caught before it is translated.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `ppocrv5_rec.onnx` | 16,534,782 | `da72dc72ca4dc220df0dfde68c1dedc31c58d3e76a25871122e5056227d50092` | Apache-2.0 |
| `ppocrv5_rec_dict.txt` | 74,012 | `d1979e9f794c464c0d2e0b70a7fe14dd978e9dc644c0e71f14158cdf8342af1b` | Apache-2.0 |

### Sources and changes

- `ppocrv5_rec.onnx` is `inference.onnx` from [PaddlePaddle/PP-OCRv5_mobile_rec_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec_onnx) at revision `ed152b8b495f84de93cda5709d768548a9127622`, unchanged apart from its name.
- `ppocrv5_rec_dict.txt` is the `PostProcess.character_dict` list of that repository's `inference.yml` (SHA-256 `5dfeb2777f6d0db8177d8128a8acfcf6e6276dc4ac73ea3bf0dc06d6a5e85d8e`), one entry per line in its order, with nothing added or removed. The model's 18,385 output classes are a blank, these 18,383 entries, then a space, as PaddleOCR's `CTCLabelDecode` reads them.
- Input: `x` (1, 3, 48, W), a text line turned to run left to right, scaled to a height of 48, its channels in BGR order (as PaddleOCR decodes images), each in -1 to 1.

### Licences and credit

- **PP-OCRv5** by [PaddlePaddle](https://github.com/PaddlePaddle/PaddleOCR), under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).

## models-5

comic-translate's bubble detector, which finds each speech bubble on a page, so its lettering is grouped, erased and lettered bubble by bubble. It takes the place of SAM (models-2), which the app no longer fetches.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `detector-v4-s_int8.onnx` | 11,120,765 | `5fe9e4f576e49d4e7e8b0e029d6d3cdc252abd4694113e1cae120e62c931ea79` | Apache-2.0 |

### Sources and changes

- `detector-v4-s_int8.onnx` is the file of the same name in [ogkalu/comic-text-and-bubble-detector](https://huggingface.co/ogkalu/comic-text-and-bubble-detector) at revision `16e8a622f91fabc6b5b65c96d32d1183f8843546`, unchanged.
- Inputs: `images` (1, 3, 640, 640), the page resized whole, RGB in 0 to 1; `orig_target_sizes` (1, 2), the page's width and height as int64. Outputs: `labels` (1, 300), `boxes` (1, 300, 4) as x0, y0, x1, y1 in the page's pixels, and `scores` (1, 300). Classes: 0 a bubble, 1 text in a bubble, 2 text outside a bubble.

### Licences and credit

- **Comic text and bubble detector** by [ogkalu](https://huggingface.co/ogkalu), an RT-DETR-v2 r50vd model fine-tuned on about 11,000 manga, webtoon, manhua and western comic images, under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).
- It is built on **RT-DETR** by [Wenyu Lv et al.](https://github.com/lyuwenyu/RT-DETR), under the Apache License 2.0.

## models-6

PP-OCRv5's Korean text recogniser, which reads a Korean page's lettering a second time, so a misreading by the model that reads the page can be caught before it is translated, as models-4's recogniser does for Japanese and Chinese.

| File | Bytes | SHA-256 | Licence |
|---|---|---|---|
| `ppocrv5_korean_rec.onnx` | 13,418,787 | `92f0b7785e64fc9090106a241cf4c1eb97472824558272751b88a2a4476d3a08` | Apache-2.0 |
| `ppocrv5_korean_rec_dict.txt` | 47,451 | `a88071c68c01707489baa79ebe0405b7beb5cca229f4fc94cc3ef992328802d7` | Apache-2.0 |

### Sources and changes

- `ppocrv5_korean_rec.onnx` is `inference.onnx` from [PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx](https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx) at revision `5c6f574b8e2230adf4287b33e736d71b9fabd28e`, unchanged apart from its name.
- `ppocrv5_korean_rec_dict.txt` is the `PostProcess.character_dict` list of that repository's `inference.yml` (SHA-256 `f757fa1c40e99edcf27e9cce879b93eb2a51fa46f5ef39095689b8c37dd75998`), one entry per line in its order, with nothing added or removed. The model's 11,947 output classes are a blank, these 11,945 entries, then a space, as PaddleOCR's `CTCLabelDecode` reads them.
- Input: `x` (1, 3, 48, W), as models-4's recogniser takes it.

### Licences and credit

- **PP-OCRv5** by [PaddlePaddle](https://github.com/PaddlePaddle/PaddleOCR), under the Apache License 2.0 ([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)).

## test-pages-2

Test data, not a model: ten comic pages run through the manga translation spike, with what each stage of it answered (the page, the text detector's mask, the regions and their English, each bubble shape, the erase, each fill stage and inpainting patch, and every lettering width and line), for the app's page erase, fill and lettering parity tests. Reikai's CI downloads it and replays the app's own erase, fill and lettering against it; the app never does. Earlier test-pages sets, recorded against earlier versions of the spike, were deleted.

| File | Bytes | SHA-256 |
|---|---|---|
| `test-pages-2.zip` | 105,254,220 | `6b8cc8ba29c23a4c206e339e442db7ee02f90cd91975dc1909ae0ba9ca6e91c6` |

### Pages and credit

- **いけいけ！百科事典娘**, 描いた人 カスガ / **Go Go! Encyclopedia Girls**, drawn by Kasuga: pages 1 and 2 from Wikimedia Commons, under CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0/), scaled up, with one of them lettered over in English. Everything in the set made from them is shared under the same licence.
- **正チャンの其後** (1926), 小星 作, 東風人 絵: two pages from 国立国会図書館デジタルコレクション (info:ndljp/pid/1717943), public domain.
- **서울,메밀꽃**, 기증 고성하, 공유마당, 기증저작물 자유이용: slices of episodes 1 and 3.
- **國防online: 攜手同心、共渡難關** (2018), 國防部軍事新聞通訊社, via Wikimedia Commons: two pages, free use with attribution, and one of them with its English lettered over the original without erasing it, as a scanlation that skipped the clean does.

The English and the lettering in the recordings are machine output made for testing, not translations of these works. The zip's `README.md` says how each page was made.
