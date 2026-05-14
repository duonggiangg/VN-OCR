# A. Method identity

| Field | Value |
|---|---|
| Method | TrOCR |
| Paper | TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models |
| Code / Repo | Microsoft UniLM TrOCR reference: https://github.com/microsoft/unilm/tree/master/trocr |
| Implementation used | HuggingFace TrOCR benchmark wrapper |
| Model group | Pretrained Vision-Encoder-Decoder Transformer OCR |
| Active comparison set | simpleHTR, AttentionHTR, TrOCR |
| Excluded method | HTR-Flor is canceled and is not included in future comparison tables. |

| Model | Model group | Input size | Tokenizer / Charset | Loss | Pretrained | Epoch | Batch size | CER | WER | Train time |
|---|---|---|---|---|---|---:|---:|---:|---:|---:|
| TrOCR | Pretrained Vision-Encoder-Decoder Transformer OCR | ViT processor default | Roberta subword tokenizer; fixed dataset charset used for audit only | Seq2Seq cross-entropy | microsoft/trocr-base-handwritten | 22 best / 27 stopped | 1 | 2.4466% | 6.9619% | 19.65 hours |

# B. Technical method description

TrOCR is an encoder-decoder OCR model. A vision transformer encoder processes the image, and a pretrained language decoder generates the text sequence. Unlike simpleHTR or AttentionHTR character-output heads, TrOCR does not directly predict from the fixed benchmark character list.

This benchmark uses `microsoft/trocr-base-handwritten` as the pretrained starting point. The tokenizer is a pretrained Roberta-style subword tokenizer. Vietnamese Unicode is preserved during label loading, decoding, and export; no ASCII normalization or accent stripping is applied.

# C. Adaptation for custom dataset

Crop_HS02DB was converted into CSV manifests for `train`, `val`, and `test`, preserving absolute `image_path`, `class_name`, and original `ground_truth`. The class name is extracted from the filename stem as everything after the first underscore.

The fixed dataset charset at `E:\OCR-HS02\Crop_HS02DB\charset.txt` is used only for audit and metadata. It is not used as TrOCR's output head because TrOCR uses a pretrained subword vocabulary. The unknown-character audit found no missing characters in train, validation, or test.

# D. Training configuration

Training used GPU acceleration with PyTorch `2.11.0+cu128` on an `NVIDIA GeForce RTX 3060`. Batch size was `1` because TrOCR is memory-heavy on 12GB VRAM. Gradient accumulation was set to `4`.

Training was performed in two stages. Stage 1 froze the encoder for 5 epochs with learning rate `1e-5`. Stage 2 resumed from the best checkpoint, unfroze the full model, and continued with learning rate `2e-6`. Gradient clipping used max norm `1.0`.

# E. Training summary

The best validation epoch was `22`, with validation CER `2.0845%`. Training stopped after epoch `27` due to early stopping: validation CER did not improve for the configured patience after the best epoch.

Validation used a subset during training (`max_valid_batches=1000`) to reduce runtime. Validation is used only for model selection; official benchmark values come from TEST only.

# F. Official TEST results

Official TEST folder: `E:\OCR-HS02\outputs\trocr\run_004\test_eval`

| Metric | Value |
|---|---:|
| TEST CER | 0.0244655981 / 2.4466% |
| TEST WER | 0.0696185444 / 6.9619% |
| TEST word accuracy | 0.8983550209 / 89.8355% |
| TEST set size | 8146 |
| Blank / whitespace prediction rate | 0.0% |
| Average GT length | 8.2309 |
| Average prediction length | 8.1981 |

CER/WER are computed after lowercasing both ground truth and prediction. Original Vietnamese text is preserved unchanged in prediction and qualitative exports.

Checkpoint used for TEST: `E:\OCR-HS02\outputs\trocr\run_004\checkpoints\trocr_best_cer`

# G. Per-class analysis

Several short or structured fields were recognized almost perfectly, including `33_tdgdpt`, `35_llct`, `37_tdnvtcn`, `47_hhdp`, `48_ndp`, `52_ttsk`, `55_nm`, and `56_ltbh`, all with average CER `0.0`.

The highest-error groups were:

| class_name | samples | avg CER | avg WER |
|---|---:|---:|---:|
| 05_tgk | 12 | 28.6806% | 50.0000% |
| 13_qxp | 161 | 15.2947% | 34.1615% |
| 10_nxp | 161 | 14.5543% | 34.2650% |
| 14_qqh | 157 | 13.7788% | 28.8747% |
| 11_nqh | 157 | 13.6802% | 29.6178% |
| 19_nohn | 179 | 7.0326% | 18.7501% |

# H. Failure analysis

Most remaining errors occur on ambiguous short fields, province/district/place names, and long address-style Vietnamese strings. The model sometimes substitutes a plausible Vietnamese phrase for a visually short or unclear label, such as predicting a longer phrase for a short location field.

Long Vietnamese fields remain harder because they require stable generation across many tokens. Short numeric or code-like fields are often accurate, but a single substitution can create high CER/WER for very short labels.

# I. Input schema

Dataset root:

```text
E:\OCR-HS02\Crop_HS02DB
├─ train/
├─ val/
└─ test/
```

Each split contains image files and matching `.txt` files with the same stem. Example: `CQ07_03_dvsdvc.jpg` and `CQ07_03_dvsdvc.txt`.

Class extraction rule: for a filename stem such as `CQ07_03_dvsdvc`, `class_name` is `03_dvsdvc`, meaning everything after the first underscore.

# J. Limitations

TrOCR is much heavier than the earlier methods. Batch size `1` was required on RTX 3060 12GB, and full training took about `19.65` hours. The model depends on the pretrained subword tokenizer, so the fixed dataset charset cannot be used as a direct output head.

Training validation used a subset for speed. Official TEST export evaluated the full test split and is the only official benchmark result.

# K. Comparison: original method vs custom dataset

The original TrOCR method is designed as a pretrained transformer OCR approach. On Crop_HS02DB, the pretrained model required careful fine-tuning to avoid catastrophic forgetting. Stable training required encoder freezing, low learning rates, gradient clipping, validation-based checkpointing, and early stopping.

Compared with the currently active methods, TrOCR achieved the strongest official TEST result so far. AttentionHTR official TEST CER/WER were `13.1050%` and `27.0008%`; TrOCR reached `2.4466%` CER and `6.9619%` WER. HTR-Flor is canceled and excluded from future comparison tables.
