# QUANTIZ

Repo này gồm 3 phần chính để chạy pipeline nhận diện biển báo:

1. `quantization_model`: train model TinyCNN, export ONNX/TFLite.
2. `esp32_c_infer_script`: firmware ESP32-S3 chạy inference qua HTTP `/infer`.
3. `esp32_transfer_python_script`: client Python gửi ảnh sang ESP32 và lấy kết quả.

## 1) Clone Source

```powershell
git clone <REPO_URL>
cd QUANTIZ
```

## 2) Cấu Trúc Thư Mục

- `quantization_model/`: huấn luyện, self-training, export, đánh giá.
- `esp32_c_infer_script/`: project ESP-IDF cho ESP32-S3.
- `esp32_transfer_python_script/`: script test 1 ảnh hoặc cả thư mục ảnh qua API ESP32.

## 3) Luồng Chạy Nhanh Sau Khi Clone

### Bước A: Chuẩn bị model (PC)

```powershell
cd quantization_model
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python scripts/utils/arguemted_data.py
python scripts/training/train_tinycnn.py
python scripts/export/export_tinycnn_onnx.py
python scripts/export/convert_onnx_to_tflite.py
```

### Bước B: Build + flash ESP32

```powershell
cd ..\esp32_c_infer_script
idf.py set-target esp32s3
idf.py build
idf.py -p COMx flash monitor
```

Khi chạy thành công, monitor sẽ in IP ESP32 (ví dụ `192.168.1.50`).

### Bước C: Gửi ảnh test sang ESP32

```powershell
cd ..\esp32_transfer_python_script
python -m venv .venv
.\.venv\Scripts\activate
pip install requests opencv-python numpy pandas
python send_one_image.py "duong_dan_anh.png" --ip 192.168.1.50
```

## 4) Yêu Cầu Môi Trường

- Windows 10/11 (khuyến nghị theo setup hiện tại).
- Python 3.10+.
- ESP-IDF 5.2.x cho firmware ESP32-S3.
- ESP32-S3 cùng mạng Wi-Fi với máy tính.

## 5) README Chi Tiết Theo Module

- `quantization_model/README.md`
- `esp32_c_infer_script/README.md`
- `esp32_transfer_python_script/README.md`

## 6) Ghi Chú

- Các thư mục sinh ra khi build/chạy thử (`build/`, `__pycache__/`, venv, log tạm) đã được đưa vào `.gitignore`.
- Nếu bạn dùng git ở thư mục ngoài cùng, commit sẽ sạch hơn và dễ clone/chạy lại.
