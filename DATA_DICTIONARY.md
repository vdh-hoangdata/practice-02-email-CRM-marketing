# Từ điển Dữ liệu (Data Dictionary) — Email & CRM Marketing

## 1. Tổng quan Bộ dữ liệu

- **Nguồn dữ liệu:** `02_Email_CRM_Marketing.xlsx`
- **Cấu trúc Workbook (3 tabs):**
  - `📋 GUIDE`: Hướng dẫn sử dụng và khung phân tích 4 bước.
  - `1_RAW_DATA (Preparation)`: Dữ liệu thô (505 dòng, có chứa lỗi dữ liệu có chủ đích để luyện tập làm sạch).
  - `2_CLEANED_DATA`: Dữ liệu đã làm sạch (500 dòng chuẩn, dùng để đối chiếu sau khi hoàn thành bước Preparation).
- **Đơn vị quan sát (Grain):** Mỗi dòng đại diện cho **1 chiến dịch gửi Email** (`Email_ID`), gồm **44 trường dữ liệu**.
- **Khung phân tích 4 bước (theo `📋 GUIDE`):**
  1. **Preparation:** Làm sạch, chuẩn hóa, xử lý thiếu/trùng lặp/ngoại lệ.
  2. **Descriptive:** Thống kê mô tả KPI theo loại chiến dịch và xu hướng theo thời gian.
  3. **Diagnostic:** Chẩn đoán nguyên nhân (thời điểm gửi, cá nhân hóa, emoji, CRM stage, chiến dịch kém hiệu quả).
  4. **Predictive:** Nhận diện tính mùa vụ và dự báo doanh thu email.

---

## 2. Sơ đồ Phễu Email Marketing & Công thức chuẩn trong Dataset

### Luồng phễu dữ liệu

```text
List_Size (Quy mô tệp)
   └─▶ Emails_Sent (Thực gửi)
          ├─▶ Hard_Bounces + Soft_Bounces (Bị trả lại)
          └─▶ Emails_Delivered (Đến hộp thư thành công)
                 ├─▶ Unsubscribes / Spam_Complaints (Sức khỏe danh sách)
                 └─▶ Emails_Opened / Unique_Opens (Lượt mở)
                        └─▶ Clicks (Lượt nhấp CTA)
                               └─▶ Conversions (Chuyển đổi)
                                      └─▶ Revenue_VND (Doanh thu)
```

### Bảng công thức chuẩn (đã đối chiếu khớp với cấu trúc bộ dữ liệu)

| Chỉ số | Công thức tính | Ý nghĩa đo lường |
|---|---|---|
| `Delivery_Rate_%` | `(Emails_Delivered / Emails_Sent) * 100` | Tỷ lệ email đến được máy chủ người nhận |
| `Bounce_Rate_%` | `((Hard_Bounces + Soft_Bounces) / Emails_Sent) * 100` | Tỷ lệ email bị trả lại trên tổng số thực gửi |
| `Open_Rate_%` | `(Emails_Opened / Emails_Delivered) * 100` | Tỷ lệ mở trên tổng số email gửi thành công |
| `CTR_%` | `(Clicks / Emails_Delivered) * 100` | Tỷ lệ nhấp trên tổng số email gửi thành công |
| `CTOR_%` | `(Clicks / Emails_Opened) * 100` | Tỷ lệ nhấp trên tổng số lượt mở (chất lượng nội dung bên trong) |
| `Unsub_Rate_%` | `(Unsubscribes / Emails_Delivered) * 100` | Tỷ lệ hủy đăng ký trên tổng số email gửi thành công |
| `Spam_Rate_%` | `(Spam_Complaints / Emails_Delivered) * 100` | Tỷ lệ báo cáo thư rác trên tổng số email gửi thành công |
| `Conv_Rate_%` | `(Conversions / Clicks) * 100` | Tỷ lệ chuyển đổi trên tổng số lượt nhấp |
| `Revenue_per_Email_VND` | `Revenue_VND / Emails_Delivered` | Doanh thu bình quân mang lại trên mỗi email gửi thành công |

---

## 3. Chi tiết 44 Trường dữ liệu (7 Nhóm nghiệp vụ)

### Nhóm 1: Định danh & Phân loại Chiến dịch (1–8)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 1 | `Email_ID` | `string` (`EML-00001`…) | Khóa chính định danh duy nhất cho mỗi chiến dịch email. | Phát hiện bản ghi trùng lặp (duplicate), truy vết dữ liệu gốc và liên kết với các bảng CRM khác. |
| 2 | `Campaign_Name` | `string` | Tên gọi chiến dịch (thường theo cấu trúc Loại + Thương hiệu + Tháng/Năm). | Hiển thị trực quan trên dashboard/báo cáo cho đội ngũ Marketing và trích xuất thông tin đối chiếu. |
| 3 | `Campaign_Type` | `category` | Loại chiến dịch email (VD: Promotional, Re-engagement, Post-Purchase, Drip Sequence, Birthday/Anniversary…). | So sánh hiệu quả (Open Rate, CTR, Doanh thu) giữa các nhóm chiến lược gửi email để phân bổ nguồn lực. |
| 4 | `Brand` | `category` (20 thương hiệu) | Tên thương hiệu phát hành chiến dịch (VD: EduPrime, FoodieApp, MotorVN, TravelEase, TechNova…). | Đánh giá và so sánh hiệu suất Email Marketing giữa các thương hiệu trong hệ sinh thái. |
| 5 | `Vertical` | `category` (10 ngành hàng) | Lĩnh vực kinh doanh: Beauty, Education, Electronics, F&B, Fashion, Finance, Gaming, Health, Real Estate, Travel. | Thiết lập mức chuẩn (benchmark) KPI theo đặc thù từng ngành hàng. |
| 6 | `CRM_Stage` | `category` | Giai đoạn của tệp khách hàng trong phễu CRM (VD: Lead, MQL, SQL, Customer, At-Risk, Churned…). | Xác định giai đoạn CRM nào tạo ra tỷ lệ chuyển đổi cao nhất và tối ưu kịch bản nuôi dưỡng (lead nurturing). |
| 7 | `Target_Segment` | `category` (10 phân khúc) | Phân khúc đối tượng mục tiêu: All Subscribers, Cart Abandoners, Engaged Readers, High-Value, Inactive 90d, Loyalty Members, New Subscribers, One-Time Buyers, Trial Users, VIP Customers. | Đánh giá hiệu quả nhắm chọn đối tượng (targeting) và tìm phân khúc mang lại ROI cao nhất. |
| 8 | `Campaign_Manager` | `category` (5 nhân sự) | Nhân sự phụ trách lập kế hoạch và vận hành chiến dịch. | Theo dõi hiệu suất vận hành theo người phụ trách và nhân rộng phương pháp làm tốt (best practices) trong team. |

### Nhóm 2: Thời gian Gửi (9–13)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 9 | `Send_Date` | `datetime` / `date` | Ngày chiến dịch được gửi đi. | Phân tích xu hướng chuỗi thời gian (time-series 2023–2025), tính trung bình trượt (Moving Average) và dự báo. |
| 10 | `Send_Day` | `category` (Monday–Sunday) | Thứ trong tuần của ngày gửi. | Tìm "ngày vàng" trong tuần có Open Rate và CTR cao nhất để lên lịch gửi chuẩn. |
| 11 | `Send_Hour` | `int` (7–20) | Khung giờ gửi trong ngày (hệ 24 giờ). | Tối ưu thời điểm gửi (Send Time Optimization) theo thói quen kiểm tra hộp thư của khách hàng. |
| 12 | `Month` | `int` (1–12) | Tháng gửi chiến dịch. | Phát hiện tính mùa vụ (seasonality) của doanh thu và mức độ tương tác trong năm. |
| 13 | `Quarter` | `category` (Q1–Q4) | Quý tài chính tương ứng với ngày gửi. | Tổng hợp báo cáo quản trị định kỳ theo quý (QBR) cho ban lãnh đạo. |

### Nhóm 3: Nội dung Tiêu đề & Thử nghiệm A/B (14–19)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 14 | `Subject_Line` | `string` | Dòng tiêu đề email hiển thị trong hộp thư người nhận. | Phân tích văn bản/từ khóa (text analysis) để tìm mẫu câu kêu gọi hành động thu hút lượt mở cao. |
| 15 | `Subject_Length` | `int` (17–37) | Độ dài của dòng tiêu đề tính theo số ký tự. | Kiểm định xem tiêu đề ngắn gọn hay chi tiết giúp tối ưu Open Rate, đặc biệt khi hiển thị trên màn hình điện thoại. |
| 16 | `Has_Personalization` | `category` (Yes/No) | Cho biết email có sử dụng cá nhân hóa (tên khách hàng, nội dung/ưu đãi theo hành vi) hay không. | Đo lường mức cải thiện của cá nhân hóa lên Open Rate, CTR và chuyển đổi so với gửi đại trà. |
| 17 | `Has_Emoji_Subject` | `category` (Yes/No) | Cho biết dòng tiêu đề có chứa biểu tượng cảm xúc (emoji) hay không. | Kiểm chứng tác động của emoji trong việc tăng độ nổi bật tại hộp thư đến và cải thiện tương tác. |
| 18 | `AB_Test` | `category` (Yes/No) | Cho biết chiến dịch có chạy thử nghiệm phân tách A/B hay không. | So sánh hiệu quả giữa nhóm chiến dịch có thử nghiệm tối ưu hóa và nhóm gửi một phiên bản cố định. |
| 19 | `Winning_Variant` | `category` (A / B / N/A) | Phiên bản thắng cuộc trong thử nghiệm A/B (`N/A` nếu `AB_Test = No`). | Theo dõi tần suất thắng của biến thể thử nghiệm (B) so với bản đối chứng (A) để cải tiến quy trình sáng tạo nội dung. |

### Nhóm 4: Kỹ thuật Gửi, Thiết bị & Trạng thái (20–23)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 20 | `Automation_Trigger` | `category` (9 loại) | Cơ chế kích hoạt gửi: Behavioural, Birthday, Cart Abandon, Manual, Milestone, Post-Purchase, Re-engage, Seasonal, Welcome Series. | Chứng minh giá trị của Email Automation (theo hành vi/sự kiện) so với gửi thủ công (`Manual`). |
| 21 | `Primary_Device` | `category` (Mobile, Desktop, Tablet) | Loại thiết bị mở email chiếm tỷ trọng chính trong chiến dịch. | Định hướng thiết kế giao diện (Mobile-first responsive), kích thước chữ và vị trí đặt nút CTA. |
| 22 | `Top_Email_Client` | `category` (6 nhóm) | Trình duyệt/ứng dụng đọc email phổ biến nhất: Apple Mail, Gmail, Outlook, Samsung Mail, Yahoo Mail, Others. | Hỗ trợ team kỹ thuật kiểm thử hiển thị HTML (HTML rendering) và lưu ý sai lệch Open Rate do cơ chế bảo mật Apple Mail (MPP). |
| 23 | `Status` | `category` | Trạng thái thực thi chiến dịch (VD: Sent, Paused, On Hold, Scheduled…). | Lọc chính xác các chiến dịch đã hoàn tất gửi (`Sent`) khi tính toán KPI và doanh thu thực tế. |

### Nhóm 5: Quy mô & Khả năng Phân phối — Deliverability (24–30)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 24 | `List_Size` | `int` | Tổng số liên hệ nằm trong danh sách mục tiêu ban đầu trước khi lọc. | Đo lường quy mô tệp khách hàng tiềm năng của chiến dịch. |
| 25 | `Emails_Sent` | `int` | Số lượng email thực tế hệ thống đẩy đi (thường `<= List_Size` sau khi loại danh sách chặn/hủy đăng ký). | Là mẫu số chuẩn để tính `Delivery_Rate_%` và `Bounce_Rate_%`. |
| 26 | `Emails_Delivered` | `int` | Số lượng email được máy chủ người nhận chấp nhận (không bị bounce). | Là mẫu số cốt lõi để tính phần lớn tỷ lệ tương tác (`Open_Rate_%`, `CTR_%`, `Unsub_Rate_%`, `Spam_Rate_%`) và `Revenue_per_Email_VND`. |
| 27 | `Delivery_Rate_%` | `float` (%) | Tỷ lệ gửi thành công (`Emails_Delivered / Emails_Sent * 100`). | Đánh giá độ sạch của tệp dữ liệu và uy tín tên miền gửi (sender reputation); ngưỡng tốt thường > 95%. |
| 28 | `Hard_Bounces` | `int` | Số email trả về vĩnh viễn (sai địa chỉ, email không còn tồn tại, domain chết). | Tín hiệu để đội CRM loại bỏ ngay lập tức các địa chỉ hỏng nhằm bảo vệ uy tín IP/Domain gửi. |
| 29 | `Soft_Bounces` | `int` | Số email trả về tạm thời (hộp thư đầy, máy chủ đích bận tạm thời, dung lượng thư lớn). | Theo dõi nếu lặp lại qua nhiều chiến dịch liên tiếp để đưa vào danh sách tạm ngưng gửi. |
| 30 | `Bounce_Rate_%` | `float` (%) | Tỷ lệ email bị trả lại trên tổng gửi (`(Hard_Bounces + Soft_Bounces) / Emails_Sent * 100`). | Cảnh báo sớm tình trạng lão hóa danh sách email (list decay); ngưỡng an toàn thường < 2%. |

### Nhóm 6: Mức độ Tương tác & Tín hiệu Rủi ro — Engagement & List Health (31–40)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 31 | `Emails_Opened` | `int` | Tổng số lượt mở email được ghi nhận (bao gồm 1 người mở nhiều lần). | Đánh giá sức hút ban đầu của tiêu đề (`Subject_Line`), tên người gửi và thời điểm gửi. |
| 32 | `Open_Rate_%` | `float` (%) | Tỷ lệ mở email (`Emails_Opened / Emails_Delivered * 100`). | KPI trọng tâm đo lường mức độ quan tâm ở tầng đầu phễu tương tác. |
| 33 | `Unique_Opens` | `int` | Số người nhận duy nhất đã mở email (mỗi người chỉ tính 1 lần). | Phản ánh chính xác độ phủ tiếp cận thực tế so với tổng lượt mở (`Emails_Opened`). |
| 34 | `Clicks` | `int` | Tổng số lượt nhấp chuột vào liên kết hoặc nút CTA bên trong email. | Đo lường mức độ quan tâm sâu và khả năng dẫn lưu lượng truy cập (traffic) về trang đích. |
| 35 | `CTR_%` | `float` (%) | Click-Through Rate (`Clicks / Emails_Delivered * 100`). | Đánh giá hiệu quả tổng thể từ khâu tiếp nhận email đến hành động nhấp chuột. |
| 36 | `CTOR_%` | `float` (%) | Click-to-Open Rate (`Clicks / Emails_Opened * 100`). | Tách bạch và đánh giá riêng chất lượng **nội dung, ưu đãi và thiết kế bên trong email** sau khi người dùng đã mở thư. |
| 37 | `Unsubscribes` | `int` | Số người dùng chọn hủy đăng ký nhận email từ chiến dịch. | Đo lường mức độ không hài lòng hoặc tần suất gửi quá dày đối với từng phân khúc. |
| 38 | `Unsub_Rate_%` | `float` (%) | Tỷ lệ hủy đăng ký (`Unsubscribes / Emails_Delivered * 100`). | Chỉ số kiểm soát sức khỏe tệp khách hàng và độ phù hợp thông điệp (ngưỡng tốt thường < 0.5%). |
| 39 | `Spam_Complaints` | `int` | Số người dùng đánh dấu email là thư rác (Spam). | Tín hiệu cảnh báo rủi ro nghiêm trọng nhất ảnh hưởng đến khả năng vào Inbox của các chiến dịch sau. |
| 40 | `Spam_Rate_%` | `float` (%) | Tỷ lệ báo cáo thư rác (`Spam_Complaints / Emails_Delivered * 100`). | Kiểm soát tuân thủ tiêu chuẩn của nhà cung cấp email (Google/Yahoo khuyến nghị < 0.1%, tuyệt đối không vượt 0.3%). |

### Nhóm 7: Chuyển đổi & Doanh thu — Business Impact (41–44)

| # | Tên trường | Kiểu dữ liệu chuẩn | Ý nghĩa | Mục đích phân tích & Ứng dụng doanh nghiệp |
|---|---|---|---|---|
| 41 | `Conversions` | `int` | Số lượt chuyển đổi mục tiêu hoàn tất (đặt hàng, đăng ký gói, điền form…). | Kết nối trực tiếp hoạt động Email Marketing với kết quả đầu ra của kinh doanh. |
| 42 | `Conv_Rate_%` | `float` (%) | Tỷ lệ chuyển đổi trên lượt nhấp (`Conversions / Clicks * 100`). | Đánh giá mức độ đồng bộ giữa thông điệp email và trải nghiệm trang đích (Landing Page), giá cả, ưu đãi. |
| 43 | `Revenue_VND` | `float` / `int` | Tổng doanh thu ghi nhận từ chiến dịch (đơn vị: VNĐ). | Thước đo tác động tài chính trực tiếp phục vụ báo cáo hiệu quả đầu tư (ROI) cho lãnh đạo. |
| 44 | `Revenue_per_Email_VND` | `float` / `int` | Doanh thu bình quân trên mỗi email gửi thành công (`Revenue_VND / Emails_Delivered`). | Chuẩn hóa hiệu quả tạo tiền để so sánh công bằng giữa chiến dịch gửi tệp nhỏ (VIP) và tệp lớn (All Subscribers). |

---

## 4. Checklist Quy tắc Nghiệp vụ cho Bước Làm sạch (Data Quality Rules)

Khi thực hiện **Bước 1: Preparation** trên `1_RAW_DATA (Preparation)`, hãy kiểm tra theo 6 nhóm quy tắc sau:

1. **Tính duy nhất của Khóa chính (Uniqueness):**
   - Kiểm tra cả trùng lặp toàn bộ dòng (`duplicated()`) và trùng lặp theo `Email_ID`. Mỗi `Email_ID` hợp lệ chỉ được xuất hiện đúng 1 lần.
2. **Tính thống nhất Danh mục (Categorical Consistency):**
   - Chuẩn hóa chữ hoa/thường, khoảng trắng thừa, dấu gạch nối và từ viết tắt ở các cột phân loại dễ nhiễu như `Campaign_Type`, `CRM_Stage`, `Status` (cùng 1 ý nghĩa nhưng viết nhiều kiểu khác nhau).
3. **Miền giá trị hợp lệ (Domain & Range Validity):**
   - Toàn bộ các cột tỷ lệ (`_%`) phải nằm trong khoảng hợp lý `[0, 100]` (không âm, không vượt quá 100%).
   - Toàn bộ các cột số đếm (`List_Size`, `Emails_Sent`, `Emails_Delivered`, `Hard_Bounces`, `Soft_Bounces`, `Emails_Opened`, `Unique_Opens`, `Clicks`, `Unsubscribes`, `Spam_Complaints`, `Conversions`) và doanh thu (`Revenue_VND`, `Revenue_per_Email_VND`) phải `>= 0`.
4. **Tính nhất quán Thời gian (Temporal Consistency):**
   - Cột `Send_Date` phải được parse về đúng chuẩn `datetime` thống nhất (tránh lẫn định dạng chuỗi hoặc định dạng ngày tháng sai).
   - Đối chiếu `Send_Date` khớp với `Send_Day`, `Month`, `Quarter`.
5. **Tính nhất quán Logic Phễu & Thử nghiệm A/B (Cross-field Logic):**
   - Quy mô phễu gửi: `List_Size >= Emails_Sent >= Emails_Delivered`.
   - Quan hệ A/B test: Khi `AB_Test == "No"`, giá trị hợp lệ của `Winning_Variant` phải là không áp dụng (`N/A` hoặc `NaN` tùy quy ước chuẩn hóa); khi `AB_Test == "Yes"`, `Winning_Variant` chỉ nhận `"A"` hoặc `"B"`.
6. **Kiểm tra chéo & Khôi phục Giá trị thiếu bằng Công thức (Deterministic Imputation):**
   - Trước khi điền giá trị thiếu (missing values) bằng trung bình/trung vị, luôn kiểm tra xem cột bị thiếu có thể **tính lại chính xác từ các cột khác** hay không (dựa vào bảng công thức ở Mục 2, ví dụ: `Delivery_Rate_%`, `CTOR_%`, `CTR_%`, `Open_Rate_%`, `Revenue_per_Email_VND`, hoặc suy ngược số lượng từ tỷ lệ).
