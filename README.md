ecommerce_remarketing_analysis.ipynb
│
├── Cell 1  — Cài đặt thư viện & cấu hình màu sắc
├── Cell 2  — Tải dataset thật từ Kaggle (UCI Online Retail II)
├── Cell 3  — Load & xem trước dữ liệu
├── Cell 4  — Data Cleaning & Feature Engineering
├── Cell 5  — Exploratory Data Analysis (EDA)
├── Cell 6  — Tính toán RFM Score & Phân khúc khách hàng
├── Cell 7  — RFM Visualization Dashboard
├── Cell 8  — Bảng chiến lược Remarketing theo Segment
├── Cell 9  — KPI Marketing Dashboard (Before vs After)
├── Cell 10 — Cohort Retention Analysis
└── Cell 11 — Tổng kết & Key Insights
 Data Cleaning


Loại bỏ giao dịch bị hủy (InvoiceNo bắt đầu bằng "C")
Xử lý missing values trong CustomerID
Lọc Quantity và UnitPrice âm (dữ liệu lỗi)
Chuẩn hóa tên cột động bằng string matching
Feature engineering: tạo cột Revenue = Quantity × UnitPrice


2. Exploratory Data Analysis (EDA)


Time Series Analysis: Phân tích xu hướng doanh thu theo tháng
Aggregation: GroupBy theo tháng, quốc gia, sản phẩm
Distribution Analysis: Top 10 sản phẩm bán chạy nhất
Geographic Analysis: Phân bố doanh thu theo quốc gia


3. RFM Analysis (Kỹ thuật cốt lõi)


Recency (R): Số ngày kể từ lần mua gần nhất → khách hàng gần đây
Frequency (F): Số lần mua hàng → mức độ thường xuyên
Monetary (M): Tổng giá trị chi tiêu → giá trị kinh tế
Scoring: Dùng pd.qcut() chia thành 5 nhóm (1–5) cho mỗi chiều
Segmentation: Kết hợp R+F+M score để phân loại thành 5 segments
