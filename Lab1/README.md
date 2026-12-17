# TIME SERIES LAB - PHÂN TÍCH DỮ LIỆU CHUỖI THỜI GIAN VÀ DỰ BÁO
## BÀI THỰC HÀNH SỐ 1 (CHƯƠNG 2): KHÁM PHÁ ĐẶC TÍNH DỮ LIỆU & LÀM SẠCH CHẤT LƯỢNG TIME SERIES

## 1. CẤU TRÚC THƯ MỤC DỰ ÁN (PROJECT DIRECTORY TREE)

Cấu trúc thư mục được thiết kế và module hóa chuẩn mực theo quy chuẩn kỹ thuật:

```text
lab1-time-series-eda/
├── data/
│   ├── raw/
│   │   └── airline-passengers.csv       # Dữ liệu gốc AirPassengers (1949–1960)
│   └── processed/
│       └── airpassengers_clean.csv      # Chuỗi sạch sau xử lý missing (BT4)
|
│── docs/ 
│   └── lab1_description.md              # Tài liệu mô tả Lab 1
│
├── notebooks/                           
│   ├── bt1_acf_pacf.ipynb               # BT1: Tải dữ liệu sơ bộ, tính & phân tích ACF/PACF (40 lags)
│   ├── bt2_white_noise.ipynb            # BT2: Sinh 1000 điểm White Noise, so sánh ACF & 5 dòng nhận xét
│   ├── bt3_decomposition.ipynb          # BT3: Classical / STL decomposition (period=12)
│   ├── bt4_data_quality.ipynb           # BT4: Giả lập NaN, ffill/interpolation, phát hiện outliers
│   └── bt5_visualization.ipynb          # BT5: Line, rolling (window=12), seasonal plot & heatmap
│
├── src/
│   ├── __init__.py
│   ├── config.py                        # Đường dẫn, tham số (lags=40, window=12, period=12, seed=42)
│   ├── data_loader.py                   # Tải dữ liệu, kiểm tra sơ bộ (head, info, plot)
│   ├── data_quality.py                  # Missing values & Outliers (BT4)
│   ├── visualization.py                 # Line, rolling, seasonal plot, heatmap (BT5)
│   ├── decomposition.py                 # Classical / STL decomposition (BT3)
│   └── autocorrelation.py               # ACF/PACF & White Noise comparison (BT1, BT2)
├── outputs/
│   ├── figures/                         # Toàn bộ biểu đồ đầu ra
│   │   ├── 01_raw_overview.png
│   │   ├── 02_missing_comparison.png
│   │   ├── 03_outliers_detection.png
│   │   ├── 04_line_rolling.png
│   │   ├── 05_seasonal_plot.png
│   │   ├── 06_seasonality_heatmap.png
│   │   ├── 07_decomposition.png
│   │   ├── 08_acf_pacf_airpassengers.png
│   │   ├── 09_acf_white_noise.png
│   │   └── 10_acf_comparison.png
│   └── report.md                        # Báo cáo tổng hợp 7 mục (BT6)
├── main.py                              # Entry point chạy toàn bộ pipeline
└── requirements.txt                     # Danh sách thư viện Python cần thiết
```
---

## 2. YÊU CẦU MÔI TRƯỜNG & HƯỚNG DẪN CÀI ĐẶT

### 2.1. Yêu cầu hệ thống
- **Python:** Phiên bản `>= 3.9` (khuyến nghị Python 3.10, `3.11`, 3.12, 3.13 hoặc 3.14).
- Hệ điều hành: Windows, macOS, hoặc Linux.

### 2.2. Các bước cài đặt
Khởi chạy terminal tại thư mục `time-series-lab1/`:

```bash
# Di chuyển vào thư mục dự án
cd Lab-Times-Series-

# (Tùy chọn) Khởi tạo và kích hoạt môi trường ảo
py -3.11 -m venv .venv
# Trên Windows PowerShell:
.\.venv\Scripts\Activate
# Trên Linux / macOS:
source .venv/bin/activate

# Cài đặt toàn bộ thư viện cần thiết
pip install -r requirements.txt
```

---