# AttentionHTR Custom Dataset Adaptation Plan

## A. Current AttentionHTR Pipeline

### LMDB Dataset Expectation

AttentionHTR expects datasets in LMDB format, following the Clova AI deep-text-recognition-benchmark convention.

LMDB keys:

```text
image-000000001
label-000000001
num-samples
```

The repository provides `model/create_lmdb_dataset.py`, which creates LMDB from a `gt.txt` manifest.

Manifest format:

```text
relative_image_path<TAB>ground_truth
```

Current reader:

```text
model/dataset.py
```

Important behavior:

- `hierarchical_dataset()` recursively searches leaf folders under the dataset root.
- Each leaf folder is opened as one LMDB dataset.
- `LmdbDataset` reads `label-%09d` as UTF-8.
- Labels longer than `batch_max_length` are filtered unless `--data_filtering_off` is used.
- Labels containing characters outside `opt.character` are filtered or cleaned.

### Training Entrypoint

Training entrypoint:

```text
model/train.py
```

Recommended architecture arguments from README:

```text
--Transformation TPS
--FeatureExtraction ResNet
--SequenceModeling BiLSTM
--Prediction Attn
```

Training creates:

```text
model/saved_models/<exp_name>/
```

and saves checkpoints such as:

```text
checkpoint-seed<manualSeed>.pth
best_accuracy.pth
best_norm_ED.pth
```

### Test / Inference Entrypoint

Test entrypoint:

```text
model/test.py
```

It loads:

```text
--saved_model <checkpoint.pth>
--eval_data <lmdb_eval>
```

and writes native logs under:

```text
model/result/<exp_name>/
```

### Tokenizer / Charset Behavior

Tokenizers are implemented in:

```text
model/utils.py
```

AttentionHTR uses:

```text
AttnLabelConverter
```

The charset is not built from dataset automatically. It comes from:

- `--character`, defaulting to `0123456789abcdefghijklmnopqrstuvwxyz`
- or `string.printable[:-6]` when `--sensitive` is enabled

The converter can technically map Unicode characters if they are present in `opt.character`, but the current dataset filtering/lowercasing path is not safe for Vietnamese without adaptation.

### Attention Decoder Tokens `[GO]` and `[s]`

Attention mode prepends two special tokens:

```text
[GO]
[s]
```

Behavior:

- `[GO]` starts decoder input.
- `[s]` marks end-of-sequence.
- During training, labels are encoded as characters plus `[s]`.
- During inference, decoded text must be trimmed at `[s]`.

The model is character-level, not word-token-level.

## B. Exact Mismatch With Crop_HS02DB

### Dataset Format Mismatch

Crop_HS02DB uses split folders with image/text pairs:

```text
E:\OCR-HS02\Crop_HS02DB\
  train\
  val\
  test\
```

Example:

```text
train\sample001.jpg
train\sample001.txt
```

AttentionHTR expects LMDB folders, not raw image/txt split folders.

### Vietnamese Unicode Charset Mismatch

AttentionHTR default charset is ASCII-oriented. Crop_HS02DB contains Vietnamese characters and must preserve original Unicode.

Current risks:

- `model/dataset.py` lowercases labels when `--sensitive` is not used.
- Unsupported characters can be filtered out.
- Unsupported characters can be removed by regex.
- `AttnLabelConverter.encode()` has no `[UNK]` fallback and can fail on missing characters.

### Class Name Extraction Mismatch

Benchmark outputs require `class_name`.

Project rule:

```text
class_name = everything after the first underscore in the filename stem
```

Example:

```text
CQ07_03_dvsdvc.jpg -> 03_dvsdvc
```

AttentionHTR LMDB currently stores only image bytes and label text, so class metadata must be added or tracked externally during conversion/export.

### Output Schema Requirements

Native AttentionHTR outputs are text logs, not benchmark-standard CSV/JSON.

Official TEST output folder must be:

```text
outputs/attention_htr/run_001/test_eval/
```

Required files:

```text
predictions.csv
metrics.json
metadata.json
test_summary.csv
per_sample_metrics.csv
per_class_metrics.csv
qualitative_samples.csv
samples/
```

CSV files must use `utf-8-sig`.

CER/WER must be computed on lowercase-normalized text only, while original ground truth and prediction text stay unchanged for export/display.

### `train_history.csv` From Epoch 1

AttentionHTR currently logs training information in text files. It does not produce benchmark-standard `train_history.csv`.

Required columns:

```text
epoch
train_loss
val_cer
val_wer
val_word_accuracy
learning_rate
epoch_time_seconds
best_model_updated
```

This must be written automatically from epoch 1.

## C. Vietnamese Charset Plan

### Charset Source

Use the fixed dataset charset file:

```text
E:\OCR-HS02\Crop_HS02DB\charset.txt
```

Do not rebuild or infer charset dynamically from train, validation, or test labels. If a file named `charset` exists beside `charset.txt`, prefer the explicitly configured path and record the actual file path used.

Save charset artifacts under:

```text
outputs/attention_htr/run_001/charset.txt
outputs/attention_htr/run_001/charset_metadata.json
```

### Unicode Preservation

Implementation must:

- read `.txt` labels as UTF-8
- preserve Vietnamese accents
- preserve original case in exported text
- not strip accents
- not normalize destructively unless explicitly documented later
- not lowercase labels before training unless a future experiment explicitly decides that

### TEST-Only Characters

During preparation:

1. Load the fixed dataset charset.
2. Scan train, val, and TEST labels against the fixed charset.
3. Record any missing characters by split in metadata.

Metadata fields:

```json
{
  "charset_source": "fixed dataset charset",
  "fixed_charset_path": "E:\\OCR-HS02\\Crop_HS02DB\\charset.txt",
  "unknown_chars_by_split": {
    "train": [],
    "val": [],
    "test": []
  },
  "test_only_unknown_chars": []
}
```

If unknown characters exist, options are:

- fail early with a clear message before training/evaluation
- or map them to an explicit `[UNK]` only if a future implementation adds `[UNK]` support

Minimal first implementation should report clearly rather than silently dropping characters.

## D. Dataset Conversion Plan

### Create LMDB From Crop_HS02DB Splits

Add a custom preparation script or controlled entrypoint that reads:

```text
E:\OCR-HS02\Crop_HS02DB\train
E:\OCR-HS02\Crop_HS02DB\val
E:\OCR-HS02\Crop_HS02DB\test
```

and writes LMDB outputs:

```text
outputs/attention_htr/run_001/data/train/
outputs/attention_htr/run_001/data/valid/
outputs/attention_htr/run_001/data/test/
```

Use `valid` internally when AttentionHTR expects validation naming, while preserving the original split meaning:

```text
Crop_HS02DB val -> AttentionHTR valid
```

### Preserve Metadata

For every sample, preserve:

```text
image_path
ground_truth label
class_name
split
```

LMDB can continue to store image bytes and label text for model compatibility. Metadata should be written to sidecar files, for example:

```text
outputs/attention_htr/run_001/data/train_metadata.csv
outputs/attention_htr/run_001/data/valid_metadata.csv
outputs/attention_htr/run_001/data/test_metadata.csv
```

CSV encoding must be `utf-8-sig`.

### Verify Train / Val / Test Separation

Before training:

- count image/text pairs per split
- verify missing image-label pairs = 0
- verify duplicate basenames across splits = 0
- verify charset source is the fixed dataset charset file
- verify no split contains characters missing from the fixed charset

## E. Sequence Length Plan

### Inspect Max Label Length

Before setting `batch_max_length`, scan train+val labels:

```text
max raw label length
percentiles: p95, p99, max
number of labels exceeding candidate max length
```

### Set `batch_max_length` Safely

Default `batch_max_length=25` is likely too short for Crop_HS02DB if labels include longer Vietnamese field strings.

Recommended first strategy:

- set `batch_max_length` to the maximum train+val label length, or a small safe margin above it
- keep TEST excluded from the decision unless only reporting TEST truncation risk after training
- document the chosen value in metadata

### Effect Of `[GO]` And `[s]`

For attention decoding:

- input sequence includes `[GO]`
- output sequence includes label characters plus `[s]`
- internally `AttnLabelConverter.encode()` adds one step for `[s]`
- model decoder uses `batch_max_length + 1` prediction steps

Therefore, if the longest label is length `L`, `batch_max_length` must be at least `L`. The converter will add `[s]` internally.

## F. Benchmark Output Plan

### Training Outputs

During training, write:

```text
outputs/attention_htr/run_001/train_history.csv
outputs/attention_htr/run_001/metadata.json
outputs/attention_htr/run_001/checkpoints/
```

`train_history.csv` required columns:

```text
epoch
train_loss
val_cer
val_wer
val_word_accuracy
learning_rate
epoch_time_seconds
best_model_updated
```

Use `utf-8-sig`.

### Official TEST Outputs

Official TEST export folder:

```text
outputs/attention_htr/run_001/test_eval/
```

Required files:

```text
predictions.csv
metrics.json
metadata.json
test_summary.csv
per_sample_metrics.csv
per_class_metrics.csv
qualitative_samples.csv
samples/
```

### Prediction Columns

`predictions.csv`:

```text
image_path
class_name
ground_truth
prediction
ground_truth_lower
prediction_lower
cer
wer
```

### Structured Files

`test_summary.csv`:

```text
model
cer
wer
test_set_size
blank_rate
avg_gt_len
avg_pred_len
epoch
batch_size
learning_rate
train_time
```

`per_sample_metrics.csv`:

```text
image_path
class_name
ground_truth
prediction
ground_truth_lower
prediction_lower
gt_len
pred_len
cer
wer
```

`per_class_metrics.csv`:

```text
class_name
num_samples
avg_cer
avg_wer
avg_gt_len
avg_pred_len
blank_rate
```

`qualitative_samples.csv`:

```text
sample_id
image_path
class_name
ground_truth
prediction
ground_truth_lower
prediction_lower
cer
wer
```

### Metric Rule

CER/WER:

- compute using lowercase-normalized ground truth and prediction
- keep original text unchanged in display/export columns
- official benchmark result uses TEST only

## G. Checkpoint And Pretrained Plan

### Whether Pretrained Can Be Used

The README recommends pretrained AttentionHTR or STR benchmark checkpoints.

However, pretrained checkpoints likely use ASCII charsets:

- case-insensitive: `string.printable[:36]`
- case-sensitive: `string.printable[:-6]`

Crop_HS02DB requires a Vietnamese charset. If `num_class` changes, the attention decoder generator and one-hot input dimensions change.

### What Happens If Charset Size Changes

If charset size differs from the checkpoint:

- strict checkpoint loading will fail
- `--FT` with `strict=False` may load compatible encoder/feature/sequence weights while skipping incompatible decoder layers
- decoder-specific weights may need random initialization

Minimal adaptation should:

- support train from scratch
- optionally support partial pretrained loading with clear metadata
- never silently claim full pretrained compatibility if decoder weights are skipped

### Checkpoint Traceability

Record in metadata:

```text
checkpoint used for TEST
best validation epoch
checkpoint source
whether TEST used saved checkpoint or in-memory best model
pretrained source
whether decoder was randomly initialized
```

Best checkpoint should be copied or saved under:

```text
outputs/attention_htr/run_001/checkpoints/
```

## H. Smoke Test Plan

### 1. LMDB Creation Smoke Test

Verify:

- train/val/test split folders read successfully
- image/txt pairs match
- LMDB created for train, valid, test
- metadata sidecars contain image_path and class_name
- charset loaded from the fixed dataset charset file
- TEST-only unknown characters reported

### 2. Tokenizer Unicode Round-Trip Test

Verify:

- Vietnamese labels encode without key errors
- labels decode back to original characters before `[s]` trimming
- accents are preserved
- no lowercasing or accent stripping occurs

### 3. One-Batch Train Smoke Test

Run:

- batch size 1 or 2
- one train batch only
- one validation batch only
- checkpoint saving enabled if safe
- `train_history.csv` writes the first row

### 4. One-Batch TEST Export Smoke Test

Run:

- one or a few TEST samples
- restore saved checkpoint
- produce benchmark CSV/JSON files
- verify UTF-8-SIG CSV opens Vietnamese correctly
- verify lowercase-normalized CER/WER

## I. Risk Ranking

### High Risk

- LMDB conversion is required before training; raw image/txt folders are not directly supported.
- Vietnamese charset must replace default ASCII charset without destructive filtering.
- Changing charset size may prevent direct use of pretrained attention decoder weights.
- `batch_max_length=25` may truncate or filter many labels.
- Existing dataset logic lowercases and regex-removes characters unless adapted carefully.

### Medium Risk

- Attention decoder requires correct `[GO]` and `[s]` handling in training, validation, and export.
- TEST-only unknown characters need explicit handling because no `[UNK]` token exists.
- Native outputs do not match benchmark schema and require custom export logic.
- Windows LMDB map size may need adjustment for the dataset size.
- PyTorch dependency may need environment work because upstream tested on Python 3.6.8 and PyTorch 1.9.0.

### Low Risk

- Architecture can remain unchanged for the first baseline.
- GPU fallback already exists conceptually through `torch.cuda.is_available()`.
- Image resizing can be tuned later without changing the model family.

## Planned Implementation Order

1. Add a custom preparation script for Crop_HS02DB manifests, charset, metadata sidecars, and LMDB conversion.
2. Add safe custom charset loading so `opt.character` comes from `charset.txt`.
3. Patch custom dataset path to preserve Vietnamese and avoid destructive lowercasing/filtering.
4. Add sequence-length scan and require explicit `batch_max_length`.
5. Add one-batch tokenizer and LMDB load smoke tests.
6. Add controlled training wrapper or minimal training hook for benchmark `train_history.csv`.
7. Add checkpoint traceability into metadata.
8. Add official TEST export helper with benchmark CSV/JSON outputs.
9. Run smoke train and smoke TEST export only.
10. Only after smoke tests pass, prepare the full training command manually.

## First Smoke Test Command After Implementation

Proposed first smoke command after code is implemented:

```powershell
cd E:\OCR-HS02\repos\attention_htr\model
python benchmark_custom.py --mode prepare --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --output_dir E:\OCR-HS02\outputs\attention_htr\run_001 --smoke
```

Expected smoke acceptance criteria:

- train, val, and test splits read successfully
- LMDB folders created for train, valid, and test
- charset loaded from the fixed dataset charset file
- Vietnamese labels preserved
- class_name extracted from filename stem after first underscore
- TEST-only unknown characters recorded
- no training starts

## What Must Not Be Changed

- Do not change model architecture for the first adaptation.
- Do not rebuild charset from TEST labels, train labels, or validation labels.
- Do not lowercase labels for training data preparation.
- Do not strip accents.
- Do not generate final bilingual method report before official TEST is complete.
- Do not optimize accuracy before the baseline is runnable and benchmark-compatible.
