# AGENTS.md

## Goal
Set up a reusable benchmark workspace for multiple HTR/OCR repositories.

## Required workflow
For any new repository added to this project, follow this order:

1. Clone the repository into `repos/<repo_name>`.
2. Read the README and inspect the main source files before making major edits.
3. Create a human-readable summary file under `docs/`.
4. Explain:
   - repository purpose
   - important files
   - training flow
   - inference flow
   - dataset assumptions
   - minimal changes needed to support a custom dataset
5. Do not start major code edits until the summary file is written.

## Output requirements
For each repository, create:
- `docs/<repo_name>_overview.md`

The overview file must include:
- repository purpose
- important files
- model architecture in simple language
- training entrypoint
- inference entrypoint
- current dataset format
- minimal adaptation plan for custom dataset

## Workspace rules
- Put cloned repos in `repos/`
- Put documentation in `docs/`
- Put outputs in `outputs/`
- Put reusable helper scripts in `tools/`
- Put reusable skills in `skills/`

## Constraints
- Prefer minimal, reversible changes.
- State uncertainty clearly.
- Do not rewrite the whole repository unless necessary.

## Done when
A repository onboarding task is complete only when:
1. the repo is cloned
2. the README and key files are read
3. the overview markdown file exists
4. the current dataset assumptions are documented
5. the minimal adaptation plan is written

## Evaluation normalization rule

* For all OCR/HTR methods in this project:
* Before computing CER and WER, convert both ground-truth text and predicted text to lowercase.
* Uppercase vs lowercase must not affect evaluation.
* Keep original prediction text unchanged for qualitative display/export.
* Use lowercase-normalized text only for metric computation.

## Standardized method metadata

For every method, store these fields:

* Model
* Nhóm mô hình
* Paper
* Code / Repo
* Framework / Version
* Input size
* Tokenizer / Charset
* Decoder
* Loss
* Pretrained
* Checkpoint used
* Epoch
* Batch size
* Learning rate
* Dataset format used
* Evaluation rule
* CER
* WER
* Thời gian train
* Ghi chú điều chỉnh chính

## Reusable output schema

Every method must export:

`outputs/<method_name>/run_xxx/`

with:

* predictions.csv
* samples/
* metrics.json if available

predictions.csv must contain:

* image_path
* class_name
* ground_truth
* prediction
* ground_truth_lower
* prediction_lower
* cer
* wer

## Final reporting rule

Do not generate the final Vietnamese + English consolidated report now.

The final bilingual report must only be generated after all methods are completed.

## Reproducibility rule

For every method store:

* exact command run
* commit reference
* output folder path

## Run artifact rule

Inside each method run folder:

`outputs/<method_name>/run_xxx/`

store:

* predictions.csv
* samples/
* metrics.json
* metadata.json
* train_loss_curve.png
* cer_curve.png
* wer_curve.png
* cer_distribution.png
* length_comparison.png

## Metrics file rule

`metrics.json` should store when available:

* best_epoch
* train_loss per epoch
* cer_per_epoch
* wer_per_epoch
* final CER
* final WER
* train time

If an older run does not contain full historical values, keep the field present and state the limitation clearly.

## Metadata file rule

`metadata.json` should store the standardized method metadata fields and reproducibility fields together for each run.

## Final benchmark result rule

For every completed method, the final document must use TEST results as the official benchmark result.

Required test outputs:

* final test CER
* final test WER
* test predictions.csv
* 7 qualitative test samples
* test_cer_distribution.png
* test_length_comparison.png
* test_error_by_class.png

The final comparison table across methods must use test metrics only.

Validation remains only for training analysis.

## Structured output priority rule

Do not prioritize exporting plot images anymore.

For the current method and all future methods, prioritize precise structured source data so plots can be created manually later.

Keep existing plot exports if they already exist or are useful, but structured data is the required benchmark output.

## Structured benchmark files rule

Inside each official test output folder, add these structured files:

* `test_summary.csv`
* `per_sample_metrics.csv`
* `per_class_metrics.csv`
* `train_history.csv`
* `qualitative_samples.csv`

### `test_summary.csv`

Columns:

* model
* cer
* wer
* test_set_size
* blank_rate
* avg_gt_len
* avg_pred_len
* epoch
* batch_size
* learning_rate
* train_time

### `per_sample_metrics.csv`

Columns:

* image_path
* class_name
* ground_truth
* prediction
* ground_truth_lower
* prediction_lower
* gt_len
* pred_len
* cer
* wer

### `per_class_metrics.csv`

Columns:

* class_name
* num_samples
* avg_cer
* avg_wer
* avg_gt_len
* avg_pred_len
* blank_rate

### `train_history.csv`

If per-epoch history exists, export:

* epoch
* train_loss
* val_cer
* val_wer
* word_accuracy

If full history is not available, export the recoverable fields and document the limitation clearly.

### `qualitative_samples.csv`

Columns:

* sample_id
* image_path
* class_name
* ground_truth
* prediction
* ground_truth_lower
* prediction_lower
* cer
* wer

## Structured metric rule

For all methods:

* CER and WER must still use lowercase-normalized text only
* keep original text unchanged for display and export
* apply this output schema consistently across later methods

Do not generate the final Vietnamese + English consolidated report until all methods are completed.

## CSV encoding rule

For all OCR/HTR benchmark CSV exports, use `utf-8-sig` by default so Excel on Windows reads Vietnamese text correctly.

This applies to reusable exports such as:

* `predictions.csv`
* `test_summary.csv`
* `per_sample_metrics.csv`
* `per_class_metrics.csv`
* `train_history.csv`
* `qualitative_samples.csv`

## Mandatory train history rule

For every next OCR/HTR method, `train_history.csv` must be exported automatically from epoch 1 during training.

Required columns:

* `epoch`
* `train_loss`
* `val_cer`
* `val_wer`
* `val_word_accuracy`
* `learning_rate`
* `epoch_time_seconds`
* `best_model_updated`

Requirements:

* save every epoch starting from epoch 1
* use `utf-8-sig`
* save it inside the official test output folder
* never reconstruct it later from terminal logs again

This is now a mandatory benchmark output for every later method.

## Benchmark document policy

For every OCR/HTR method, after the official TEST stage is completed, generate the final benchmark document using this exact section order:

* `A. Method identity`
* `B. Technical method description`
* `C. Adaptation for custom dataset`
* `D. Training configuration`
* `E. Training summary`
* `F. Official TEST results`
* `G. Per-class analysis`
* `H. Failure analysis`
* `I. Input schema`
* `J. Limitations`
* `K. Comparison: original method vs custom dataset`

Every method document must also include this mandatory benchmark table:

* `Model | Model group | Input size | Tokenizer / Charset | Loss | Pretrained | Epoch | Batch size | CER | WER | Train time`

Mandatory rules:

* use only official TEST outputs
* CER/WER must always use lowercase-normalized text
* keep original text unchanged for display/export
* the document must exist in Vietnamese and English only after the method is finalized
* do not generate the final cross-method comparison until multiple methods exist
* keep the same document structure across all methods

## Official benchmark separation rule

* validation metrics are only for training analysis
* official benchmark result must always use TEST only
* never mix validation numbers into the final method comparison

## Checkpoint traceability rule

* record best validation epoch
* record checkpoint source used for TEST
* record whether TEST used a saved checkpoint or an in-memory best model

## Baseline validity rule

* if a baseline method runs but remains imperfect, document why it still qualifies as a valid runnable baseline
* state clearly whether limitations come from dataset difficulty, baseline simplicity, or implementation constraints

## GPU usage rule

For every later OCR/HTR method:

* before training any method, check whether the active framework detects GPU
* check TensorFlow GPU visibility for TensorFlow methods
* check PyTorch CUDA visibility for PyTorch methods
* if GPU is available, use GPU by default
* if GPU is not detected, clearly report that training is running on CPU
* do not force GPU-specific code that breaks CPU fallback
* keep commands portable when possible
* for full training, recommend batch size based on available GPU memory
* for smoke tests, still use a small batch size

`metadata.json` must include GPU information when detectable:

* GPU name
* CUDA/cuDNN availability if detectable
* framework GPU detection result
* whether the run used GPU or CPU

## Fixed dataset charset rule

For all OCR/HTR methods in this project:

* use the fixed dataset charset file provided with the dataset
* preserve Vietnamese Unicode exactly
* do not normalize Vietnamese text to ASCII
* do not strip accents
* do not infer or rebuild the benchmark charset dynamically from train, validation, or test labels
* record `charset_source = "fixed dataset charset"` in metadata
* record the exact charset file path used in metadata
* if any label contains characters missing from the fixed charset, report those characters clearly in metadata
* do not silently drop or regex-remove characters missing from the fixed charset

For attention decoders:

* keep the original dataset charset unchanged
* add decoder control tokens such as `[GO]` and `[s]` only internally
* remove decoder control tokens from exported predictions
* exclude decoder control tokens from CER/WER computation
