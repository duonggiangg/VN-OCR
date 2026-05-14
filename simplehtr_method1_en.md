# Method 1 Benchmark: SimpleHTR

## A. Method identity

- Method name: `SimpleHTR`
- Paper / method source: baseline from `githubharald/simplehtr`
- GitHub repo: <https://github.com/githubharald/simplehtr>
- Model group: `CNN-RNN-CTC`
- Official run: `E:\OCR-HS02\outputs\simplehtr\run_004`
- Official TEST folder: `E:\OCR-HS02\outputs\simplehtr\run_004\test_eval`

## B. Technical method description

- Input: grayscale cropped handwritten text images from `Crop_HS02DB`.
- Preprocessing: resize to `256x32` for the custom dataset path, normalize image values, and preserve original Vietnamese Unicode text in exports.
- Model architecture: CNN visual feature extractor, BiLSTM sequence model, and CTC output/decoding.
- Tokenizer / Charset: character-level charset with `165` symbols from `E:\OCR-HS02\Crop_HS02DB\charset.txt`, validated against train+validation labels.
- Decoder: best-path CTC decoder.
- Loss: CTC.

## C. Adaptation for custom dataset

Minimal repository adaptations:

- Added a custom loader for `train/`, `val/`, and `test/` image-text pairs.
- Kept the original IAM loader and SimpleHTR architecture intact.
- Disabled `line_mode` for the custom dataset path.
- Used custom input width `256`, giving the CTC path roughly `64` time steps.
- Used dataset `charset.txt` when present, while validating it against train+validation only.
- Added standardized benchmark exports: `predictions.csv`, `metrics.json`, `metadata.json`, `test_summary.csv`, `per_sample_metrics.csv`, `per_class_metrics.csv`, `qualitative_samples.csv`, and `samples/`.
- Wrote CSV files with `utf-8-sig` for Windows Excel compatibility.
- Computed CER/WER on lowercase-normalized text only while preserving original text in exports.

## D. Training configuration

- Dataset: `E:\OCR-HS02\Crop_HS02DB`
- Split: train `13,745`, validation `5,402`, test `8,146`
- Input size: `256x32`
- Charset size: `165`
- Batch size: `500`
- Decoder: `bestpath`
- Early stopping: `3`
- Best validation epoch: `58`
- Checkpoint used for TEST: `E:\OCR-HS02\outputs\simplehtr\run_004\checkpoints\snapshot-44`
- Train time: `4860.960543394089` seconds, about `81.02` minutes
- Training command:

```powershell
python main.py --mode train --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --batch_size 500 --early_stopping 3 --export_dir E:\OCR-HS02\outputs\simplehtr\run_004\validation --test_export_dir E:\OCR-HS02\outputs\simplehtr\run_004\test_eval
```

- TEST command:

```powershell
python main.py --mode test --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --export_dir E:\OCR-HS02\outputs\simplehtr\run_004\validation --test_export_dir E:\OCR-HS02\outputs\simplehtr\run_004\test_eval
```

## E. Training summary

- `train_history.csv` was recorded from epoch 1.
- Total epochs run: `61`.
- Best validation epoch: `58`.
- Best validation CER: `0.170015`.
- Best validation WER: `0.405849`.
- Best validation word accuracy: `0.554239`.
- Early stopping epoch: `61`.
- Final stop reason: after best epoch `58`, epochs `59`, `60`, and `61` did not improve validation CER, so training stopped by `--early_stopping 3`.

## F. Official TEST results

All official benchmark numbers below come from `E:\OCR-HS02\outputs\simplehtr\run_004\test_eval`.

- Official TEST CER: `0.16987576250205075`
- Official TEST WER: `0.4089831401475237`
- Word accuracy: `0.5365823717161797`
- Test set size: `8146`
- Blank/whitespace prediction rate: `0.00012275963663147557`
- Average GT length: `8.230910876503806`
- Average prediction length: `8.061134299042475`

Qualitative examples:

- `01_cqqlvc`: GT `CQ07` -> PRED `CQ07`, CER `0.000000`, WER `0.000000`
- `02_shvc`: GT `VC07` -> PRED `VC07`, CER `0.000000`, WER `0.000000`
- `03_dvsdvc`: GT `Phòng dịch vụ khách hàng` -> PRED `Phòng Dh vụ kấch hàng`, CER `0.166667`, WER `0.400000`
- `04_hvtks`: GT `HỒ VĂN TÂM` -> PRED `HÀ VĂn TÂh`, CER `0.200000`, WER `0.666667`
- `06_sn`: GT `18` -> PRED `18`, CER `0.000000`, WER `0.000000`
- `07_st`: GT `1` -> PRED `1`, CER `0.000000`, WER `0.000000`
- `08_sn`: GT `1963` -> PRED `1963`, CER `0.000000`, WER `0.000000`

## G. Per-class analysis

Lowest average CER classes:

- `33_tdgdpt`: `177` samples, avg CER `0.021309`, avg WER `0.073446`
- `34_tdcmcn`: `177` samples, avg CER `0.030569`, avg WER `0.090395`
- `57_lcgdcs`: `176` samples, avg CER `0.035795`, avg WER `0.062500`
- `56_ltbh`: `174` samples, avg CER `0.040230`, avg WER `0.097701`
- `26_cdnnvc`: `175` samples, avg CER `0.049480`, avg WER `0.152667`

Hardest classes by average CER:

- `14_qqh`: `156` samples, avg CER `0.498699`, avg WER `0.873932`
- `05_tgk`: `12` samples, avg CER `0.485648`, avg WER `0.958333`
- `13_qxp`: `160` samples, avg CER `0.483569`, avg WER `0.858333`
- `11_nqh`: `156` samples, avg CER `0.478206`, avg WER `0.854701`
- `10_nxp`: `160` samples, avg CER `0.415203`, avg WER `0.767708`

## H. Failure analysis

- Short fields such as IDs, numbers, years, and small ordinal values are recognized much more reliably.
- Longer Vietnamese fields with accents, multiple words, or organization/person names are harder.
- Common errors include wrong diacritics, visually similar character substitutions, and partial word substitutions in long strings.
- WER is much higher than CER because one local character error can mark an entire word as incorrect.
- The baseline is still valid because training, validation, checkpointing, official TEST export, and structured benchmark outputs all run end-to-end without blank/whitespace collapse.

## I. Input schema

Dataset layout:

```text
E:\OCR-HS02\Crop_HS02DB\
├─ train\
├─ val\
├─ test\
└─ charset.txt
```

Rules:

- Each image has a matching `.txt` file with the same stem.
- Example: `CQ07_03_dvsdvc.jpg` and `CQ07_03_dvsdvc.txt`.
- `class_name` is everything after the first underscore in the filename stem.
- Example: `CQ07_03_dvsdvc` -> `03_dvsdvc`.
- Charset comes from `charset.txt`, validated against train+validation only; TEST is not used to build charset.

## J. Limitations

- SimpleHTR is a simple baseline, not a state-of-the-art Vietnamese HTR model.
- Width `256` improves CTC capacity but may still be restrictive for very long fields.
- Checkpoint `snapshot-44` is the 44th saved improvement checkpoint and corresponds to best validation epoch `58`; the snapshot number is not the epoch number.
- Learning rate is recorded as `SimpleHTR default` because the original repo does not expose it through the benchmark CLI artifact.

## K. Comparison: original method vs custom dataset

The original repository reports roughly `10%` CER and about `3/4` correctly recognized validation words on IAM handwriting. This is not directly comparable to `Crop_HS02DB` because the dataset, language, field types, charset, and image distribution differ.

On the official `Crop_HS02DB` TEST split, SimpleHTR reaches CER `16.99%`, WER `40.90%`, and word accuracy `53.66%`. It is a valid runnable baseline: it trains, validates, restores a checkpoint, evaluates TEST only for official metrics, and exports the standardized benchmark files.

| Model | Model group | Input size | Tokenizer / Charset | Loss | Pretrained | Epoch | Batch size | CER | WER | Train time |
|---|---|---|---|---|---|---:|---:|---:|---:|---:|
| SimpleHTR | CNN-RNN-CTC | 256x32 | 165 chars from train+val charset.txt | CTC | false | 58 | 500 | 0.16987576250205075 | 0.4089831401475237 | 4860.960543394089s |
