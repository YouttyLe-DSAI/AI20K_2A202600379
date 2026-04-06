# Lab 2 — AI Opportunity Discovery Sprint (v2)
# Giới thiệu bản thân
Nhân viên Vận hành Kho (Warehouse Operations) tại một công ty Logistics phục vụ e-commerce (~200 nhân sự). Mỗi ngày tôi phải:
- Kiểm soát tiến độ nhập - xuất hàng hóa tại kho trung tâm.
- Xử lý các ca hàng hoàn/hàng lỗi (Return/Defect) từ tài xế giao hàng.
- Theo dõi và báo cáo KPI xử lý đơn hàng cho Quản lý kho.

Ngoài ra, tôi còn phải đối soát vận đơn, check camera băng chuyền và xử lý khiếu nại đền bù. Bài toán tôi mang vào lab hôm nay đến từ chính công việc vận hành kho hàng ngày.

---

# Phase 1 — SCAN: Tìm kiếm cơ hội

Dùng **4 Lenses** để quét. Ghi mọi thứ, không filter.

| #  | Lens               | Bài toán (Logistics) |
|----|--------------------|----------------------|
| 1  | Tốn thời gian      | Nhân viên kho nhận hàng hoàn/hàng trả về, phải tự chụp ảnh, gõ mô tả tình trạng hư hỏng (móp, rách bao bì, ướt) vào form mất 10-15 phút/đơn. |
| 2  | AI có thể tốt hơn  | Camera băng chuyền hiện chỉ ghi hình thụ động, cần có người xem lại. Nếu AI tự động phát hiện kiện hàng bị rách/móp và báo còi ngay thì không phải chờ đến khâu cuối mới phát hiện. |
| 3  | Lặp lại            | Điều phối viên (Dispatcher) mỗi sáng phải copy-paste lộ trình giao hàng từ hệ thống ERP sang tin nhắn Zalo cho từng tài xế, lặp lại hơn 50 lần/ngày. |
| 4  | Tốn thời gian      | Kế toán vận tải mỗi cuối tuần đối soát hàng trăm hóa đơn đổ xăng và vé trạm thu phí do tài xế chụp gửi lên Zalo nhóm, mất nửa ngày gõ tay vào Excel. |
| 5  | Lặp lại            | Nhân viên CSKH phải trả lời lặp đi lặp lại một mẫu câu "Đơn hàng của anh/chị đang ở bưu cục X, dự kiến giao trong ngày Y" mỗi khi khách nhắn tin hỏi mã vận đơn. |
| 6  | Tốn thời gian      | Khi có khiếu nại mất hàng, nhân viên an ninh phải tua lại thủ công 4-5 tiếng video từ camera kho để tìm đúng khoảnh khắc kiện hàng đó đi qua, rất tốn thời gian. |

# Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards

Chọn top 3 từ list để đi sâu:
- **#1 — Xử lý Hàng Hoàn/Hàng Lỗi**
- **#4 — Đối soát Hóa đơn xăng xe/Trạm thu phí**
- **#6 — Tua Camera tìm hàng mất**

---

## Card #1 — Xử lý Hàng Hoàn/Hàng Lỗi

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                            │
│                                                  │
│ Bài toán: Nhập liệu và kiểm tra hàng hoàn mất   │
│ 10-15 phút/đơn, vào mùa sale kho bị quá tải,     │
│ hàng ứ đọng không xuất đi lại được.              │
│                                                  │
│ Ai đang đau? Nhân viên QC kho, Quản lý kho.      │
│                                                  │
│ Workflow hiện tại:                               │
│   1. Quét mã vạch kiện hàng bị trả về.           │
│   → 2. Bóc hàng, kiểm tra ngoại quan bằng mắt.   │
│   → 3. Chụp 3-4 tấm ảnh chỗ móp/rách/vỡ.         │
│   → 4. Gõ tay mô tả chi tiết lỗi vào hệ thống.   │
│   → 5. Cất hàng vào khu vực chờ xử lý đền bù.    │
│                                                  │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 10 min/lần)       │
│                                                  │
│ AI có thể giúp ở bước nào? Bước 3-4              │
│ (Người dùng chỉ cần chụp ảnh, AI Vision tự nhận  │
│ diện mức độ vỡ/rách và sinh text mô tả vào form).│
│                                                  │
│ Đo thành công bằng gì?                           │
│ Giảm thời gian xử lý từ 10 phút → dưới 2 phút/   │
│ đơn. Giải phóng không gian chờ kho nhanh gấp 3.  │
│                                                  │
│ Quick gut: ☑ AI Vision + LLM                     │
└──────────────────────────────────────────────────┘
```

---

## Card #2 — Đối soát Hóa đơn xăng xe/Trạm phí

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                            │
│                                                  │
│ Bài toán: Kế toán mất nửa ngày mỗi cuối tuần    │
│ để đọc ảnh chụp vé trạm thu phí/đổ xăng trên     │
│ Zalo và nhập tay vào Excel để thanh toán.        │
│                                                  │
│ Ai đang đau? Kế toán vận tải, Tài xế (chậm tiền) │
│                                                  │
│ Workflow hiện tại:                               │
│   1. Kế toán mở group Zalo của từng đội xe.      │
│   → 2. Tải từng ảnh vé trạm BOT, hóa đơn xăng.   │
│   → 3. Đọc số tiền, ngày giờ, biển số xe.        │
│   → 4. Gõ thủ công sang file Excel đối soát.     │
│                                                  │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 4-5 tiếng/tuần)   │
│                                                  │
│ AI có thể giúp ở bước nào? Bước 2-3-4            │
│ (Dùng AI OCR trích xuất tự động thông tin từ ảnh │
│ Zalo đổ thẳng vào Google Sheets).                │
│                                                  │
│ Đo thành công bằng gì?                           │
│ Thời gian đối soát giảm từ 5 tiếng xuống 30 phút.│
│ Tỉ lệ nhập sai số tiền dưới 1%.                  │
│                                                  │
│ Quick gut: ☑ AI OCR / Agent                      │
└──────────────────────────────────────────────────┘
```

---

## Card #3 — Tua Camera tìm nguyên nhân mất hàng

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                            │
│                                                  │
│ Bài toán: Khi có khiếu nại mất/hư hỏng kiện hàng│
│ giá trị cao, an ninh kho phải ngồi tua thủ công  │
│ video 4-5 tiếng đồng hồ để tìm kiện hàng đó.     │
│                                                  │
│ Ai đang đau? Nhân viên An ninh, Bộ phận Đền bù.  │
│                                                  │
│ Workflow hiện tại:                               │
│   1. Nhận mã đơn hàng khiếu nại.                 │
│   → 2. Khoanh vùng thời gian kiện hàng qua kho.  │
│   → 3. Bật video tua nhanh 2x, 4x để nhìn bằng   │
│        mắt thường xem kiện hàng rớt ở đâu.       │
│   → 4. Cắt đoạn clip gửi cho bộ phận đền bù.     │
│                                                  │
│ Bước nào tốn nhất? Bước 3 (⏱ 3-4 tiếng/case)     │
│                                                  │
│ AI có thể giúp ở bước nào? Bước 3                │
│ (AI tracking dựa trên hình dáng kiện hàng/mã     │
│ vạch để nhảy thẳng tới timestamp có sự cố).      │
│                                                  │
│ Đo thành công bằng gì?                           │
│ Tìm ra khoảnh khắc sự cố trong < 10 phút.        │
│                                                  │
│ Quick gut: ☑ Agent / AI Video Analysis           │
└──────────────────────────────────────────────────┘
```

---

# Phase 3 — PITCH-CHALLENGE-VOTE

## Hùng pitch Card #1 (Check Hàng Hoàn/Lỗi) cho nhóm


## Nhóm challenge

| Câu challenge | Trả lời của Hùng |
|---------------|------------------|
| "Dùng Rule kiểu dropdown checklist đánh dấu tick cho nhanh được không, cần gì AI?" | "Checklist thì nhanh hơn gõ chữ, nhưng vẫn phải dùng mắt nhìn, đánh giá chủ quan và tự tải ảnh lên. Dùng AI Vision quét ảnh chụp thì nó tự highlight lỗi, chuẩn hóa từ ngữ và nhập form luôn, giảm sai lệch do con người đánh giá." |
| "Giải pháp này khó làm không? Đào đâu ra ảnh để test?" | "Rất dễ test vì team QC đã chụp ảnh thủ công lưu trên hệ thống suốt 2 năm nay. Ta chỉ việc kéo data đó về làm file mẫu để prompt LLM Vision nhận diện." |
| "Metric đo thành công thế nào? Có đáng làm không?" | "Có. Từ 10 phút xuống 2 phút/đơn tiết kiệm 80% thời gian. Mùa cao điểm 1000 đơn hoàn/ngày, ta tiết kiệm được hơn 130 giờ công mỗi ngày, tương đương đỡ phải thuê thêm 15 nhân sự thời vụ." |

## Vote kết quả
Sau khi cả nhóm pitch xong: **3/5 phiếu cho Card #1**.

## Cards bị loại

| Card bị loại | Lý do |
|--------------|-------|
| #2 — Đối soát Hóa đơn | Metric tiết kiệm được 4-5 tiếng/tuần của 1 kế toán là khá nhỏ, quy ra chi phí không lớn bằng việc giải tỏa ách tắc kho của Card #1. |
| #3 — Tua Camera | Cần hạ tầng AI phân tích Video (Video Analysis) rất phức tạp và tốn kém tài nguyên máy chủ, khó làm demo nhanh trong phạm vi của khóa học/lab. |

# Phase 3 — PITCH-CHALLENGE-VOTE

## Hùng pitch Card #1 (Check Hàng Hoàn/Lỗi) cho nhóm
## Nhóm challenge

| Câu challenge | Trả lời của Hùng |
|---------------|------------------|
| "Dùng Rule kiểu dropdown checklist đánh dấu tick cho nhanh được không, cần gì AI?" | "Checklist thì nhanh hơn gõ chữ, nhưng vẫn phải dùng mắt nhìn, đánh giá chủ quan và tự tải ảnh lên. Dùng AI Vision quét ảnh chụp thì nó tự highlight lỗi, chuẩn hóa từ ngữ và nhập form luôn, giảm sai lệch do con người đánh giá." |
| "Giải pháp này khó làm không? Đào đâu ra ảnh để test?" | "Rất dễ test vì team QC đã chụp ảnh thủ công lưu trên hệ thống suốt 2 năm nay. Ta chỉ việc kéo data đó về làm file mẫu để prompt LLM Vision nhận diện." |
| "Metric đo thành công thế nào? Có đáng làm không?" | "Có. Từ 10 phút xuống 2 phút/đơn tiết kiệm 80% thời gian. Mùa cao điểm 1000 đơn hoàn/ngày, ta tiết kiệm được hơn 130 giờ công mỗi ngày, tương đương đỡ phải thuê thêm 15 nhân sự thời vụ." |

## Cards bị loại

| Card bị loại | Lý do |
|--------------|-------|
| #2 — Đối soát Hóa đơn | Metric tiết kiệm được 4-5 tiếng/tuần của 1 kế toán là khá nhỏ, quy ra chi phí không lớn bằng việc giải tỏa ách tắc kho của Card #1. |
| #3 — Tua Camera | Cần hạ tầng AI phân tích Video (Video Analysis) rất phức tạp và tốn kém tài nguyên máy chủ, khó làm demo nhanh trong phạm vi của khóa học/lab. |
