# simplehtr Custom Dataset Adaptation Plan

## Scope

This document is planning-only. It describes the smallest practical adaptation path to support a custom dataset with explicit `train/`, `val/`, and `test/` folders where each image has a matching text file.

Target dataset shape:

```text
<data_root>/
├─ train/
├─ val/
└─ test/
```

Each split contains paired files such as:

- `train/sample001.png`
- `train/sample001.txt`

The `.txt` file stores the ground-truth transcription for the matching image.

## Actual Dataset Findings For `E:\OCR-HS02\Crop_HS02DB`

The real dataset in this project is already close to the desired target structure, but with `.jpg` images instead of the example `.png`.

### 1. Top-level folder structure

Observed top-level entries:

- `train/`
- `val/`
- `test/`
- `charset.txt`
- `train.ln`
- `val.ln`
- `test.ln`

### 2. Train / val / test split status

The dataset already has explicit split folders:

- `train`: 13,745 images and 13,745 matching `.txt` files
- `val`: 5,402 images and 5,402 matching `.txt` files
- `test`: 8,146 images and 8,146 matching `.txt` files

There are no nested class folders inside these split directories.

### 3. Image file extensions present

Observed image extension:

- `.jpg`

Other observed file extensions at dataset level:

- `.txt`
- `.ln`

### 4. Image / text pairing status

Pairing is clean in the current dataset snapshot:

- every `.jpg` has a matching `.txt`
- every sample `.txt` has a matching `.jpg`
- revised split validation found no missing image-label pairs
- revised split validation found no duplicated basenames across `train`, `val`, and `test`
- revised split validation found no TEST-only characters outside the `train + val` charset
- current split totals: `27,293` samples
- current split percentages: `train` `50.36%`, `val` `19.79%`, `test` `29.85%`

`charset.txt` is a separate metadata file and is not a per-sample label file.

### 5. Class labels or class folders

No class folders were found.

However, filenames appear to contain a stable class/field identifier after the first underscore in the filename stem, for example:

- `CQ07_03_dvsdvc.jpg`
- `CQ07_19_nohn.jpg`
- `CQ07_24_cdkn.jpg`

Using the required parsing rule:

- `CQ07_03_dvsdvc.jpg` -> class_name `03_dvsdvc`
- `CQ07_19_nohn.jpg` -> class_name `19_nohn`
- `CQ07_24_cdkn.jpg` -> class_name `24_cdkn`

In general:

- `class_name` = everything after the first underscore in the filename stem

This implies stable class/field names such as:

- `03_dvsdvc`
- `19_nohn`
- `24_cdkn`

These are not stored as directories, but they can be parsed directly from filenames and used later as the required `class_name` field for benchmark exports.

### 6. Dataset level: word, line, or mixed

The dataset looks mixed, leaning toward phrase/line-level rather than pure single-word crops.

Evidence:

- some labels are very short, including length 1 or 2
- many labels contain spaces
- measured label lengths range from 1 to 83 characters
- average label length is about 10.11 characters
- 11,574 labels contain whitespace
- sample labels include multi-word phrases and addresses

Examples observed from `.txt` files:

- short label: `CQ01`
- phrase: `Phòng Sản Xuất`
- phrase: `Nghĩa Lợi`
- phrase: `Nghệ An`
- long address-style values also exist in the dataset

Conclusion:

- this is not a pure IAM-like word dataset
- it is best treated as a mixed field-text dataset with many phrase/line-like labels

### 7. Issues That Could Block Or Complicate Adaptation

Main issues identified so far:

- Text encoding needs care.
  The shell output shows mojibake for Vietnamese characters, which suggests that label files and `charset.txt` may be UTF-8 text that is not being rendered correctly by the current terminal code page. The loader should read text with an explicit encoding strategy and be tested on Vietnamese diacritics.
- `line_mode` is likely a poor fit.
  The current repository's `line_mode` synthesizes text lines by concatenating separate word images. Your dataset already contains natural cropped field text, including many multi-word labels, so synthetic concatenation is likely the wrong behavior.
- `.jpg` must be supported explicitly.
  The generic plan example used `.png`, but the actual dataset uses `.jpg`.
- The meaning of `.ln` files is still unknown.
  They look like split index/list files and may be optional, since the split folders already exist. They should be inspected later only if needed.
- The "class name" needed for later benchmark output is not represented as folders.
  It likely needs to be parsed from the filename suffix rather than directory names.

## Explicit Implementation Decisions

These decisions are fixed for the first implementation pass.

### 1. Loader selection in `main.py`

`main.py` will choose the dataset loader using a CLI flag:

- `--dataset_format iam|custom`

Expected initial behavior:

- `--dataset_format iam` keeps the current IAM path
- `--dataset_format custom` uses the new custom loader

This keeps the original repository behavior available while making the custom dataset path explicit and reversible.

### 2. Handling of `train.ln`, `val.ln`, and `test.ln`

The first implementation will ignore:

- `train.ln`
- `val.ln`
- `test.ln`

Reasoning:

- the split folders already exist and are sufficient for initial adaptation
- ignoring these files keeps the first implementation small
- they can be revisited later only if they contain metadata that becomes necessary

### 3. Text file decoding strategy

Per-sample text files will be read using this explicit strategy:

1. try `utf-8`
2. if that fails, try `utf-8-sig`
3. if both fail, raise a clear error that includes the full file path

This rule applies to sample label files first. `charset.txt` should also be treated carefully, but it remains advisory for the first implementation.

### 4. Smoke test acceptance criteria

Before broader training or benchmark work, the first implementation should satisfy these smoke tests:

- load `train/`, `val/`, and `test/` successfully
- read Vietnamese labels correctly for sample checks
- build `char_list` successfully
- create the first batch successfully
- run one training step successfully
- reject or disable `line_mode` for the custom dataset

## Files Inspected

- `src/dataloader_iam.py`
- `src/main.py`
- `src/preprocessor.py`
- `src/create_lmdb.py`

## IAM-Specific Assumptions And Where They Exist

### `src/dataloader_iam.py`

This file is the main IAM-specific component.

Concrete assumptions:

- The loader is explicitly named `DataLoaderIAM` and is documented as IAM-only.
- It requires `gt/words.txt` at `data_dir / 'gt/words.txt'`.
- It expects IAM annotation rows with at least 9 space-separated columns.
- It extracts the sample id from column 1 and the transcript from columns 9 onward.
- It reconstructs image paths using the IAM folder convention:
  - `img/<part1>/<part1-part2>/<sample_id>.png`
- It hard-codes two broken IAM sample ids to skip.
- It derives train/validation splits by slicing one combined sample list with a `data_split` ratio instead of reading explicit `train/`, `val/`, and `test/` directories.
- It exposes only `train_samples` and `validation_samples`; there is no native `test_samples`.
- LMDB lookup uses image basename only, which assumes basename uniqueness across the whole dataset.

Relevant code locations:

- dataset file path: `src/dataloader_iam.py:39`
- IAM row parsing and minimum column count: `src/dataloader_iam.py:42-49`
- IAM path reconstruction: `src/dataloader_iam.py:51-56`
- broken IAM ids: `src/dataloader_iam.py:41,58-60`
- implicit 95/5 split: `src/dataloader_iam.py:69-72`
- `char_list` derivation from parsed transcripts: `src/dataloader_iam.py:40,62-64,81-82`
- LMDB basename lookup: `src/dataloader_iam.py:115-123`

### `src/main.py`

This file is only lightly IAM-specific, but it assumes the IAM loader is the only loader.

Concrete assumptions:

- It imports `DataLoaderIAM` directly.
- `--data_dir` help text says it must be a directory containing IAM data.
- Training and validation instantiate `DataLoaderIAM` directly.
- There is currently no dataset-selection flag such as `--dataset_format`.
- It writes `data/corpus.txt` using `loader.train_words + loader.validation_words`, so it assumes those fields exist and are sufficient for decoder support.
- `line_mode` assumes the dataset can be turned into multi-word lines by preprocessing rather than loaded as true line-level annotations.

Relevant code locations:

- direct import: `src/main.py:9`
- lack of loader-selection CLI flag: `src/main.py:150-164`
- IAM-oriented CLI help text: `src/main.py:157`
- train loader creation: `src/main.py:178-179`
- validate loader creation: `src/main.py:197-199`
- `char_list` and corpus persistence: `src/main.py:181-191`

### `src/preprocessor.py`

This file is mostly dataset-agnostic for image normalization and augmentation, but `line_mode` is tied to IAM-style word samples.

Concrete assumptions:

- `line_mode` does not load real line annotations.
- Instead, it synthesizes a line by concatenating several word images from the current batch.
- The resulting label is constructed by joining individual labels with spaces.
- This only makes sense if the dataset is word-level and if artificial line composition is acceptable.

Relevant code locations:

- synthetic line generation: `src/preprocessor.py:45-89`
- `line_mode` activation in batch processing: `src/preprocessor.py:168-175`

### `src/create_lmdb.py`

This file assumes an IAM folder layout and uses a fragile LMDB key strategy for more general datasets.

Concrete assumptions:

- It scans only `data_dir / 'img'` for `*.png`.
- It writes LMDB keys using file basename only.
- It does not preserve split identity such as `train`, `val`, or `test`.

Relevant code locations:

- IAM-style image root: `src/create_lmdb.py:16-17`
- basename-only LMDB keys: `src/create_lmdb.py:24-25`

## Smallest Set Of Files To Change Or Add

Recommended minimal scope:

### Add

- `src/dataloader_custom.py`

This should be a new loader for the custom dataset rather than a heavy rewrite of `src/dataloader_iam.py`.

### Change

- `src/main.py`
- `src/create_lmdb.py`

### Likely keep unchanged

- `src/model.py`
- most of `src/preprocessor.py`
- `src/dataloader_iam.py`

### Conditional change

- `src/preprocessor.py`

Only change this if we decide to explicitly disable `line_mode` for the custom dataset or make the behavior loader-aware in a minimal way.

## Recommendation: Add A New Custom Dataloader

Yes, a new custom dataloader file should be added.

Reasoning:

- It preserves the original IAM onboarding and training path.
- It keeps the change surface small.
- It matches the repository-specific instruction to avoid heavily rewriting IAM logic in place.
- It reduces regression risk for anyone still using IAM.

The new loader should expose the same operational interface expected by the rest of the code:

- `Sample(gt_text, file_path)`
- `Batch(imgs, gt_texts, batch_size)` or reuse the existing `Batch` structure
- `train_samples`
- `validation_samples`
- `test_samples`
- `train_words`
- `validation_words`
- `char_list`
- `train_set()`
- `validation_set()`
- `has_next()`
- `get_next()`
- `get_iterator_info()`

If test-time batching is needed later, the custom loader should also support a `test_set()` mode, even if the current code does not use it yet.

## How Train/Val/Test Folders With Image-TXT Pairs Should Be Supported

Recommended loading contract:

1. Read split folders directly from:
   - `<data_root>/train`
   - `<data_root>/val`
   - `<data_root>/test`
2. For each supported image file in a split, locate a sibling text file with the same stem.
   - For this dataset, the immediate target is `sample001.jpg` -> `sample001.txt`
3. Read the text file contents as the sample transcription.
4. Build one `Sample(gt_text, file_path)` per valid pair.
5. Keep split membership explicit instead of deriving it from percentages.

Recommended validation behavior:

- Skip files without matching text only if the workflow explicitly wants tolerant loading.
- Otherwise fail early with a clear message listing missing pairs.

Recommended file matching behavior:

- Support a small explicit image extension allowlist such as `.jpg`, `.jpeg`, `.png`, `.bmp`, `.tif`, `.tiff`.
- For the current dataset, `.jpg` is required.
- Match text files by exact shared stem.

Recommended split mapping:

- `train/` -> `train_samples`
- `val/` -> `validation_samples`
- `test/` -> `test_samples`

For compatibility with the existing training loop, the active iteration API can still expose only one current split at a time.

## How `char_list` Should Be Built

Recommended approach:

- Build `char_list` from the transcriptions in the training split and validation split.
- Optionally compare the derived character set against `charset.txt`, but do not assume `charset.txt` is authoritative until its encoding and contents are verified.

Why this is the safest minimal plan:

- It matches the current repository behavior of using train + validation text for decoder resources such as `corpus.txt`.
- It avoids pulling label information from the test split into training artifacts.
- It ensures validation characters are still representable during evaluation.

Operational detail:

1. Read all transcriptions from `train_samples` and `validation_samples`.
2. Take the union of all characters.
3. Sort the resulting set to keep behavior deterministic.
4. If `line_mode` remains enabled and spaces are not already present, keep the current behavior of explicitly adding `' '`.

Compatibility note:

- The revised split validation found no characters that appear only in `test/` outside the `train + val` vocabulary.
- Charset can therefore be built from `train + val` only without TEST leakage, which matches the benchmark rule.

## Recommendation For `line_mode`

Recommendation: disable `line_mode` for this custom dataset by default.

Reasoning:

- The current `line_mode` is not true line-level training.
- It pastes multiple batch images together to fabricate line samples.
- The real dataset already contains many natural multi-word labels.
- The real dataset is mixed and not a clean word-only corpus.
- Synthetic concatenation would distort natural cropped-field samples rather than help them.

Minimal compatibility plan:

- Keep the existing `line_mode` code in the repository.
- For the custom dataset path, either:
  - document that `line_mode` is unsupported and should remain off, or
  - gate it behind a dataset-type check so it is only allowed for word-level custom datasets.

The smallest change is to keep the code but disable or reject it for the custom loader path.

## Planned File-Level Changes

### `src/dataloader_custom.py` (new)

Planned responsibilities:

- scan `train/`, `val/`, `test/`
- pair image files with matching `.txt` files
- read labels from text files with explicit encoding handling
- build `train_samples`, `validation_samples`, `test_samples`
- derive `train_words`, `validation_words`
- derive deterministic `char_list`
- parse `class_name` from the filename stem using:
  - `class_name = stem.split('_', 1)[1]`
  - example: `CQ07_03_dvsdvc` -> `03_dvsdvc`
- optionally support LMDB reads in a way compatible with the new folder layout

### `src/main.py` (edit)

Planned minimal edits:

- add `--dataset_format iam|custom`
- allow selecting the custom loader through that flag
- update `--data_dir` help text so it is no longer IAM-specific
- instantiate the custom loader for the new dataset path
- preserve training, validation, and inference flow as-is wherever possible
- keep `model/charList.txt` and `data/corpus.txt` generation compatible with the existing model code
- optionally prevent `line_mode` when using the custom dataset

### `src/create_lmdb.py` (edit)

Planned minimal edits:

- scan all split folders instead of only `img/`
- store LMDB keys with stable relative paths, not just basenames
- keep the grayscale image serialization logic unchanged if possible

### `src/preprocessor.py` (possible small edit or no edit)

Planned decision:

- no architectural preprocessing changes
- only add a guard, comment, or explicit disable-path for `line_mode` if needed

## Risks And Compatibility Concerns

### 1. LMDB key collisions

Current code uses basenames as LMDB keys. This can collide across splits or nested folders if two images share the same filename.

Mitigation:

- use split-aware relative paths as LMDB keys in the custom path

### 2. `line_mode` semantic mismatch

If the custom dataset already contains full lines, synthetic concatenation is the wrong training behavior.

Mitigation:

- disable `line_mode` for the custom loader unless explicitly justified

### 3. Character vocabulary gaps

If validation or test contains characters never seen in train/val vocabulary construction, decoding or training-time label indexing can fail later.

Mitigation:

- build `char_list` from train + val
- keep a validation check that reports any future test-only characters without adding them into the charset
- optionally add validation-time checks during implementation

### 4. Text encoding and Vietnamese diacritics

The dataset contains Vietnamese text, and current shell rendering shows mojibake for both labels and `charset.txt`.

Mitigation:

- read label files using `utf-8` first, then `utf-8-sig`
- if decoding still fails, raise a clear error with the failing file path
- verify round-trip character preservation before training
- treat `charset.txt` as advisory until encoding is confirmed

### 5. Entry-point compatibility

`main.py` currently assumes one loader class and one dataset layout.

Mitigation:

- introduce the custom loader behind a minimal selection path instead of changing the rest of the training loop

### 6. Test split is not yet part of the current CLI flow

The current code supports `train`, `validate`, and `infer`, but not an explicit `test` mode.

Mitigation:

- load and expose `test_samples` in the custom loader now
- defer any new CLI mode until it is actually needed for benchmark export work

### 7. Filename-derived class names

The benchmark requirement includes a class name, but the real dataset does not store classes as folders.

Mitigation:

- derive `class_name` from the filename stem as everything after the first underscore
- example: `CQ07_03_dvsdvc.jpg` -> `03_dvsdvc`
- validate the parsing rule before using it in exports

### 8. Benchmark output requirements are future work

Predictions export, metrics export, and 7 qualitative examples are not part of the minimal loader adaptation itself.

Mitigation:

- keep those requirements in mind when designing output organization
- do not implement rendering or export logic yet

## Minimal Adaptation Summary

The clearest low-risk path is:

1. Keep `src/dataloader_iam.py` intact.
2. Add `src/dataloader_custom.py` for split-folder image/text pairing.
3. Add `--dataset_format iam|custom` in `src/main.py` and route loader selection through it.
4. Ignore `train.ln`, `val.ln`, and `test.ln` in the first implementation.
5. Read label files with explicit UTF decoding fallback and fail clearly on bad files.
6. Update `src/create_lmdb.py` only if fast-loading is needed for the custom dataset.
7. Keep `src/preprocessor.py` mostly unchanged and disable `line_mode` for the custom dataset.

## Smoke Test Acceptance Criteria

The implementation should be considered minimally ready only if all of the following pass:

- the custom loader reads `train/`, `val/`, and `test/` successfully
- sample Vietnamese labels are decoded correctly during spot checks
- `char_list` is built successfully from the intended splits
- the first batch can be created successfully
- one training step runs successfully with the custom loader path
- `line_mode` is explicitly rejected or disabled for `--dataset_format custom`

## Explicit Files To Edit/Add

Add:

- `src/dataloader_custom.py`

Edit:

- `src/main.py`
- `src/create_lmdb.py`

Possibly edit:

- `src/preprocessor.py`

Keep unchanged unless later evidence requires otherwise:

- `src/dataloader_iam.py`
- `src/model.py`
