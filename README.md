# Email & CRM Marketing Analytics (2023–2025)

Dự án phân tích dữ liệu **Email & CRM Marketing** theo quy trình chuẩn **End-to-End Data Analyst**: Kiểm tra chất lượng dữ liệu (Data Audit) → Làm sạch & Khôi phục dữ liệu bằng công thức (Deterministic Cleaning) → Đối chiếu kiểm chứng → Xây dựng Dashboard tương tác trên **Power BI** → Báo cáo khuyến nghị điều hành.

- **Phạm vi dữ liệu:** `500` chiến dịch gửi email (`01/2023 – 12/2025`), `44` trường dữ liệu nghiệp vụ.
- **Quy mô:** `118.78 triệu` email gửi thành công (`96.65%` Delivery Rate) · `507,963` chuyển đổi · **`1,300.49 tỷ VNĐ`** doanh thu.

---

## 1. Dashboard Power BI (Tải & Mở trực tiếp `.pbix`)

> **Cách mở nhanh:** Tải và mở trực tiếp file **[Email_CRM_Marketing.pbix](./Email_CRM_Marketing.pbix)** bằng **Power BI Desktop**. Toàn bộ dữ liệu sạch và `21` Weighted DAX Measures đã được đóng gói sẵn bên trong file `.pbix` — bạn có thể xem và lọc tương tác ngay mà không cần cấu hình thêm nguồn dữ liệu.

### Trang 1 · Executive Overview & Revenue Trend
*Theo dõi doanh thu 2023–2025, tính mùa vụ theo tháng, cơ cấu theo loại chiến dịch (`Campaign_Type`) và thương hiệu (`Brand`).*

![Executive Overview & Revenue Trend](./img_dashboard/executive_revenue.png)

### Trang 2 · CRM Funnel & Segment Conversion
*Đo lường hiệu quả chuyển đổi theo vòng đời khách hàng (`CRM_Stage`), phân khúc mục tiêu (`Target_Segment`) và ma trận `CTR % vs Conv Rate %`.*

![CRM Funnel & Segment Conversion](./img_dashboard/funnel_segments.png)

### Trang 3 · Optimization & List Health
*Tìm khung ngày/giờ vàng gửi email, kiểm soát rủi ro hủy đăng ký (`Unsub_Rate_%`), tỷ lệ trả lại (`Bounce_Rate_%`) và hiệu suất theo `Campaign_Manager`.*

![Optimization & List Health](./img_dashboard/optimization_health.png)

---

## 2. Những Insight Kinh doanh Trọng tâm

1. **Quy luật 80/20 cực mạnh từ Automation:** Chỉ riêng `Birthday/Anniversary` (`587.82 tỷ`, `44,639đ/email`) và `Abandoned Cart` (`274.43 tỷ`, `27,151đ/email`) tuy chỉ chiếm **`18.8%` số chiến dịch (`94/500`)** nhưng mang về **`66.3%` tổng doanh thu (`862.25 tỷ VNĐ`)**.
2. **Mỏ vàng Upsell bị bỏ ngỏ ở `Transactional`:** Email giao dịch đạt `Open Rate = 67.92%` (cao nhất hệ thống) và `CTR = 14.91%`, nhưng `Conv Rate` chỉ **`0.52%`** (`1,889đ/email`) do chưa gắn khối gợi ý sản phẩm/mã ưu đãi đơn kế tiếp.
3. **Cảnh báo Sức khỏe Danh sách (Deliverability):** `Weighted Bounce Rate = 2.55%` (vượt ngưỡng an toàn `< 2%`, có `77` chiến dịch `> 3.5%`); `Win-back` (`1.327%`) và `Re-engagement` (`1.268%`) có tỷ lệ hủy đăng ký cao gấp **11–12 lần** `Birthday/Anniversary` (`0.111%`).
4. **Thời điểm vàng & Đòn bẩy Sáng tạo:**
   - **Ngày tốt nhất:** Thứ 2 (`OR 47.52%`), Thứ 3 (`CTR 9.83%`, `Rev/Email 16,461đ`), Thứ 4 (`237.05 tỷ`, `Conv 5.82%`); **Thứ 7** (`OR 38.51%`, `Rev/Email 7,923đ`) và **Tháng 12** (`31.90 tỷ`, `OR 34.39%`) kém nhất.
   - **Thiết bị & Nội dung:** `Mobile` đóng góp **`66.3%` tổng doanh thu** (`862.14 tỷ`); `Has_Personalization = Yes` tăng `Rev/Email` **`+22.3%`** và `Has_Emoji_Subject = Yes` tăng **`+63.2%`**.
5. **Lưu ý Quản trị (Watch-outs):** Phát hiện **Simpson's Paradox** ở `Campaign_Manager` (manager dẫn đầu doanh thu do nắm tỷ trọng `Birthday + Abandoned Cart` cao hơn) và `220/500` chiến dịch ghi `Status` là `Draft/Scheduled/Paused/Pending/On Hold` nhưng vẫn có số gửi và doanh thu thật (`631.66 tỷ`).

---

## 3. Điểm nhấn Làm sạch Dữ liệu (`Cleaned_By_Me` vs `2_CLEANED_DATA`)

Quá trình làm sạch trong [EDA_analyze.ipynb](./EDA_analyze.ipynb) và đối chiếu trong [compare_cleaned.ipynb](./compare_cleaned.ipynb) đã xử lý triệt để các lỗi mà tab `2_CLEANED_DATA` mẫu vẫn bỏ sót (chi tiết xem [CLEANING_COMPARISON_REPORT.md](./CLEANING_COMPARISON_REPORT.md)):

| Hạng mục | Bản tự làm sạch (`Cleaned_By_Me`) | Tab `2_CLEANED_DATA` gốc |
|---|---|---|
| Chuẩn hóa `Campaign_Type` & `CRM_Stage` | **10** loại & **7** giai đoạn chuẩn (khớp 100% `Campaign_Name`) | Còn sót **25** & **29** biến thể sai chính tả/viết tắt |
| Kiểu ngày `Send_Date` | **500/500** chuẩn `datetime64` | Lẫn **17** ô dạng chuỗi |
| Xử lý `Open_Rate_% > 100%` (12 dòng) | Tính lại theo công thức gốc (max `79.72%`, `0` sai lệch) | Ép cứng `100.0%` gây thổi phồng tỷ lệ mở |
| Lỗi `CTR_%` ẩn | Phát hiện & sửa sạch **8** dòng lệch công thức (max `24.42%`) | Bỏ sót (vẫn còn giá trị vô lý tới `80.21%`) |
| Khôi phục ô trống số liệu | Khôi phục **342/356** ô có cơ sở; giữ `NaN` `7` dòng thiếu kép Revenue | Giữ trống toàn bộ **356** ô (hụt **122.75 tỷ VNĐ** doanh thu thực tế) |

---

## 4. Cấu trúc Thư mục Dự án

```text
02_Email_CRM_Marketing/
├── 02_Email_CRM_Marketing.xlsx                 # Dữ liệu Excel gốc (GUIDE, 1_RAW_DATA, 2_CLEANED_DATA)
├── data/
│   ├── 02_Email_CRM_Marketing_cleaned_by_me.xlsx  # Dữ liệu sạch chuẩn (500 x 44)
│   └── 02_Email_CRM_Marketing_cleaned_by_me.csv   # Bản CSV UTF-8-SIG tương ứng
├── img_dashboard/                              # Ảnh chụp 3 trang Dashboard Power BI
│   ├── executive_revenue.png
│   ├── funnel_segments.png
│   └── optimization_health.png
├── EDA_analyze.ipynb                           # Notebook Audit, EDA, Làm sạch & Kiểm chứng Quality Gate
├── compare_cleaned.ipynb                       # Notebook đối chiếu Cleaned_By_Me vs 2_CLEANED_DATA
├── Email_CRM_Marketing.pbix                    # File Power BI Desktop hoàn chỉnh (mở trực tiếp)
├── Email_CRM_Marketing_Performance_Report.docx # Báo cáo tổng hợp trình bày lãnh đạo (Word)
├── PowerBI_Dashboard_Guide_And_Insights.md     # Hướng dẫn đọc chỉ số, DAX Measures & Insights
├── CLEANING_COMPARISON_REPORT.md               # Báo cáo so sánh chất lượng làm sạch
├── DATA_DICTIONARY.md                          # Từ điển giải thích 44 trường & công thức phễu
└── README.md                                   # Tài liệu giới thiệu dự án
```

---

## 5. Hướng dẫn Sử dụng

- **Xem Dashboard tương tác:** Mở [Email_CRM_Marketing.pbix](./Email_CRM_Marketing.pbix) bằng **Power BI Desktop**.
- **Đọc Báo cáo & Tài liệu nghiệp vụ:**
  - Báo cáo quản trị ngắn gọn: [Email_CRM_Marketing_Performance_Report.docx](./Email_CRM_Marketing_Performance_Report.docx)
  - Giải thích toàn bộ 21 Measures & Insights: [PowerBI_Dashboard_Guide_And_Insights.md](./PowerBI_Dashboard_Guide_And_Insights.md)
  - Từ điển 44 trường dữ liệu & công thức phễu: [DATA_DICTIONARY.md](./DATA_DICTIONARY.md)
- **Chạy lại quy trình phân tích Python:**
  ```bash
  pip install pandas openpyxl numpy matplotlib seaborn
  ```
  Sau đó chạy lần lượt [EDA_analyze.ipynb](./EDA_analyze.ipynb) và [compare_cleaned.ipynb](./compare_cleaned.ipynb).

---

## 6. Công nghệ Sử dụng

- **Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`
- **Business Intelligence:** Power BI Desktop (Power Query M, Weighted DAX Measures, Interactive Slicers)
