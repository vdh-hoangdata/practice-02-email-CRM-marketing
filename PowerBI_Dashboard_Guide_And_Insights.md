# Hướng dẫn Đọc Chỉ số & Phân tích Insight trên Dashboard Power BI (`Email_CRM_Marketing.pbix`)

**Nguồn dữ liệu:** [data/02_Email_CRM_Marketing_cleaned_by_me.xlsx](./data/02_Email_CRM_Marketing_cleaned_by_me.xlsx) (`500` chiến dịch, `493` chiến dịch có doanh thu, giai đoạn `2023-01` – `2025-12`)  
**File Power BI:** [Email_CRM_Marketing.pbix](./Email_CRM_Marketing.pbix)  
**Kiến trúc 3 trang (Email & CRM Growth):** **01 · Executive & Revenue** → **02 · CRM Funnel & Segments** → **03 · Optimization & List Health**

---

## 1. Cách mở Dashboard trong Power BI Desktop

Mở trực tiếp file [Email_CRM_Marketing.pbix](./Email_CRM_Marketing.pbix) bằng **Power BI Desktop** — dữ liệu sạch và toàn bộ DAX Measures đã được đóng gói sẵn bên trong file để bạn xem và lọc tương tác ngay.

---

## 2. Giải mã đơn vị viết tắt trong Power BI (`K`, `M`, `bn`, `T`)

Power BI rút gọn số lớn theo chuẩn tiếng Anh quốc tế (*Auto Display Units*):

| Ký hiệu | Nghĩa tiếng Việt | Quy đổi | Ví dụ thực tế trên dashboard này |
|---|---|---:|---|
| **`K`** | Nghìn | $10^3$ | `11.07K` = `11,074 VNĐ` (`Weighted Rev per Email`); `507.96K` = `507,963` lượt chuyển đổi |
| **`M`** | Triệu | $10^6$ | `118.78M` = `118.78 triệu` email gửi thành công; `2.60M` = `2,600,956 VNĐ` (`Weighted AOV`) |
| **`bn`** | Tỷ | $10^9$ | Dùng khi xem theo từng chiến dịch/tháng (VD: tháng 05/2023 đạt `97.03bn` = `97.03 tỷ VNĐ`) |
| **`T`** | Nghìn tỷ | $10^{12}$ | `1.30T` = **`1,300.49 tỷ VNĐ`** (`Total Revenue` toàn giai đoạn 2023–2025) |

---

## 3. Giải thích toàn bộ 21 Measures (`_Measures`)

> **Nguyên tắc tính toán:** Toàn bộ các tỷ lệ và đơn giá đều dùng công thức **Weighted (`DIVIDE(SUM(...), SUM(...))`)** thay vì lấy trung bình cộng từng dòng (`AVERAGE`), giúp phản ánh đúng quy mô gửi thực tế. Riêng `Weighted Rev per Email` và `Weighted AOV` lọc trên tập `NOT(ISBLANK(Revenue_VND))` (`493/500` chiến dịch) để **7 chiến dịch thiếu kép doanh thu** không kéo tụt mẫu số một cách sai lệch.

### 3.1. Nhóm Quy mô & Giá trị (Volume & Revenue)

| Measure | Giá trị toàn bộ | Ý nghĩa & Công thức |
|---|---:|---|
| `Total Campaigns` | `500` | Số chiến dịch duy nhất (`DISTINCTCOUNT(Email_ID)`). |
| `Total List Size` | `126,077,382` | Tổng quy mô danh sách mục tiêu ban đầu. |
| `Total Emails Sent` | `122,898,634` | Tổng số email hệ thống thực gửi. |
| `Total Emails Delivered` | `118,777,697` | Tổng số email đến hộp thư người nhận thành công. |
| `Total Emails Opened` | `51,018,423` | Tổng số lượt mở email (tính cả mở nhiều lần). |
| `Total Unique Opens` | `43,389,333` | Tổng số người nhận duy nhất đã mở email. |
| `Total Clicks` | `10,409,592` | Tổng số lượt nhấp vào CTA/liên kết trong email. |
| `Total Conversions` | `507,963` | Tổng số lượt chuyển đổi hoàn tất. |
| `Total Revenue` | `1,300.49 tỷ VNĐ` | Tổng doanh thu ghi nhận trên `493` chiến dịch có số liệu. |
| `Weighted Rev per Email` | `11,074 VNĐ` | `SUM(Revenue) / SUM(Emails_Delivered)` trên tập có doanh thu — hiệu quả tạo tiền bình quân trên 1 email gửi thành công. |
| `Median Rev per Email` | `3,245 VNĐ` | Trung vị doanh thu/email (50% chiến dịch thu `<= 3,245đ/email`). Đặt cạnh `Weighted Rev per Email` để thấy độ lệch phải mạnh. |
| `Weighted AOV` | `2,600,956 VNĐ` | `SUM(Revenue) / SUM(Conversions)` trên tập có doanh thu — giá trị bình quân mỗi đơn chuyển đổi. |

### 3.2. Nhóm Hiệu quả Phễu, Sức khỏe Danh sách & Thử nghiệm

| Measure | Giá trị toàn bộ | Công thức & Ngưỡng chuẩn ngành |
|---|---:|---|
| `Weighted Delivery Rate %` | `96.65%` | `Emails_Delivered / Emails_Sent` (tốt `> 95%`). |
| `Weighted Open Rate %` | `42.95%` | `Emails_Opened / Emails_Delivered` — đánh giá độ hấp dẫn tiêu đề & thời điểm gửi. |
| `Weighted CTR %` | `8.76%` | `Clicks / Emails_Delivered` — hiệu quả tổng thể từ lúc nhận tới lúc bấm. |
| `Weighted CTOR %` | `20.40%` | `Clicks / Emails_Opened` — chất lượng nội dung & CTA bên trong email. |
| `Weighted Conv Rate %` | `4.88%` | `Conversions / Clicks` — tỷ lệ chốt đơn sau khi người dùng đã bấm link. |
| `Weighted Bounce Rate %` | `2.55%` | `(Hard_Bounces + Soft_Bounces) / Emails_Sent` *(cảnh báo: cao hơn ngưỡng an toàn `< 2%`)*. |
| `Weighted Unsub Rate %` | `0.448%` | `Unsubscribes / Emails_Delivered` (tiệm cận ngưỡng cảnh báo `0.5%`). |
| `Weighted Spam Rate %` | `0.041%` | `Spam_Complaints / Emails_Delivered` (an toàn, dưới ngưỡng `0.1%`). |
| `AB Test Adoption %` | `35.0%` | Tỷ lệ chiến dịch có chạy thử nghiệm phân tách A/B (`175 / 500` chiến dịch). |

---

## 4. Phân tích từng trang & Insight kinh doanh rút ra

### Trang 1: `01 · Executive & Revenue` *(Tổng quan & Mùa vụ)*
*Câu hỏi cốt lõi:* Doanh thu Email CRM đến từ đâu, xu hướng 2023–2025 và mùa vụ biến động thế nào?

1. **Quy luật tập trung doanh thu cực mạnh (`80/20`):**
   - Chỉ riêng **2 loại chiến dịch tự động theo vòng đời** là **`Birthday/Anniversary`** (`587.82 tỷ`, `44,639đ/email`) và **`Abandoned Cart`** (`274.43 tỷ`, `27,151đ/email`) tuy chỉ chiếm **`18.8%` số lượng chiến dịch (`94/500`)** nhưng mang về **`66.3%` tổng doanh thu toàn hệ thống (`862.25 tỷ VNĐ`)**.
   - Ngược lại, `Promotional` (`36.16 tỷ`), `Win-back` (`10.54 tỷ`), `Newsletter` (`7.97 tỷ`) và `Re-engagement` (`5.19 tỷ`) có doanh thu rất thấp dù gửi đều đặn.
2. **Khoảng cách `Weighted Rev/Email (11,074đ)` gấp 3.4 lần `Median Rev/Email (3,245đ)`:**
   - Khẳng định phần lớn doanh thu được kéo lên bởi nhóm chiến dịch giá trị cao (`Birthday/Anniversary`, `Abandoned Cart`, `Post-Purchase`), không phải do toàn bộ các chiến dịch đều bán tốt như nhau.
3. **Xu hướng theo năm & Tính mùa vụ rõ rệt:**
   - Doanh thu theo năm: `2023` đạt `446.70 tỷ` → giảm nhẹ năm `2024` xuống `351.81 tỷ` → **bứt phá mạnh năm `2025` lên `501.99 tỷ`** (`+42.7%` so với 2024).
   - **Mùa cao điểm:** Tháng **5** (`188.19 tỷ`), tháng **6** (`157.75 tỷ`), tháng **11** (`157.34 tỷ`) và tháng **7** (`152.77 tỷ`, `OR` đạt đỉnh `49.28%`).
   - **Vùng trũng cuối năm:** Tháng **12** rơi xuống đáy cả về doanh thu (`31.90 tỷ`), tỷ lệ mở (`34.39%`) lẫn `CTR` (`6.00%`) — cần kiểm tra lại tình trạng quá tải hộp thư cuối năm hoặc thiếu kịch bản automation tháng 12.
4. **Phân hóa theo Thương hiệu (`Brand`):**
   - **`EduPrime`** dẫn đầu áp đảo (`198.44 tỷ`, `16,369đ/email`, `OR 48.05%`), bỏ xa nhóm giữa (`HealthPlus 144.19 tỷ`, `FoodieApp 140.96 tỷ`, `TravelEase 140.44 tỷ`) và gấp **>3 lần** thương hiệu đứng cuối là **`MotorVN`** (`62.42 tỷ`, `5,554đ/email`).

---

### Trang 2: `02 · CRM Funnel & Segments` *(Phễu & Chuyển đổi Phân khúc)*
*Câu hỏi cốt lõi:* Khách hàng ở giai đoạn CRM và phân khúc nào chuyển đổi tốt nhất? Chiến dịch nào đang lãng phí lưu lượng?

1. **Bức tranh phễu tổng thể:**
   - `96.65%` đến hộp thư → `42.95%` mở (`OR`) → `8.76%` nhấp (`CTR`) / `20.40%` nhấp trên lượt mở (`CTOR`) → **`4.88%` chuyển đổi trên lượt nhấp (`Conv Rate`)**.
2. **Hiệu suất theo Vòng đời CRM (`CRM_Stage`, xếp theo thứ tự `Lead → Churned`):**
   - **`Customer`** đạt hiệu quả trên từng email cao nhất (`12,999đ/email`, `197.83 tỷ`), ngay sau là **`MQL`** (`237.10 tỷ`, `12,421đ/email`, `Conv 5.64%`) và **`Lead`** (`202.24 tỷ`, `Conv 5.84%`).
   - Ngược lại, **`Opportunity`** có doanh thu và hiệu quả thấp nhất hệ thống (`129.96 tỷ`, `8,163đ/email`) dù `CTOR` khá tốt (`21.25%`) — cho thấy nội dung chốt sale ở giai đoạn `Opportunity` chưa đủ lực đẩy ra đơn.
3. **Phân khúc mục tiêu (`Target_Segment`):**
   - Nhóm dẫn đầu: **`VIP Customers`** (`218.24 tỷ`, `16,662đ/email`), **`High-Value`** (`197.08 tỷ`, `15,048đ/email`, `Conv 6.20%` cao nhất), và **`All Subscribers`** (`165.43 tỷ`).
   - Nhóm yếu nhất: **`One-Time Buyers`** chỉ đạt `66.17 tỷ` (`6,664đ/email`, `Conv 3.04%`, `Unsub 0.599%` cao nhất) — cần kịch bản nuôi dưỡng sau mua lần đầu tốt hơn thay vì gửi đại trà.
4. **3 cụm chiến lược trên biểu đồ Scatter (`CTR % vs Conv Rate % by Campaign Type`):**
   - **Ngôi sao (góc trên bên phải):** `Birthday/Anniversary` (`CTR 16.83%`, `Conv 10.02%`) và `Abandoned Cart` (`CTR 13.98%`, `Conv 7.21%`).
   - **Cơ hội Upsell bị bỏ ngỏ (CTR cao, Conv thấp):** **`Transactional`** đạt `OR 67.92%` và `CTR 14.91%` (cao thứ 2 hệ thống!) nhưng `Conv Rate` chỉ **`0.52%`** (`1,889đ/email`) — nên chèn gợi ý sản phẩm liên quan hoặc mã ưu đãi đơn kế tiếp vào email xác nhận giao dịch.
   - **Cụm yếu (góc dưới bên trái):** `Win-back` (`CTR 3.26%`, `Conv 1.14%`), `Newsletter` (`2.77%`, `1.13%`), `Re-engagement` (`2.54%`, `0.75%`).

---

### Trang 3: `03 · Optimization & List Health` *(Tối ưu hóa & Sức khỏe Danh sách)*
*Câu hỏi cốt lõi:* Gửi lúc nào tốt nhất? Cá nhân hóa/Emoji có giúp tăng hiệu quả? Tệp email có rủi ro Deliverability không?

1. **Sức khỏe danh sách cần cảnh báo (`Bounce Rate`):**
   - `Weighted Bounce Rate = 2.55%` — **vượt ngưỡng an toàn `< 2%`**, trong đó có **`77` chiến dịch có `Bounce_Rate_% > 3.5%`**. Đội CRM cần lọc bỏ ngay `Hard_Bounces` định kỳ để bảo vệ uy tín tên miền gửi.
   - `Weighted Unsub Rate = 0.448%`, nhưng nhìn biểu đồ cột ngang theo `Campaign_Type` sẽ thấy điểm nóng nằm ở **`Win-back` (`1.327%`)** và **`Re-engagement` (`1.268%`)** — tỷ lệ hủy đăng ký cao gấp **~11–12 lần** so với `Birthday/Anniversary` (`0.111%`).
   - `Weighted Spam Rate = 0.041%` — vẫn trong vùng an toàn (`< 0.1%`).
2. **Thời điểm vàng gửi Email (`Send_Day` & `Send_Hour`):**
   - **Ngày tốt nhất:** **Thứ 2** có `OR` cao nhất (`47.52%`); **Thứ 3** đạt `CTR` (`9.83%`), `CTOR` (`22.22%`) và `Rev/Email` cao nhất (`16,461đ/email`); **Thứ 4** đạt tổng doanh thu (`237.05 tỷ`) và `Conv Rate` (`5.82%`) cao nhất.
   - **Ngày cần tránh:** **Thứ 7** kém nhất toàn tuần (`OR 38.51%`, `CTR 7.58%`, `Rev/Email 7,923đ`).
   - **Khung giờ mở cao:** `8h` (`OR 47.45%`), `15h` (`OR 46.66%`, `CTR 10.12%`) và `12h` (`OR 45.86%`, `150.28 tỷ`).
3. **Tác động của Cá nhân hóa, Emoji & Thiết bị (khi dùng Slicer kiểm chứng):**
   - `Has_Personalization = Yes`: tăng `Rev/Email` từ `9,612đ` lên `11,756đ` (**`+22.3%`**), `CTOR` tăng từ `19.73%` lên `20.72%`, nhưng `Unsub` cũng nhích từ `0.378%` lên `0.480%`.
   - `Has_Emoji_Subject = Yes`: tăng `Rev/Email` từ `7,050đ` lên `11,507đ` (**`+63.2%`**).
   - `Primary_Device`: **`Mobile`** chiếm **`60.6%` chiến dịch (`303/500`)** và mang về **`66.3%` tổng doanh thu (`862.14 tỷ`, `11,820đ/email`)**, trong khi `Tablet` rất yếu (`4,541đ/email`, `Conv 2.60%`) → mọi template email phải ưu tiên thiết kế **Mobile-first**.
4. **Cảnh báo tư duy DA (Simpson's Paradox ở `Campaign_Manager`):**
   - Nhìn thô trên biểu đồ `Total Revenue by Campaign Manager`, **`Lê Quốc Tuấn`** (`342.73 tỷ`, `15,770đ/email`) và **`Trần Thu Hà`** (`339.82 tỷ`, `13,014đ/email`) bỏ xa **`Hoàng Đức Thắng`** (`194.51 tỷ`, `7,273đ/email`) và **`Nguyễn Minh Anh`** (`187.28 tỷ`, `8,918đ/email`).
   - Tuy nhiên, khi kiểm tra cơ cấu chiến dịch: `Lê Quốc Tuấn` (`22.6%`) và `Trần Thu Hà` (`20.2%`) đang phụ trách tỷ trọng các chiến dịch "gánh team" (`Birthday/Anniversary` + `Abandoned Cart`) cao hơn hẳn `Hoàng Đức Thắng` (`16.5%`) và `Nguyễn Minh Anh` (`16.7%`). Cần lọc cùng 1 `Campaign_Type` trước khi đánh giá KPI cá nhân!

---

## 5. 4 thao tác Slicer nên thử ngay trên Power BI

1. **Lọc `Status` = `Sent` + `Completed` (ở cả 3 trang):** Kiểm tra số liệu thực thi đã hoàn tất (`280` chiến dịch, `668.83 tỷ VNĐ`) so với toàn bộ bảng (`500` chiến dịch, `1,300.49 tỷ VNĐ`, do `Draft`/`Paused`/`Scheduled`/`Pending`/`On Hold` vẫn có số liệu gửi và doanh thu thực tế).
2. **Bấm chọn `Campaign_Type` = `Transactional` ở Trang 2:** Quan sát `Open Rate` (`67.92%`) và `CTR` (`14.91%`) rất cao nhưng `Conv Rate` chỉ `0.52%` để đề xuất giải pháp gắn cross-sell.
3. **Đổi `Device` (`Mobile` vs `Tablet`) ở Trang 3:** Thấy ngay độ sụt giảm của `Open Rate` (`44.06%` → `35.84%`) và `Conv Rate` (`4.98%` → `2.60%`) trên Tablet.
4. **Kiểm tra công bằng `Campaign_Manager` ở Trang 3:** Giữ nguyên Slicer và lọc thêm `Campaign_Type` ở Trang 2/Sync hoặc bỏ chọn `Birthday/Anniversary` + `Abandoned Cart` để so sánh năng lực thực tế của 5 manager trên cùng mặt bằng chiến dịch.
