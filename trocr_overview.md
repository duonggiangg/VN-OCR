# TrOCR Overview

## Repository Purpose

TrOCR is Microsoft UniLM's transformer-based OCR/HTR implementation. It treats text recognition as image-to-text generation: an image Transformer encodes the text image, and a text Transformer decoder autoregressively generates the transcription.

The repository supports handwritten and printed text recognition through Fairseq training/evaluation commands and pretrained checkpoints for IAM, SROIE, STR benchmarks, and stage-1 models. The README also notes that HuggingFace-format TrOCR models are available separately, but this checked-out implementation is the Fairseq version.

## Important Files

| File | Purpose |
|---|---|
| `trocr/README.md` | Main TrOCR README with installation, pretrained checkpoint links, Fairseq training/evaluation commands, and inference example. |
| `trocr/requirements.txt` | Original dependency pins: PyTorch `1.7.1+cu110`, torchvision `0.8.2+cu110`, timm `0.4.5`, Fairseq from Git, Apex, fastwer, etc. |
| `trocr/task.py` | Registers Fairseq task `text_recognition`, loads dictionary/BPE, selects dataset type, image preprocessing, and generator. |
| `trocr/data.py` | Dataset loaders for SROIE, Receipt53K, and STR-style text recognition manifests. |
| `trocr/trocr_models.py` | Registers `TrOCR` model and architectures; defines image Transformer encoder and text Transformer decoder. |
| `trocr/generator.py` | Custom Fairseq sequence generator for image-to-text decoding. |
| `trocr/bpe.py` | Custom GPT-2 BPE variant for special spacing behavior. |
| `trocr/scoring.py` | Fairseq scorers for CER, word accuracy, SROIE F1, etc. |
| `trocr/pic_inference.py` | Single-image inference example using a saved Fairseq checkpoint. |
| `trocr/data_aug.py` and `trocr/augmentation/` | Image preprocessing and augmentation utilities. |
| `trocr/unilm3-cased.model` | SentencePiece model for UniLM-style small-model BPE path. |

## Architecture In Simple Language

TrOCR is an encoder-decoder Transformer OCR model. The encoder is an image Transformer, configured through BEiT/DeiT-style models from `timm`. It converts an input image into a sequence of visual embeddings.

The decoder is a text Transformer. During training it receives previous target tokens and learns to predict the next token. During inference it uses beam search to generate output tokens autoregressively. The generated token sequence is then decoded through the configured BPE/tokenizer back into text.

Configured architecture families in `trocr_models.py` include:

- `trocr_small`
- `trocr_base`
- `trocr_large`

The large/base models use BEiT-style image encoders and Transformer decoders. Small models can use a UniLM decoder path.

## Encoder-Decoder Transformer Behavior

Training flow at model level:

1. Image is resized/preprocessed to the configured input size, commonly `384`.
2. `TrOCREncoder` runs the image through a BEiT/DeiT image Transformer.
3. The encoder output is passed to a Transformer decoder.
4. The decoder consumes previous output tokens.
5. Fairseq computes token-level sequence loss against the target token IDs.

Inference flow at model level:

1. Image is encoded once.
2. `TextRecognitionGenerator` performs beam search.
3. The decoder generates token IDs until EOS/max length.
4. Fairseq post-processing removes special symbols/BPE markers.
5. The configured BPE decoder turns token pieces into final text.

## Tokenizer Behavior

TrOCR is not a fixed-character recognizer. It uses subword/token vocabularies through Fairseq dictionaries and BPE.

Supported tokenizer paths in README/task code:

- GPT-2 BPE with `--bpe gpt2` and GPT-2 dictionary.
- SentencePiece with `--bpe sentencepiece --sentencepiece-model ./unilm3-cased.model`.
- Decoder-pretrained shortcuts such as `--decoder-pretrained roberta2` or `--decoder-pretrained unilm`, which also imply dictionary choices.

Key code locations:

- `task.py` loads dictionary from `--dict-path-or-url` or from `--decoder-pretrained`.
- `task.py` calls `self.build_bpe(args)`.
- `data.py` encodes labels with `bpe_parser.encode(text)` before dictionary lookup.
- `pic_inference.py` decodes predictions with `bpe.decode(hypo_str)`.

## Fixed Charset Benchmark Rule Analysis

The fixed dataset charset rule does not apply to TrOCR in the same way as character-level models such as SimpleHTR or AttentionHTR.

Reason:

- TrOCR uses a pretrained subword/token vocabulary, not a fixed character output head.
- The output classes are BPE/dictionary tokens, not directly the 165 dataset characters.
- Replacing the tokenizer with a 165-character charset would change the decoder vocabulary and likely break pretrained checkpoint compatibility.

How to apply the rule fairly:

- Still record the fixed dataset charset path in metadata.
- Still verify every ground-truth character is covered by the fixed dataset charset.
- Preserve Vietnamese Unicode in manifests, predictions, and exports.
- Do not force TrOCR's decoder vocabulary to equal the fixed charset unless running a separate from-scratch character-token experiment.

## Vietnamese Unicode And Multilingual Support

Vietnamese Unicode can be preserved safely if the BPE/tokenizer can encode the text without destructive normalization.

Important points:

- GPT-2 BPE is byte-level and can usually represent arbitrary Unicode text through byte encodings.
- SentencePiece can also preserve Unicode depending on the model vocabulary and normalization rules.
- The Fairseq dataset loaders read `Receipt53K` labels using UTF-8, but the `STR` loader currently opens the manifest without explicit encoding. This should be fixed in adaptation.
- The current scoring/evaluation path must be replaced or wrapped to compute lowercase-normalized CER/WER without ASCII filtering.

Does TrOCR already support multilingual text?

- Architecturally yes: encoder-decoder Transformers and byte/subword tokenizers can represent multilingual text.
- Practically uncertain: the provided handwritten checkpoints are trained mainly on IAM English handwriting, so Vietnamese performance depends on tokenizer coverage and fine-tuning data.

Does pretrained decoder conflict with custom tokenizer?

- Yes, if the tokenizer/dictionary is replaced with a custom fixed charset.
- No, if we keep the pretrained GPT-2/Roberta or UniLM tokenizer and fine-tune on Vietnamese labels.
- Therefore the safest baseline is to keep the pretrained tokenizer and record fixed charset only as dataset validation metadata.

## Pretrained Checkpoints

The README lists Fairseq checkpoints:

- `trocr-small-handwritten.pt`
- `trocr-base-handwritten.pt`
- `trocr-large-handwritten.pt`
- printed/SROIE checkpoints
- stage-1 checkpoints
- STR checkpoints

Checkpoint handling:

- Training uses `--finetune-from-model /path/to/model`.
- Evaluation uses `--path ${MODEL}`.
- `trocr_models.py` can load pretrained decoder structures from Roberta/UniLM and image encoder weights through `timm`.
- Changing dictionary/tokenizer can require `--adapt-dictionary`, `--reset-dictionary`, or random initialization for mismatched token embeddings.

For Crop_HS02DB, the preferred first baseline should use a handwritten pretrained checkpoint if dependency setup allows it, while keeping the checkpoint's tokenizer/dictionary compatible.

## Training Flow

Training entrypoint is not a local `train.py`. The README uses Fairseq:

```text
fairseq-train --user-dir ./ --task text_recognition ...
```

Important flags:

- `--data-type STR` for IAM-style STR manifest data.
- `--data-type Receipt53K` for direct `gt_{split}.txt` manifests.
- `--input-size 384`.
- `--arch trocr_large`, `trocr_base`, or `trocr_small`.
- `--bpe gpt2` or `--bpe sentencepiece`.
- `--decoder-pretrained roberta2` or `--decoder-pretrained unilm`.
- `--finetune-from-model /path/to/model`.
- `--save-dir`.
- `--max-epoch`.
- `--patience`.

The Fairseq task loads datasets through `TextRecognitionTask.load_dataset()` in `task.py`.

## Inference / Evaluation Flow

Batch evaluation uses Fairseq:

```text
fairseq-generate --user-dir ./ --task text_recognition ...
```

Important flags:

- `--gen-subset test`
- `--path <checkpoint>`
- `--results-path <folder>`
- `--beam 10`
- `--scoring cer2`, `wpa`, or another scorer
- `--bpe gpt2`
- `--dict-path-or-url <dictionary>`

Single-image inference uses:

```text
trocr/pic_inference.py
```

It loads a Fairseq checkpoint, resizes image to `384x384`, builds a generator and BPE, runs beam search, and decodes the top hypothesis.

## Current Dataset Assumptions

Dataset modes in `task.py`:

- `SROIE`: folder of `.jpg` files with `.txt` files containing quadrangle coordinates and text.
- `Receipt53K`: `gt_{split}.txt`, each line `image_path<TAB>text`, image path relative to the manifest directory.
- `STR`: `gt_{split}.txt`, each line `image_file<TAB>text`, images expected under an `image/` subfolder.

Crop_HS02DB does not directly match any mode because it has:

```text
Crop_HS02DB/
  train/
  val/
  test/
```

Each split contains image files and matching `.txt` label files.

## Adaptation Strategy For Crop_HS02DB

Recommended minimal strategy:

1. Create a TrOCR-specific preparation wrapper that converts Crop_HS02DB into Fairseq-friendly manifests.
2. Use `gt_train.txt`, `gt_valid.txt`, and `gt_test.txt` or adapt split naming carefully.
3. Use absolute image paths or a predictable copied/symlinked `image/` folder.
4. Read labels with explicit `utf-8` / `utf-8-sig`.
5. Preserve Vietnamese Unicode exactly.
6. Keep TrOCR's pretrained tokenizer/dictionary for the first baseline.
7. Record fixed dataset charset path and validate all labels against it, but do not replace TrOCR's tokenizer with fixed charset.
8. Add benchmark export wrapper that parses Fairseq generation output and writes:
   - `predictions.csv`
   - `metrics.json`
   - `metadata.json`
   - `test_summary.csv`
   - `per_sample_metrics.csv`
   - `per_class_metrics.csv`
   - `qualitative_samples.csv`
   - `samples/`
9. Compute CER/WER on lowercase-normalized text only.
10. Preserve original Vietnamese text in export/display.
11. Log GPU info and train history from epoch 1.

Recommended implementation direction:

- Prefer a controlled wrapper around HuggingFace TrOCR if Fairseq dependency setup becomes too brittle on Windows/PyTorch 2.11.
- If staying with UniLM Fairseq code, start with `trocr_small` or `trocr_base`, batch size very small, and no distributed launch.
- Use the RTX 3060 GPU but smoke test with batch size `1` or `2` first.

## Major Risks Before Adaptation

### High Risk

- Fairseq dependency complexity: original requirements pin PyTorch `1.7.1+cu110`, torchvision `0.8.2+cu110`, Fairseq from Git, and Apex. This conflicts with the current project environment using PyTorch `2.11.0+cu128`.
- GPU memory requirements: TrOCR base/large at input size `384` may be heavy on RTX 3060 12GB, especially with long sequences and beam search.
- Tokenizer/vocabulary mismatch: TrOCR uses GPT-2/SentencePiece subword vocabularies, not the benchmark fixed 165-character charset.
- Pretrained checkpoint incompatibility: changing tokenizer/dictionary can break decoder embeddings and output projection.

### Medium Risk

- Train/val/test leakage risk: manifest generation must keep TEST labels out of any training or model-selection step.
- Vietnamese Unicode handling: must verify BPE round-trip and avoid ASCII-only scorers or filters.
- Fairseq output parsing: native generation logs need conversion into benchmark CSV/JSON schema.
- Checkpoint traceability: Fairseq saves multiple checkpoint files; metadata must identify the exact checkpoint used for TEST.
- Input resizing: default `384x384` square resize may distort field crops with very wide text.

### Low Risk

- The fixed charset validation rule can be recorded without changing TrOCR's tokenizer.
- Class name extraction can reuse the project filename rule.
- Qualitative sample rendering can reuse the established benchmark output approach.

## Recommended Next Step

Before implementation, create:

```text
docs/trocr_custom_dataset_plan.md
```

The plan should decide whether Method 4 uses:

- the original UniLM/Fairseq implementation directly, or
- a HuggingFace TrOCR wrapper for a more stable Windows/PyTorch 2.11 path.

No training should begin until the dependency path, tokenizer strategy, and manifest format are confirmed.

