# AttentionHTR - Method 3 Benchmark

## A. Method identity

- Method name: `AttentionHTR`
- Paper: `AttentionHTR: Handwritten Text Recognition Based on Attention Encoder-Decoder Networks`
- Authors: Dmitrijs Kass, Ekta Vats
- Venue/year: DAS 2022
- Code / Repo: `https://github.com/dmitrijsk/AttentionHTR`
- Model group: `Attention encoder-decoder HTR`
- Official run: `E:\OCR-HS02\outputs\attention_htr\run_002`
- Official TEST folder: `E:\OCR-HS02\outputs\attention_htr\run_002\test_eval`

## B. Technical method description

AttentionHTR is an encoder-decoder HTR model. The configured architecture is `TPS + ResNet + BiLSTM + Attention`. The TPS module normalizes the input image geometry, ResNet extracts visual features, BiLSTM models the feature sequence, and the attention decoder generates the text character by character.

The decoder uses internal control tokens `[GO]` and `[s]`. `[GO]` starts decoding, while `[s]` marks the end of sequence. These tokens are internal only: they are not part of the dataset charset, are removed from exported predictions, and are excluded before CER/WER computation.

- Framework: `PyTorch 2.11.0+cu128`
- GPU: `NVIDIA GeForce RTX 3060`
- Input size: `100x32`
- Decoder: character-level attention decoder
- Loss: cross entropy with `[GO]` padding ignored
- Charset source: fixed dataset charset
- Charset size: `165`
- Number of output classes: `167`, equal to `165 + [GO] + [s]`

## C. Adaptation for custom dataset

The original repository expects LMDB datasets. For `Crop_HS02DB`, a controlled custom pipeline was added to prepare LMDB files from the existing `train`, `val`, and `test` image/text split folders.

Main adaptations:

- Used fixed dataset charset from `E:\OCR-HS02\Crop_HS02DB\charset.txt`.
- Preserved Vietnamese Unicode exactly.
- Did not normalize Vietnamese text to ASCII.
- Did not strip accents.
- Preserved original text for export and display.
- Used lowercase-normalized text only for CER/WER.
- Preserved `image_path` and `class_name` metadata for benchmark export.
- Extracted `class_name` from the filename stem after the first underscore.
- Added benchmark output schema under `outputs/attention_htr/run_002/test_eval`.

The fixed charset is used for fair comparison across methods, so every OCR/HTR method uses the same character universe instead of rebuilding a method-specific charset.

## D. Training configuration

- Dataset: `E:\OCR-HS02\Crop_HS02DB`
- Train split: `train`
- Validation split: `val`
- TEST split: `test`
- Batch size: `32`
- Epochs: `30`
- Learning rate: `1.0`
- Optimizer: Adadelta with learning rate `1.0`, rho `0.95`, eps `1e-8`
- Input size: `100x32`
- Charset size: `165`
- Number of classes: `167`
- Batch max length during training: `63`
- Batch max length during official TEST export: `64`, to include the longest TEST label
- Device: GPU
- GPU: `NVIDIA GeForce RTX 3060`
- Train time: `5141.795789480209` seconds, about `85.70` minutes
- Checkpoint used for TEST: `E:\OCR-HS02\outputs\attention_htr\run_002\checkpoints\attention_htr_best_cer.pth`
- Checkpoint source: best validation CER

The `learning_rate=1.0` value is correct for this run because the controlled AttentionHTR training path uses the repository's default Adadelta optimizer configuration.

Training command recorded in metadata:

```powershell
python benchmark_custom.py --mode train --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --output_dir E:\OCR-HS02\outputs\attention_htr\run_002 --test_export_dir E:\OCR-HS02\outputs\attention_htr\run_002\test_eval --charset_path E:\OCR-HS02\Crop_HS02DB\charset.txt --batch_size 32 --eval_batch_size 32 --epochs 30
```

## E. Training summary

- Training history exists from epoch 1 to epoch 30.
- Best validation epoch: `29`.
- Best validation CER: `0.1287812582403777`, or `12.8781%`.
- Epoch 30 validation CER: `0.1299569849635058`, or `12.9957%`.
- Epoch 30 validation WER: `0.25385837269398936`, or `25.3858%`.
- Epoch 30 validation word accuracy: `0.6902998889300259`, or `69.0300%`.
- Final checkpoint for official TEST used the saved best validation CER checkpoint from epoch 29.

Validation is used only for model selection and training analysis. The official benchmark result below uses TEST only.

## F. Official TEST results

Official TEST command recorded in `metrics.json`:

```powershell
python benchmark_custom.py --mode test_export --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --output_dir E:\OCR-HS02\outputs\attention_htr\run_002 --test_export_dir E:\OCR-HS02\outputs\attention_htr\run_002\test_eval --charset_path E:\OCR-HS02\Crop_HS02DB\charset.txt --checkpoint_path E:\OCR-HS02\outputs\attention_htr\run_002\checkpoints\attention_htr_best_cer.pth --batch_size 32 --eval_batch_size 32 --batch_max_length 64
```

Official TEST metrics:

- Final TEST CER: `0.13105023491526036`, or `13.1050%`.
- Final TEST WER: `0.2700081689186778`, or `27.0008%`.
- TEST word accuracy: `0.6881905229560521`, or `68.8191%`.
- TEST set size exported: `8146`.
- Blank or whitespace prediction rate: `0.0`, or `0.0000%`.
- Average ground-truth length: `8.230910876503806`.
- Average prediction length: `8.350478762582863`.

CER/WER are computed after lowercasing both ground truth and prediction. Original Vietnamese text remains unchanged in `predictions.csv`, `per_sample_metrics.csv`, and qualitative samples.

Mandatory benchmark table:

| Model | Model group | Input size | Tokenizer / Charset | Loss | Pretrained | Epoch | Batch size | CER | WER | Train time |
|---|---|---:|---|---|---|---:|---:|---:|---:|---:|
| AttentionHTR | Attention encoder-decoder HTR | 100x32 | Fixed dataset charset, 165 chars; `[GO]`, `[s]` internal | Cross entropy | No external pretrained checkpoint used for official run | 30 | 32 | 0.131050 / 13.1050% | 0.270008 / 27.0008% | 5141.80s |

## G. Per-class analysis

Best classes by average CER:

| class_name | samples | avg CER | avg WER | avg GT len | avg pred len |
|---|---:|---:|---:|---:|---:|
| `36_qlnn` | 47 | 0.007092 / 0.7092% | 0.021277 / 2.1277% | 4.85 | 4.85 |
| `33_tdgdpt` | 178 | 0.007946 / 0.7946% | 0.011236 / 1.1236% | 11.67 | 11.68 |
| `56_ltbh` | 175 | 0.010286 / 1.0286% | 0.022857 / 2.2857% | 3.35 | 3.35 |
| `57_lcgdcs` | 178 | 0.011236 / 1.1236% | 0.022472 / 2.2472% | 3.63 | 3.63 |
| `34_tdcmcn` | 178 | 0.013644 / 1.3644% | 0.022472 / 2.2472% | 7.22 | 7.21 |

Hardest classes by average CER:

| class_name | samples | avg CER | avg WER | avg GT len | avg pred len |
|---|---:|---:|---:|---:|---:|
| `05_tgk` | 12 | 0.650231 / 65.0231% | 0.916667 / 91.6667% | 5.08 | 5.17 |
| `19_nohn` | 179 | 0.600858 / 60.0858% | 0.741079 / 74.1079% | 44.82 | 50.30 |
| `04_hvtks` | 180 | 0.509716 / 50.9716% | 0.781481 / 78.1481% | 12.89 | 13.23 |
| `11_nqh` | 157 | 0.506514 / 50.6514% | 0.776008 / 77.6008% | 7.53 | 7.69 |
| `14_qqh` | 157 | 0.481993 / 48.1993% | 0.760085 / 76.0085% | 7.53 | 7.44 |

The easiest classes are mostly short or structurally consistent fields. The hardest classes include fields with longer Vietnamese phrases, similar-looking administrative names, or smaller sample counts.

## H. Failure analysis

Common failure patterns:

- Long Vietnamese fields remain harder than short numeric/code fields.
- Fields such as organization names and department names can be confused with semantically or visually similar classes.
- WER is higher than CER because a small number of character errors can make an entire word incorrect.
- Some predictions have approximately correct length but substitute a different plausible phrase.
- The model does not collapse to blank output; blank rate is `0.0`.

Qualitative examples from official TEST:

| class_name | Ground truth | Prediction | CER | WER |
|---|---|---|---:|---:|
| `01_cqqlvc` | `CQ07` | `CQ07` | 0.000000 | 0.000000 |
| `02_shvc` | `VC07` | `VC01` | 0.250000 | 1.000000 |
| `03_dvsdvc` | `Phòng dịch vụ khách hàng` | `Phòng Quản lý chất lượng` | 0.541667 | 0.800000 |
| `04_hvtks` | `HỒ VĂN TÂM` | `HỒ GIA THAN` | 0.600000 | 0.666667 |
| `06_sn` | `18` | `18` | 0.000000 | 0.000000 |
| `07_st` | `1` | `1` | 0.000000 | 0.000000 |
| `08_sn` | `1963` | `1963` | 0.000000 | 0.000000 |

## I. Input schema

Dataset structure:

```text
E:\OCR-HS02\Crop_HS02DB\
  train\
  val\
  test\
  charset.txt
```

Each split contains image files and matching `.txt` labels. For example:

```text
train\CQ07_03_dvsdvc.jpg
train\CQ07_03_dvsdvc.txt
```

Pairing rule:

```text
same filename stem + image extension / .txt
```

Class extraction rule:

```text
class_name = everything after the first underscore in the filename stem
```

Example:

```text
CQ07_03_dvsdvc.jpg -> 03_dvsdvc
```

The dataset is represented internally as LMDB for AttentionHTR compatibility, while sidecar metadata preserves original image paths, labels, and class names.

## J. Limitations

- The initial TEST export used `batch_max_length=63`, inherited from the train split, while TEST contains one label of length `64`. The final official TEST export was regenerated with `batch_max_length=64`, includes all `8146` TEST samples, and reports the final metrics in this document.
- AttentionHTR uses an autoregressive attention decoder, so inference is slower and more complex than CTC-only baselines.
- The model uses fixed input size `100x32`; very long or wide text fields may lose detail after resizing.
- No external pretrained checkpoint was used for the official Vietnamese charset run because changing charset size affects decoder output compatibility.
- Final cross-method report is intentionally not generated here.

## K. Comparison: original method vs custom dataset

The original AttentionHTR work reports strong results on IAM/Imgur-style word-level handwriting, with transfer learning and attention improving over CTC alternatives. Those reported numbers are not directly comparable to `Crop_HS02DB` because the dataset, language, charset, field structure, and evaluation split differ.

On `Crop_HS02DB`, AttentionHTR achieves official TEST CER `13.1050%` and WER `27.0008%`. This is a valid runnable baseline because it trains end-to-end, preserves Vietnamese Unicode, evaluates on TEST only, exports full benchmark artifacts, and avoids blank-collapse behavior.

Within the current project state, AttentionHTR currently outperforms SimpleHTR and HTR-Flor on official TEST CER/WER. This statement is method-level context only; the final consolidated cross-method comparison report will be generated later after all selected methods are complete.
