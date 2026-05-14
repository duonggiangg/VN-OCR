# simplehtr Smoke Test

## Goal

Run the first minimal smoke test for the custom dataset path without using `--fast`.

## Preconditions

- Work from `E:\OCR-HS02\repos\simplehtr\src`
- Do not use `--fast`
- Do not use `--line_mode`
- The custom dataset is located at `E:\OCR-HS02\Crop_HS02DB`
- Required Python dependencies for the repository must already be installed

## Smoke Test Command

```powershell
python main.py --mode train --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --batch_size 2 --early_stopping 1
```

## What This Smoke Test Should Prove

- the custom loader can read `train/`, `val/`, and `test/`
- labels can be decoded from the dataset text files
- `charList.txt` and `corpus.txt` can be written
- the first training batch can be created
- one training step can start on the custom dataset path

## Important Notes

- This is a smoke test, not a full training run
- `--fast` is intentionally unsupported for the custom dataset path right now
- `--line_mode` should remain disabled for the custom dataset path
