# TrOCR Custom Dataset Adaptation Plan

## A. Benchmark Scope

Method 4 is TrOCR.

Active comparison methods:

- `simpleHTR`
- `AttentionHTR`
- `TrOCR`
- later methods

`HTR-Flor` is canceled and excluded from future comparison tables and final benchmark ranking.

Official benchmark rules still apply:

- Official result must use TEST only.
- Validation is only for training analysis and checkpoint selection.
- CER/WER must be computed after lowercasing both ground truth and prediction.
- Original Vietnamese text must remain unchanged in exports and qualitative display.
- CSV outputs must use `utf-8-sig`.
- `train_history.csv` must be written from epoch 1.
- Final method documents are generated only after official TEST is complete.

## B. Implementation Route Decision

### Option 1: Original UniLM/Fairseq TrOCR

Pros:

- Closest to the original Microsoft UniLM implementation.
- Uses the exact `trocr/` source inspected in `repos/trocr`.
- README provides Fairseq training/evaluation commands and checkpoint links.

Cons:

- Original requirements pin `torch==1.7.1+cu110` and `torchvision==0.8.2+cu110`.
- Requires Fairseq from Git and optionally NVIDIA Apex.
- The current project environment uses Windows, Python 3.10, PyTorch `2.11.0+cu128`, and RTX 3060.
- Old Fairseq/Apex stacks are high risk on native Windows.
- Integration into the project benchmark schema would require parsing Fairseq generation outputs and adapting old task code.

### Option 2: HuggingFace TrOCR Wrapper

Pros:

- HuggingFace provides maintained TrOCR model classes and processors.
- More compatible with modern PyTorch on Windows.
- Easier single-GPU training loop control.
- Easier direct export of predictions, metadata, train history, and official TEST CSV/JSON files.
- Avoids old Fairseq/Apex dependency pressure.

Cons:

- It is not the exact Fairseq training entrypoint from the UniLM repo.
- Must document clearly that Method 4 uses the TrOCR architecture/checkpoints through HuggingFace for implementation stability.
- Need to ensure checkpoint/model identity is still TrOCR and cite the Microsoft UniLM source.

### Recommendation

Use a HuggingFace TrOCR wrapper for implementation on Windows + PyTorch `2.11.0+cu128` + RTX 3060.

Reason:

The original UniLM/Fairseq TrOCR implementation is dependency-risky in this environment. A HuggingFace wrapper is safer, more maintainable, and easier to integrate with the benchmark output schema while preserving the TrOCR model family and pretrained tokenizer/processor behavior.

The UniLM repo remains the method source/onboarding reference, but the runnable benchmark adapter should use HuggingFace TrOCR unless a later environment is created specifically for old Fairseq.

## C. Current TrOCR Pipeline Summary

Original UniLM/Fairseq pipeline:

- Training: `fairseq-train --user-dir ./ --task text_recognition ...`
- Evaluation: `fairseq-generate --user-dir ./ --task text_recognition ...`
- Task registration: `trocr/task.py`
- Dataset loading: `trocr/data.py`
- Model definition: `trocr/trocr_models.py`
- Inference example: `trocr/pic_inference.py`
- Tokenization: Fairseq BPE, GPT-2 BPE, or SentencePiece depending on flags.

HuggingFace route equivalent:

- Processor: `TrOCRProcessor`
- Model: `VisionEncoderDecoderModel`
- Encoder: ViT/DeiT/BEiT-like image encoder depending on checkpoint
- Decoder: autoregressive text Transformer
- Tokenizer: pretrained subword tokenizer from the checkpoint
- Image processor: pretrained image processor from the checkpoint

## D. Dataset Adaptation Plan

Source dataset:

```text
E:\OCR-HS02\Crop_HS02DB\
  train\
  val\
  test\
  charset.txt
```

Each split contains image files and matching `.txt` files.

Example:

```text
train\CQ07_03_dvsdvc.jpg
train\CQ07_03_dvsdvc.txt
```

Preparation output:

```text
outputs/trocr/run_001/
  manifests/
    train.csv
    val.csv
    test.csv
  metadata.json
```

Manifest columns:

```text
split
image_path
class_name
ground_truth
```

Rules:

- Read text files as UTF-8 first, then UTF-8-SIG fallback.
- Preserve Vietnamese Unicode exactly.
- Preserve original case.
- Preserve absolute `image_path`.
- Extract `class_name` as everything after the first underscore in the filename stem.
- Do not use TEST labels for training, validation, tokenizer fitting, or model selection.
- Validate image/text pairing before training.
- Validate cross-split duplicate basenames.

No TEST leakage:

- Train loop uses only `train`.
- Validation loop uses only `val`.
- Official result uses only `test`.
- Fixed charset audit may scan all splits only for reporting unknown characters, not for training.

## E. Tokenizer Handling Plan

TrOCR uses subword/BPE tokenizer, not fixed character output.

Important decisions:

- Do not replace TrOCR tokenizer with the fixed dataset charset.
- Preserve the pretrained tokenizer associated with the chosen checkpoint.
- Use fixed dataset charset only for:
  - dataset validation
  - metadata
  - unknown-character audit
  - fair benchmark documentation
- Do not strip accents.
- Do not normalize Vietnamese text to ASCII.
- Compute CER/WER using lowercase-normalized text only.
- Keep original Vietnamese ground truth and predictions unchanged in exports.

Tokenizer smoke checks:

1. Load pretrained processor/tokenizer.
2. Encode representative Vietnamese labels.
3. Decode token IDs back to text.
4. Compare whether accents are preserved.
5. Record any tokenizer normalization behavior in metadata.

Unknown-character audit:

- Load fixed dataset charset from:

```text
E:\OCR-HS02\Crop_HS02DB\charset.txt
```

- Scan train/val/test labels against it.
- Record:

```json
{
  "fixed_charset_path": "E:\\OCR-HS02\\Crop_HS02DB\\charset.txt",
  "charset_source": "fixed dataset charset",
  "fixed_charset_size": 165,
  "unknown_chars_by_split": {
    "train": [],
    "val": [],
    "test": []
  },
  "model_tokenizer_type": "subword/BPE",
  "fixed_charset_used_as_output_head": false
}
```

## F. Training Plan

### GPU Usage

Before training:

- Check `torch.cuda.is_available()`.
- Record GPU name.
- Record CUDA/cuDNN availability if detectable.
- Use GPU by default if available.
- Keep CPU fallback.

Expected environment:

- GPU: `NVIDIA GeForce RTX 3060`
- VRAM: `12GB`
- PyTorch: current project has CUDA-enabled PyTorch available.

### Model Choice

Start with a smaller checkpoint for feasibility:

- Preferred first candidate: `microsoft/trocr-small-handwritten`
- Alternative if small is too weak and memory allows: `microsoft/trocr-base-handwritten`

Reason:

- Handwritten checkpoint is closer to Crop_HS02DB than printed/scene checkpoints.
- Small model reduces GPU-memory and training-time risk.

### Smoke Test First

First smoke training should use:

- batch size `1` or `2`
- max train steps `1`
- max validation batches `1`
- no full training
- checkpoint save enabled
- `train_history.csv` initialized from epoch 1

### Full Training Defaults

Conservative initial full-training settings:

- batch size: start with `4` for `trocr-small-handwritten`
- gradient accumulation if needed
- epochs: choose after smoke and short pilot
- learning rate: low fine-tuning LR, likely around `5e-5` or lower
- mixed precision: optional only after smoke is stable

### Train History

Write:

```text
outputs/trocr/run_001/test_eval/train_history.csv
```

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

Use `utf-8-sig`.

### Checkpoint Traceability

Save best checkpoint by validation CER:

```text
outputs/trocr/run_001/checkpoints/
```

Metadata must include:

- checkpoint path
- best validation epoch
- best validation CER
- checkpoint source
- whether TEST used saved checkpoint
- pretrained model name
- processor/tokenizer name
- exact training command

Large checkpoint files should remain ignored by Git.

## G. Official TEST Export Plan

Official TEST folder:

```text
outputs/trocr/run_001/test_eval/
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
train_history.csv
```

`predictions.csv` columns:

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

`per_sample_metrics.csv` columns:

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

`per_class_metrics.csv` columns:

```text
class_name
num_samples
avg_cer
avg_wer
avg_gt_len
avg_pred_len
blank_rate
```

`test_summary.csv` columns:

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

Metric rules:

- Lowercase both ground truth and prediction before CER/WER.
- Preserve original Unicode strings in export/display columns.
- Official comparison uses TEST metrics only.

Qualitative samples:

- Select 7 fixed TEST samples from 7 different `class_name` groups.
- Render original image, class name, GT, prediction, lowercase fields, CER, and WER.

## H. Dependency Plan

### Preferred HuggingFace Route Dependencies

Likely packages:

```text
transformers
accelerate
datasets
evaluate
sentencepiece
protobuf
pillow
opencv-python
torch
torchvision
```

Install only after checking compatibility with the current environment.

### Original Fairseq Route Dependencies

Original requirements:

```text
torch==1.7.1+cu110
torchvision==0.8.2+cu110
timm==0.4.5
fairseq from Git
apex
fastwer
```

This route is not recommended on native Windows + PyTorch 2.11 unless isolated in a separate environment.

## I. Smoke Test Acceptance Criteria

### Prepare Smoke

Must verify:

- train/val/test read successfully
- split counts match expected dataset counts
- missing image-label pairs = 0
- cross-split duplicate basenames = 0
- fixed charset loaded
- unknown-character audit completed
- manifests written with UTF-8-SIG

### Tokenizer Smoke

Must verify:

- pretrained processor loads
- Vietnamese samples encode and decode
- accents are preserved or tokenizer behavior is documented
- no ASCII normalization is applied by project code

### One-Batch Train Smoke

Must verify:

- GPU detected and used if available
- model builds
- dataloader loads a batch
- forward pass works
- backward pass works
- checkpoint save works
- `train_history.csv` writes epoch 1 row

### One-Batch TEST Export Smoke

Must verify:

- saved checkpoint restores
- TEST subset predicts
- benchmark CSV/JSON files are created
- original Vietnamese text is preserved
- lowercase-normalized CER/WER are computed

## J. Risks

### High Risk

- Dependency risk: original UniLM/Fairseq stack is old and may not run cleanly on Windows/PyTorch 2.11.
- Tokenizer/vocab risk: fixed 165-character charset cannot directly replace TrOCR subword tokenizer without breaking pretrained decoder compatibility.
- Pretrained checkpoint risk: changing tokenizer/dictionary can invalidate decoder embeddings and output projection.
- GPU memory risk: TrOCR base/large at `384x384` may be too heavy for RTX 3060 with practical batch sizes.

### Medium Risk

- Vietnamese tokenizer round-trip may not be perfectly identity-preserving depending on tokenizer normalization.
- Benchmark export risk: HuggingFace generation outputs must be carefully aligned with image paths/class names.
- Train/val/test leakage risk if manifests are generated incorrectly.
- Sequence length risk for long Vietnamese administrative fields.
- Checkpoint file size must remain ignored by Git.

### Low Risk

- Fixed charset validation is straightforward as metadata/audit.
- CSV/JSON output schema can reuse existing benchmark helpers.
- Class-name extraction rule is already established.

## K. Implementation Order

1. Create TrOCR benchmark adapter script without modifying original UniLM source.
2. Add `prepare` mode to build manifests from Crop_HS02DB.
3. Add fixed charset audit and metadata writing.
4. Add tokenizer smoke mode for pretrained TrOCR processor.
5. Add one-batch train smoke mode.
6. Add train mode with epoch-level validation and `train_history.csv`.
7. Add checkpoint traceability.
8. Add official TEST export mode.
9. Run smoke tests only.
10. Prepare full-training command manually after smoke passes.

## L. First Smoke Test Command After Implementation

Proposed first command:

```powershell
cd E:\OCR-HS02\repos\trocr
python benchmark_custom.py --mode prepare --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --output_dir E:\OCR-HS02\outputs\trocr\run_001 --charset_path E:\OCR-HS02\Crop_HS02DB\charset.txt --smoke
```

Expected result:

- manifests created under `outputs/trocr/run_001/manifests/`
- fixed charset metadata created
- no model training starts
- no TEST metrics are computed

