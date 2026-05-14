# AttentionHTR Overview

## Repository Purpose

AttentionHTR is a PyTorch handwritten text recognition repository based on an attention encoder-decoder architecture. It adapts the Clova AI deep text recognition benchmark for HTR and supports transfer learning from scene text recognition models to handwritten word recognition datasets such as IAM and Imgur5K.

The paper/repository focus is word-level HTR with optional pretrained models. The recommended model configuration is:

```text
TPS transformation + ResNet feature extractor + BiLSTM sequence modeling + Attention decoder
```

## Important Files

| File | Purpose |
|---|---|
| `README.md` | Main setup, pretrained model, demo, training, and inference instructions. |
| `requirements.txt` | Python dependencies. Tested upstream with Python 3.6.8, PyTorch 1.9.0, CUDA 11.5. |
| `model/train.py` | Main fine-tuning/training entrypoint. Builds dataset, model, converter, optimizer, validation loop, and checkpoints. |
| `model/test.py` | Main inference/evaluation entrypoint. Loads checkpoint, evaluates LMDB dataset, logs predictions. |
| `model/model.py` | Defines the staged recognizer: transformation, feature extraction, sequence modeling, prediction. |
| `model/modules/prediction.py` | Attention decoder implementation using an LSTM attention cell. |
| `model/modules/feature_extraction.py` | VGG, RCNN, and ResNet feature extractors. |
| `model/modules/sequence_modeling.py` | Bidirectional LSTM sequence modeling. |
| `model/modules/transformation.py` | TPS spatial transformer implementation. |
| `model/dataset.py` | LMDB dataset reader, filtering, resizing, padding, raw image dataset helper. |
| `model/utils.py` | CTC and attention label converters, charset-to-index mapping, decoding helpers. |
| `model/create_lmdb_dataset.py` | Converts image paths and labels from `gt.txt` into LMDB records. |
| `model/pytorchtools.py` | Early stopping and checkpoint save helper. |
| `datasets/process_iam.py` | IAM word-level preprocessing into image folders and `gt.txt`. |
| `datasets/process_imgur5k.py` | Imgur5K preprocessing script. |
| `datasets/README.md` | Dataset conversion notes for IAM and Imgur5K. |

## Model Architecture In Simple Language

AttentionHTR reads a cropped word image and first optionally normalizes its geometry using a TPS spatial transformer. A CNN feature extractor, usually ResNet, converts the image into visual feature columns. Two BiLSTM layers then add left-to-right and right-to-left context across those feature columns.

For the recommended AttentionHTR setup, prediction is not CTC. The decoder is a character-level attention decoder. During training it receives the previous ground-truth character as input; during inference it autoregressively predicts one character at a time until the end token `[s]` or `batch_max_length` is reached.

## Training Flow

Training entrypoint:

```text
model/train.py
```

Typical README command uses:

```text
python3 train.py --train_data <lmdb_train> --valid_data <lmdb_val> --select_data "/" --batch_ratio 1 --FT --Transformation TPS --FeatureExtraction ResNet --SequenceModeling BiLSTM --Prediction Attn --saved_model <pretrained.pth> --sensitive
```

Training flow:

1. `train.py` parses CLI arguments.
2. `Batch_Balanced_Dataset` in `model/dataset.py` opens LMDB datasets under `--train_data`.
3. Validation data is loaded by `hierarchical_dataset()` from `--valid_data`.
4. `AttnLabelConverter` or `CTCLabelConverter` is created from `opt.character`.
5. `Model(opt)` builds TPS, CNN, BiLSTM, and decoder stages.
6. If `--saved_model` is provided, weights are loaded. With `--FT`, loading uses `strict=False`.
7. Training runs iteration-by-iteration.
8. Validation runs at `opt.valInterval`, which is overwritten to one epoch based on training sample count.
9. Checkpoints are saved into `model/saved_models/<exp_name>/`.
10. Early stopping saves `checkpoint-seed<manualSeed>.pth` when validation loss improves.

## Inference Flow

Inference/testing entrypoint:

```text
model/test.py
```

Typical README command:

```text
python3 test.py --eval_data <lmdb_eval> --Transformation TPS --FeatureExtraction ResNet --SequenceModeling BiLSTM --Prediction Attn --saved_model <checkpoint.pth> --sensitive
```

Inference flow:

1. `test.py` parses CLI arguments.
2. It builds the same converter and model architecture as training.
3. It loads `--saved_model`.
4. It opens the LMDB evaluation dataset with `hierarchical_dataset()`.
5. `validation()` runs greedy decoding for either CTC or attention.
6. For attention, predicted token IDs are decoded through `AttnLabelConverter`.
7. Logs are written under `model/result/<exp_name>/`.

## Current Dataset Format

The repository expects LMDB datasets created from image-label manifests.

Source manifest format for LMDB creation:

```text
relative_image_path<TAB>ground_truth
```

`model/create_lmdb_dataset.py` expects:

```text
python create_lmdb_dataset.py --inputPath <image_root> --gtFile <gt.txt> --outputPath <lmdb_output>
```

The LMDB stores:

```text
image-000000001
label-000000001
num-samples
```

Dataset reader assumptions:

- `model/dataset.py` recursively searches leaf directories under the dataset root.
- Each leaf directory is treated as one LMDB dataset.
- Labels are read as UTF-8 from LMDB.
- By default labels longer than `batch_max_length` are filtered out.
- By default labels containing characters outside `opt.character` are filtered out.
- If `--sensitive` is not set, labels are lowercased.
- Even after loading, unsupported characters are removed with regex substitution.

## Tokenizer And Charset Assumptions

The model uses character-level decoding.

For attention decoding, `model/utils.py` defines `AttnLabelConverter`. It prepends two special tokens:

```text
[GO], [s]
```

Then it appends every character from `opt.character`.

The charset is not built from the dataset automatically. It is fixed by CLI/config:

- Default: `0123456789abcdefghijklmnopqrstuvwxyz`
- With `--sensitive`: `string.printable[:-6]`, a 94-character ASCII-oriented set.

Unicode preservation answer:

- The converter itself can preserve Vietnamese Unicode if every Vietnamese character is present in `opt.character`.
- The current default pipeline does not preserve full Vietnamese safely because `model/dataset.py` lowercases labels when `--sensitive` is absent and filters/removes characters not in `opt.character`.
- `--sensitive` avoids lowercasing, but the built-in sensitive charset is still ASCII-only and must be replaced for Crop_HS02DB.

Unknown-character answer:

- There is no explicit `[UNK]` handling in the active converters.
- Unknown characters are either filtered out at dataset construction time or removed by regex before training/evaluation.
- If an unknown character reaches `AttnLabelConverter.encode()`, it can raise a key error.

Charset source answer:

- Charset is fixed from CLI/default logic, not built from dataset.
- For Crop_HS02DB, it should be built from train+val only and passed explicitly.

## Checkpoint Behavior

Training writes checkpoints under:

```text
model/saved_models/<exp_name>/
```

Checkpoint files include:

- `checkpoint-seed<manualSeed>.pth` from early stopping on validation loss.
- `best_accuracy.pth` when validation accuracy improves.
- `best_norm_ED.pth` when normalized edit distance improves.
- `iter_<iteration>.pth` every 100,000 iterations.

Testing loads the checkpoint from `--saved_model` using `torch.load(..., map_location=device)`.

For benchmark use, checkpoint metadata must be added later to record best validation epoch, checkpoint path, and whether TEST used a saved checkpoint.

## Minimal Adaptation Plan For Crop_HS02DB

Crop_HS02DB format:

```text
E:\OCR-HS02\Crop_HS02DB\
  train\
  val\
  test\
```

Each split contains image files with matching `.txt` labels.

Minimal adaptation should be:

1. Add a custom manifest/LMDB preparation path that reads `train`, `val`, and `test`.
2. Preserve original UTF-8 Vietnamese labels exactly.
3. Build charset from train+val only, never test.
4. Pass the custom charset explicitly instead of using default or `string.printable`.
5. Disable destructive lowercasing and regex removal for custom data.
6. Keep character-level attention decoding.
7. Increase `batch_max_length` if Crop_HS02DB labels exceed the default 25.
8. Keep architecture unchanged: TPS + ResNet + BiLSTM + Attn.
9. Store `image_path` and `class_name` metadata for benchmark export.
10. Add benchmark-compatible outputs under `outputs/attention_htr/run_001/` and official TEST outputs under `outputs/attention_htr/run_001/test_eval/`.

Class extraction should follow the project convention when applicable:

```text
class_name = filename stem content after the first underscore
```

For example:

```text
CQ07_03_dvsdvc.jpg -> 03_dvsdvc
```

If folder-based class labels are used later, prefer the folder token when it is more reliable and document the rule.

## Critical Risks Before Adaptation

### High Risk

- Dataset format mismatch: AttentionHTR expects LMDB, while Crop_HS02DB is image/txt pairs in split folders.
- Charset and Unicode handling: default charset is ASCII-oriented, and current filtering/removal can drop Vietnamese characters.
- No unknown-token path: test-only or missing charset characters can be removed or cause encode failures.
- Sequence length risk: default `batch_max_length=25` may be too short for Vietnamese field strings.

### Medium Risk

- Attention decoder format: training uses teacher forcing and requires `[GO]` and `[s]`; export code must strip `[s]` without altering original text.
- Train/val/test separation: charset must use train+val only and official metrics must use test only.
- Checkpoint compatibility: pretrained models use fixed ASCII charsets, so changing `num_class` for Vietnamese may make pretrained decoder weights incompatible.
- Output schema compatibility: native logs are plain text and not benchmark CSV/JSON; custom exporters are needed.

### Low Risk

- GPU fallback: code already selects CUDA if available, CPU otherwise, but metadata logging must be added later.
- Image resizing: default `imgH=32`, `imgW=100` may be restrictive but can be adjusted without changing architecture.
- Windows LMDB map size: README notes that `map_size` may need tuning on Windows.

## Explicit Answers

Does tokenizer preserve full Unicode Vietnamese?

Not by default. The converter can handle Unicode if the custom charset contains Vietnamese characters, but current dataset filtering/lowercasing logic and ASCII default charsets would not preserve full Vietnamese safely.

Does model use character-level or token-level decoding?

Character-level decoding. Attention mode predicts one character at a time with `[GO]` and `[s]` control tokens.

Is charset fixed or built from dataset?

Fixed. It comes from `--character`, or from `string.printable[:-6]` when `--sensitive` is used. It is not built from the dataset automatically.

