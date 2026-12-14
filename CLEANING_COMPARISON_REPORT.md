# Báo cáo So sánh Chất lượng Làm sạch: `cleaned_by_me` vs `2_CLEANED_DATA`

## 1. Tổng quan Đối chiếu

- **Bản của bạn (`Cleaned_By_Me`):** [data/02_Email_CRM_Marketing_cleaned_by_me.xlsx](./data/02_Email_CRM_Marketing_cleaned_by_me.xlsx) (sheet `CLEANED_BY_ME`)
- **Bản gốc tham chiếu (`2_CLEANED_DATA`):** Tab `2_CLEANED_DATA` trong [02_Email_CRM_Marketing.xlsx](./02_Email_CRM_Marketing.xlsx)
- **Notebook kiểm chứng chi tiết:** [compare_cleaned.ipynb](./compare_cleaned.ipynb)
- **Phạm vi khớp hoàn toàn:** Cả hai bảng đều có kích thước **`500 × 44`**, khớp 100% danh sách 44 cột và thứ tự khóa chính `Email_ID`. Tổng cộng có **31/44 cột giống hệt nhau từng ô**, và **13/44 cột có sự khác biệt**.

---

## 2. Những điểm GIỐNG NHAU

1. **Xử lý trùng lặp:** Cùng xóa đúng **5 dòng trùng lặp hoàn toàn** (`505 → 500` dòng), giữ nguyên `Email_ID` duy nhất.
2. **Làm sạch khoảng trắng cột `Brand`:** Cùng xử lý dứt điểm lỗi khoảng trắng thừa, đưa `Brand` về đúng **10 thương hiệu** chuẩn.
3. **Chuẩn hóa cột `Status`:** Cùng quy về đúng **7 trạng thái** thống nhất (`Completed`, `Draft`, `On Hold`, `Paused`, `Pending`, `Scheduled`, `Sent`).
4. **Sửa lỗi giá trị âm ở `Bounce_Rate_%`:** Cùng khử sạch **7 chiến dịch bị âm** ở bản thô, đưa giá trị khớp với công thức `(Hard_Bounces + Soft_Bounces) / Emails_Sent * 100` (trung bình cùng đạt `2.60%`).
5. **Tư duy giữ Outlier kinh doanh:** Cả hai bản đều **không xóa nhầm** các chiến dịch có doanh thu cao thật (như nhóm Birthday/Anniversary hay tệp lớn).

---

## 3. Những điểm KHÁC BIỆT chính (13 cột khác nhau)

| Tiêu chí | `Cleaned_By_Me` (Bản của bạn) | `2_CLEANED_DATA` (Bản gốc) | Đánh giá chuyên môn |
|---|---|---|---|
| **`Campaign_Type`** | Quy về **10 loại chuẩn**, khớp 100% với tiền tố trong `Campaign_Name`. | Vẫn còn **25 biến thể** (sót lỗi chính tả `Promotonal`, `Newletter`, `Welcome Serie` và viết tắt `Trans`, `Drip`, `Promo` → lệch `191` dòng). | **Bản của bạn tốt hơn hẳn:** Bản gốc chỉ mới viết hoa chữ cái đầu chứ chưa gom nhóm đồng nghĩa. |
| **`CRM_Stage`** | Quy về **7 giai đoạn chuẩn** (`Lead`, `MQL`, `SQL`, `Opportunity`, `Customer`, `At-Risk`, `Churned`). | Vẫn còn nguyên **29 biến thể** (lẫn `LEAD`/`lead`/`Leads`, `Opp`/`Opportunity`, `Atrisk`/`At Risk` → lệch `391` dòng). | **Bản của bạn tốt hơn hẳn:** Bản gốc chưa làm sạch cột `CRM_Stage`. |
| **`Send_Date`** | **500/500** chuẩn `Timestamp` (`datetime64[ns]`). | Lẫn **483 `datetime` + 17 chuỗi `str`** chưa ép kiểu. | **Bản của bạn tốt hơn:** Tránh lỗi khi chạy time-series, resample theo tháng/quý. |
| **`Open_Rate_% > 100%`** | **Tính lại từ công thức gốc** `Emails_Opened / Emails_Delivered * 100` (`0` dòng sai công thức, max `79.72%`). | **Cap cứng thành `100.0%`** trên cả **12 dòng** (trong đó 11 dòng đã có `Emails_Delivered` bị lệch nặng công thức, VD: thực tế `16.20%` bị ép thành `100%`). | **Bản của bạn chính xác hơn:** Cap `100%` làm thổi phồng `Open_Rate_%` giả tạo. |
| **`CTR_%` sai lệch ẩn** | Phát hiện & tính lại toàn bộ bằng `Clicks / Emails_Delivered * 100` (`0` dòng lệch, max `24.42%`). | **Bỏ sót 8 dòng sai công thức** (còn giá trị vô lý như `80.21%`, `76.29%`, `59.26%` dù thực tế chỉ `2–13%`). | **Bản của bạn kỹ hơn:** Kiểm tra chéo công thức giúp bắt được lỗi không lộ ra ở `> 100%`. |
| **Ô trống các cột số (10 cột)** | Khôi phục **`342 / 356` ô** bằng công thức & tỷ lệ ổn định (`Unique_Opens / Emails_Opened`), chỉ giữ **`14` ô** (7 dòng thiếu kép `Revenue`). | **Giữ nguyên toàn bộ `356` ô trống** (không suy ngược `Emails_Delivered`, `Delivery_Rate_%`, `CTOR_%`, `Revenue_VND`...). | **Bản của bạn tối ưu hơn:** Tận dụng tối đa thông tin sẵn có nhưng vẫn không bịa số tài chính. |
| **`Winning_Variant` (`AB_Test = No`)** | Điền tường minh chuỗi **`"N/A"`** (`325` dòng). | Để trống **`NaN`** (`325` dòng). | **Bản của bạn rõ nghĩa hơn:** Tách biệt "không áp dụng A/B test" khỏi "thiếu dữ liệu". |

---

## 4. Tác động lên KPI Kinh doanh (Business Impact)

| Chỉ số tổng hợp | `Cleaned_By_Me` | `2_CLEANED_DATA` | Ý nghĩa tác động |
|---|---:|---:|---|
| Số chiến dịch có `Revenue_VND` | **493 / 500** | 453 / 500 | Khôi phục được **40 chiến dịch** bị mất số doanh thu dù đã có `Revenue_per_Email_VND`. |
| Tổng `Revenue_VND` | **1,300.49 tỷ VNĐ** | 1,177.74 tỷ VNĐ | Tránh báo cáo thiếu **122.75 tỷ VNĐ** doanh thu thực tế của doanh nghiệp. |
| `Open_Rate_%` trung bình / Max | **42.38%** / **79.72%** | 43.79% / 100.00% | Loại bỏ nhiễu thổi phồng do cap cứng `100%`. |
| `CTR_%` trung bình / Max | **8.64%** / **24.42%** | 9.35% / 80.21% | Loại bỏ nhiễu thổi phồng từ 8 chiến dịch bị sai công thức `CTR_%`. |

---

## 5. Kết luận & Khuyến nghị của Data Analyst

- **Kết luận:** Bản **`Cleaned_By_Me` vượt trội hơn hẳn tab `2_CLEANED_DATA` gốc** về cả độ sạch danh mục (`Campaign_Type`, `CRM_Stage`), chuẩn hóa kiểu ngày (`Send_Date`), độ chính xác toán học của KPI (`Open_Rate_%`, `CTR_%`) lẫn khả năng khôi phục dữ liệu thiếu có cơ sở (`+122.75 tỷ VNĐ` doanh thu).
- **Khuyến nghị:** Sử dụng [data/02_Email_CRM_Marketing_cleaned_by_me.xlsx](./data/02_Email_CRM_Marketing_cleaned_by_me.xlsx) làm nguồn dữ liệu chuẩn cho 3 bước phân tích tiếp theo (**Descriptive → Diagnostic → Predictive**); lưu ý giữ ghi chú rằng còn **7 chiến dịch thiếu dữ liệu doanh thu** khi tính tổng doanh thu toàn công ty.
