# Benchmark phương pháp 1: SimpleHTR

## A. Method identity

- Tên phương pháp: `SimpleHTR`
- Paper / nguồn phương pháp: baseline từ repository `githubharald/simplehtr`
- GitHub repo: <https://github.com/githubharald/simplehtr>
- Nhóm mô hình: `CNN-RNN-CTC`
- Run chính thức: `E:\OCR-HS02\outputs\simplehtr\run_004`
- Official TEST folder: `E:\OCR-HS02\outputs\simplehtr\run_004\test_eval`

## B. Technical method description

- Input: ảnh crop chữ viết tay dạng grayscale từ bộ `Crop_HS02DB`.
- Preprocessing: resize về `256x32` cho nhánh custom, chuẩn hóa ảnh, giữ nguyên Unicode tiếng Việt trong nhãn và dự đoán.
- Model architecture: CNN trích xuất đặc trưng ảnh, BiLSTM mô hình hóa chuỗi, lớp CTC để học căn chỉnh ảnh-văn bản.
- Tokenizer / Charset: charset ký tự kích thước `165`, lấy từ `E:\OCR-HS02\Crop_HS02DB\charset.txt`, được kiểm tra khớp chính xác với ký tự trong `train + val`.
- Decoder: best-path CTC decoder.
- Loss: CTC.

## C. Adaptation for custom dataset

Các thay đổi tối thiểu so với repo gốc:

- Thêm loader custom cho cấu trúc `train/`, `val/`, `test/` với cặp ảnh và `.txt` cùng stem.
- Giữ nguyên IAM loader và kiến trúc SimpleHTR gốc.
- Tắt `line_mode` cho dataset custom.
- Dùng input width `256` cho custom path để tăng ngân sách CTC lên khoảng `64` ký tự.
- Dùng `charset.txt` của dataset khi có, nhưng chỉ chấp nhận nếu khớp với ký tự `train + val`; TEST không được dùng để tạo charset.
- Thêm export benchmark chuẩn: `predictions.csv`, `metrics.json`, `metadata.json`, `test_summary.csv`, `per_sample_metrics.csv`, `per_class_metrics.csv`, `qualitative_samples.csv`, `samples/`.
- CSV dùng `utf-8-sig` để Excel trên Windows đọc đúng tiếng Việt.
- CER/WER được tính bằng lowercase-normalized text; text gốc vẫn giữ nguyên trong export.

## D. Training configuration

- Dataset: `E:\OCR-HS02\Crop_HS02DB`
- Split: train `13,745`, val `5,402`, test `8,146`
- Input size: `256x32`
- Charset size: `165`
- Batch size: `500`
- Decoder: `bestpath`
- Early stopping: `3`
- Best validation epoch: `58`
- Checkpoint dùng cho TEST: `E:\OCR-HS02\outputs\simplehtr\run_004\checkpoints\snapshot-44`
- Train time: `4860.960543394089` giây, khoảng `81.02` phút
- Lệnh train:

```powershell
python main.py --mode train --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --batch_size 500 --early_stopping 3 --export_dir E:\OCR-HS02\outputs\simplehtr\run_004\validation --test_export_dir E:\OCR-HS02\outputs\simplehtr\run_004\test_eval
```

- Lệnh TEST:

```powershell
python main.py --mode test --dataset_format custom --data_dir E:\OCR-HS02\Crop_HS02DB --export_dir E:\OCR-HS02\outputs\simplehtr\run_004\validation --test_export_dir E:\OCR-HS02\outputs\simplehtr\run_004\test_eval
```

## E. Training summary

- `train_history.csv` được ghi từ epoch 1.
- Tổng số epoch đã chạy: `61`.
- Best validation epoch: `58`.
- Best validation CER: `0.170015`.
- Best validation WER: `0.405849`.
- Best validation word accuracy: `0.554239`.
- Early stopping epoch: `61`.
- Final stop reason: sau epoch tốt nhất `58`, các epoch `59`, `60`, `61` không cải thiện validation CER; training dừng theo `--early_stopping 3`.

## F. Official TEST results

Tất cả kết quả chính thức dưới đây lấy từ `E:\OCR-HS02\outputs\simplehtr\run_004\test_eval`.

- Official TEST CER: `0.16987576250205075`
- Official TEST WER: `0.4089831401475237`
- Word accuracy: `0.5365823717161797`
- Test set size: `8146`
- Blank/whitespace prediction rate: `0.00012275963663147557`
- Average GT length: `8.230910876503806`
- Average prediction length: `8.061134299042475`

Qualitative samples:

- `01_cqqlvc`: GT `CQ07` -> PRED `CQ07`, CER `0.000000`, WER `0.000000`
- `02_shvc`: GT `VC07` -> PRED `VC07`, CER `0.000000`, WER `0.000000`
- `03_dvsdvc`: GT `Phòng dịch vụ khách hàng` -> PRED `Phòng Dh vụ kấch hàng`, CER `0.166667`, WER `0.400000`
- `04_hvtks`: GT `HỒ VĂN TÂM` -> PRED `HÀ VĂn TÂh`, CER `0.200000`, WER `0.666667`
- `06_sn`: GT `18` -> PRED `18`, CER `0.000000`, WER `0.000000`
- `07_st`: GT `1` -> PRED `1`, CER `0.000000`, WER `0.000000`
- `08_sn`: GT `1963` -> PRED `1963`, CER `0.000000`, WER `0.000000`

## G. Per-class analysis

Nhóm có CER trung bình thấp nhất:

- `33_tdgdpt`: `177` mẫu, avg CER `0.021309`, avg WER `0.073446`
- `34_tdcmcn`: `177` mẫu, avg CER `0.030569`, avg WER `0.090395`
- `57_lcgdcs`: `176` mẫu, avg CER `0.035795`, avg WER `0.062500`
- `56_ltbh`: `174` mẫu, avg CER `0.040230`, avg WER `0.097701`
- `26_cdnnvc`: `175` mẫu, avg CER `0.049480`, avg WER `0.152667`

Nhóm khó nhất theo CER trung bình:

- `14_qqh`: `156` mẫu, avg CER `0.498699`, avg WER `0.873932`
- `05_tgk`: `12` mẫu, avg CER `0.485648`, avg WER `0.958333`
- `13_qxp`: `160` mẫu, avg CER `0.483569`, avg WER `0.858333`
- `11_nqh`: `156` mẫu, avg CER `0.478206`, avg WER `0.854701`
- `10_nxp`: `160` mẫu, avg CER `0.415203`, avg WER `0.767708`

## H. Failure analysis

- Trường ngắn như mã, số, năm sinh, số thứ tự thường nhận dạng tốt hơn rõ rệt.
- Trường dài tiếng Việt có dấu, nhiều từ, hoặc tên cơ quan/đơn vị thường khó hơn.
- Một số lỗi phổ biến gồm nhầm dấu tiếng Việt, thay ký tự gần hình dạng, thiếu hoặc thay từ trong chuỗi dài.
- WER cao hơn CER vì chỉ cần sai một phần trong một từ thì từ đó đã bị tính sai.
- Baseline vẫn hợp lệ vì training, validation, checkpoint, TEST export đều chạy hoàn chỉnh; dự đoán không collapse về blank/whitespace.

## I. Input schema

Dataset dùng cấu trúc:

```text
E:\OCR-HS02\Crop_HS02DB\
├─ train\
├─ val\
├─ test\
└─ charset.txt
```

Quy tắc dữ liệu:

- Mỗi ảnh có một file `.txt` cùng stem.
- Ví dụ: `CQ07_03_dvsdvc.jpg` và `CQ07_03_dvsdvc.txt`.
- `class_name` là phần sau dấu gạch dưới đầu tiên trong filename stem.
- Ví dụ: `CQ07_03_dvsdvc` -> `03_dvsdvc`.
- Charset được lấy từ `charset.txt`, kiểm tra khớp với `train + val`, không dùng TEST để tạo charset.

## J. Limitations

- SimpleHTR là baseline tương đối đơn giản, không phải mô hình mạnh nhất cho chữ viết tay tiếng Việt nhiều dấu.
- Input width `256` cải thiện CTC budget nhưng vẫn có thể hạn chế với một số trường rất dài.
- Checkpoint `snapshot-44` là checkpoint save thứ 44, tương ứng best validation epoch `58`; tên snapshot không trực tiếp bằng epoch.
- Learning rate được ghi là `SimpleHTR default` vì repo gốc không expose learning rate qua CLI trong artifact hiện tại.

## K. Comparison: original method vs custom dataset

Repo gốc báo cáo trên IAM handwriting khoảng `10%` CER và khoảng `3/4` từ validation đúng. Kết quả này không so sánh trực tiếp 1-1 với `Crop_HS02DB` vì dataset khác ngôn ngữ, trường thông tin, charset và phân phối ảnh.

Trên official TEST của `Crop_HS02DB`, SimpleHTR đạt CER `16.99%`, WER `40.90%`, word accuracy `53.66%`. Đây là baseline runnable hợp lệ: có train/test đầy đủ, metric có ý nghĩa, export chuẩn benchmark và giữ đúng quy tắc lowercase-normalized CER/WER.

| Model | Model group | Input size | Tokenizer / Charset | Loss | Pretrained | Epoch | Batch size | CER | WER | Train time |
|---|---|---|---|---|---|---:|---:|---:|---:|---:|
| SimpleHTR | CNN-RNN-CTC | 256x32 | 165 chars from train+val charset.txt | CTC | false | 58 | 500 | 0.16987576250205075 | 0.4089831401475237 | 4860.960543394089s |
