# Logo Detection & Classification

> Phân loại & định vị logo/thương hiệu trong ảnh

---

## 📁 Cấu trúc thư mục

```
DAMH_XLA/
│
├── data/
│   ├── raw/                  # Dataset gốc (FlickrLogos-32)
│   ├── processed/            # Ảnh đã xử lý
│   └── annotations/          # File annotation (YOLO format)
│
├── models/                   # Code model
│   └── yolov8/
│
├── src/
│   ├── train.py              # Script training
│   ├── inference.py          # Script predict
│   └── utils.py              # Hàm tiện ích
│
├── notebooks/                # Jupyter notebooks
│
├── app/
│   └── gradio_app.py         # Giao diện Gradio
│
├── outputs/
│   └── checkpoints/          # Model weights (.pt)
│
├── docs/                     # Báo cáo, tài liệu
│
├── .gitignore
├── requirements.txt
└── README.md
```
