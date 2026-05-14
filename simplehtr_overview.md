# simplehtr Overview

## Repository Purpose

`simplehtr` is a TensorFlow-based handwritten text recognition repository for recognizing either single-word images or line images and decoding them into text. The project is centered on a compact CNN + BiLSTM + CTC pipeline and is set up primarily for the IAM offline handwriting dataset.

## Important Files

- `README.md`: setup instructions, training commands, dataset preparation notes, and decoder options.
- `src/main.py`: CLI entrypoint for training, validation, and inference.
- `src/model.py`: neural network definition, CTC loss, decoders, checkpoint restore/save logic, and batch train/infer methods.
- `src/dataloader_iam.py`: IAM-specific dataset parser and batch loader.
- `src/preprocessor.py`: image resizing, normalization, augmentation, label truncation, and synthetic line generation for `--line_mode`.
- `src/create_lmdb.py`: optional preprocessing script to store grayscale images in LMDB for faster loading.
- `model/`: checkpoint directory plus generated character metadata such as `charList.txt`.
- `data/corpus.txt`: corpus file used by word beam search decoding.

## Model Architecture

The model is a classic HTR stack:

1. A convolutional frontend extracts visual features from grayscale word or line images.
2. The CNN output is squeezed into a time-major sequence representation.
3. Two stacked bidirectional LSTM layers model left-to-right and right-to-left context.
4. A final projection maps each time step to character logits plus the CTC blank symbol.
5. CTC loss is used for training, and decoding is done with greedy decoding, beam search, or optional word beam search.

From `src/model.py`, the concrete architecture is:

- 5 convolution layers
- feature widths `1 -> 32 -> 64 -> 128 -> 128 -> 256`
- batch normalization and ReLU after each convolution
- max pooling after each CNN block
- 2-layer stacked BiLSTM with hidden size 256 per direction stack
- final 1x1-style projection to `len(char_list) + 1` classes for CTC

## Training Flow

Training is driven by `python src/main.py --mode train ...`.

The flow is:

1. `src/main.py` parses CLI arguments.
2. `DataLoaderIAM` loads IAM samples from `gt/words.txt` and image files under `img/`.
3. The loader builds:
   - sample list
   - train/validation split (default 95% / 5%)
   - dataset character list
4. `main.py` writes:
   - `model/charList.txt` from dataset characters
   - `data/corpus.txt` from train + validation text
5. `Model` is created with the selected decoder.
6. Each epoch:
   - the loader shuffles training samples
   - `Preprocessor.process_batch()` resizes and normalizes images
   - optional augmentation is applied during training
   - optional `--line_mode` synthesizes multi-word line images from word images
   - `model.train_batch()` runs Adam on the CTC loss
7. After each epoch, `validate()` runs on the validation split.
8. The best checkpoint is saved to `model/snapshot-*` based on character error rate.
9. Training stops after `--early_stopping` epochs without validation improvement.

## Inference Flow

Inference is driven by `python src/main.py --mode infer --img_file ...`.

The flow is:

1. `main.py` loads `model/charList.txt`.
2. `Model(..., must_restore=True)` restores the latest checkpoint from `model/`.
3. The target image is loaded in grayscale with OpenCV.
4. `Preprocessor` rescales it to the model height and uses dynamic width for inference.
5. The image is normalized to `[-0.5, 0.5]`, transposed into the tensor layout expected by the model, and wrapped in a batch.
6. `model.infer_batch()` runs the network and decoder.
7. The decoded text is printed, and probability can also be computed from CTC loss.

## Current Dataset Assumptions

The repository is tightly coupled to IAM-style word-level data.

Expected structure:

- `<data_dir>/gt/words.txt`
- `<data_dir>/img/<writer_folder>/<subfolder>/<sample_id>.png`
- optional `<data_dir>/lmdb/` if `--fast` is used

Expected annotation format:

- The loader reads `gt/words.txt`.
- Comment lines and empty lines are ignored.
- Each usable row must have at least 9 whitespace-separated columns.
- Column 1 is the sample id such as `a01-000u-00-00`.
- Ground-truth text is taken from columns 9 onward (`line_split[8:]`).

Image path assumption:

- A sample id like `a01-000u-00-00` is mapped to:
  `img/a01/a01-000u/a01-000u-00-00.png`

Additional assumptions:

- Two known broken IAM samples are hard-coded and skipped.
- The default split is positional, not writer-stratified.
- `--line_mode` does not load real line annotations; it synthesizes text-line samples by concatenating word images and joining their labels with spaces.
- Character vocabulary is derived directly from dataset transcripts.
- LMDB keys are stored by image basename, which assumes basename uniqueness across the dataset.

## Minimal Changes Needed For a Custom Dataset

No code changes were made yet, but the smallest adaptation path is clear:

1. Replace or generalize `src/dataloader_iam.py` so it can read the custom annotation format and resolve image paths.
2. Ensure the loader produces the same outputs expected by the rest of the code:
   - `Sample(gt_text, file_path)`
   - `train_samples`, `validation_samples`
   - `char_list`
3. Decide whether the custom dataset is:
   - word-level only
   - real line-level
   - both
4. If the dataset already has real line annotations, `--line_mode` should likely stop synthesizing lines in `src/preprocessor.py` and instead load true line images/labels.
5. If filenames are not basename-unique, update `src/create_lmdb.py` and LMDB reads so keys use stable relative paths instead of basenames.
6. Confirm label length and image width assumptions so CTC truncation and resizing still behave correctly.

## Notes

- The repository is straightforward to onboard because the train/infer entrypoints are centralized in `src/main.py`.
- The main coupling risk for future dataset work is the IAM-specific parsing and path construction in `src/dataloader_iam.py`.
