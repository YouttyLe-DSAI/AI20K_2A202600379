# Phase 4 — DEEP-DIVE
## 4.1 — Current-State Workflow
```text
┌─────────────┐     ┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│ Bước 1      │     │ Bước 2      │     │ Bước 3       │     │ Bước 4           │
│ Quét mã AWB │     │ Bóc hộp &   │     │ Chụp 3-4 ảnh │     │ Gõ tay mô tả     │
│ mở hồ sơ    │ ──→ │ Kiểm tra mắt│ ──→ │ bằng thiết bị│ ──→ │ text & tag lỗi   │
│             │     │ thường      │     │ nội bộ       │     │ vào form WMS     │
│ Ai: QC Kho  │     │ Ai: QC Kho  │     │ Ai: QC Kho   │     │ Ai: QC Kho       │
│ ⏱ 1 min     │     │ ⏱ 3 min     │     │ ⏱ 2 min      │     │ ⏱ 5 min 🔴      │
│ In: Mã vạch │     │ In: Kiện    │     │ In: Hiện hiện│     │ In: Ảnh + Não QC │
│ Out: Hồ sơ  │     │ Out: Mở hộp │     │ Out: Ảnh lưu │     │ Out: Form text   │
└─────────────┘     └─────────────┘     └──────────────┘     └──────────────────┘
                                                                      │
                                                                      ▼
                                                              ┌─────────────┐
                                                              │ Bước 5      │
                                                              │ Dán tem &   │
                                                              │ Handoff sang│
                                                              │ team Claim  │
                                                              │ Ai: QC Kho  │
                                                              │ ⏱ 1 min     │
                                                              └─────────────┘

🔴 = Bottleneck (Điểm nghẽn)
⏱ Tổng thời gian: 12 phút / đơn hàng hoàn

Ghi chú bottleneck:
- Bước 4 chiếm gần 45% tổng thời gian.
- Đây là bước mệt mỏi nhất, công nhân kho gõ phím chậm, hay sai chính tả.
- Lời văn lủng củng khiến team Claim (Đền bù) đọc không hiểu, trả ticket về bắt làm lại.

### Vì sao workflow này đạt điểm cao
- Có đủ 5 bước, thể hiện đúng một luồng vật lý và thông tin.
- Có thời gian mỗi bước đo đếm được.
- Có bottleneck rõ ràng (gõ text).
- Thấy rõ điểm chuyển giao (handoff) sang team khác (Claim).
```

---

## 4.2 — Problem Statement (6-field)

| Field | Nội dung |
|---|---|
| **Actor / Operator** | Nhân viên QC (Quality Control) tại kho trung tâm, chịu trách nhiệm xử lý hàng hoàn. |
| **Current Workflow** | Quét mã → Bóc hộp → Chụp ảnh → Gõ mô tả lỗi → Dán tem handoff. 5 bước, 12 phút, gõ tay thủ công. |
| **Bottleneck** | Bước nhập liệu mô tả lỗi tốn 5 phút/đơn do nhân viên gõ máy chậm, diễn đạt kém, và phải tự suy nghĩ xem nên xếp vào lỗi Grade B hay C. |
| **Impact** | Mùa Mega Sale, kho nhận ~1000 đơn hoàn/ngày. Tốn ~200 giờ công/ngày chỉ để xử lý, gây tắc nghẽn mặt bằng kho. 15% ticket bị team Claim từ chối vì mô tả lỗi không rõ ràng. |
| **Success Metric** | Giảm tổng thời gian xử lý từ 12 phút xuống dưới 4 phút/đơn. Tỉ lệ ticket bị Claim từ chối giảm từ 15% xuống dưới 2%. |
| **Operational Boundary** | AI được phép nhìn ảnh và draft text mô tả + đề xuất tag lỗi. AI **không được** tự động duyệt đền bù, **không được** tự động hủy hàng. QC bắt buộc phải review và bấm Submit. |

**Sub-goals Decomposition**
- *TRƯỚC khi dùng AI:* Cần setup luồng API để ảnh chụp từ thiết bị kho đẩy thẳng vào model Multimodal (Vision).
- *TRONG khi dùng AI:* QC review form do AI tự điền, sửa chữ nếu AI nhìn nhầm vết bóng râm thành vết rách.

**Metrics**
| Loại | Metric | Ngưỡng |
|---|---|---|
| Efficiency | Thời gian xử lý 1 đơn hoàn | 12 min → dưới 4 min |
| Quality | Tỉ lệ ticket bị Reject | 15% → dưới 2% |


---

## 4.3 — Research

**Existing solution**
- Các WMS hiện tại (như SAP, Manhattan) chủ yếu dựa vào barcode và dropdown list thủ công.
- Các tool OCR truyền thống chỉ đọc được chữ, không phân tích được tình trạng vật lý (rách, móp, xước).

**Case study**
- *Amazon / DHL Computer Vision:* Dùng camera công nghiệp quét kiện hàng trên băng chuyền để phát hiện móp méo hộp carton.
- Tuy nhiên, giải pháp của họ tốn hàng triệu USD cho phần cứng. Giải pháp của lab này nhẹ hơn: Dùng chính điện thoại/tablet hiện có của QC + API LLM Vision (VD: GPT-4o hoặc Claude 3.5 Sonnet) để xử lý ảnh.

**Quick poll**
- Hỏi 3 nhân viên QC: 3/3 người ghét nhất công đoạn bấm điện thoại lạch cạch để gõ chữ mô tả.
- 1 Quản lý kho xác nhận: Điểm nghẽn mặt bằng xuất phát từ việc khu vực QC thao tác quá chậm.

---

## 4.4 — Future-State Flow + AI Fit

**AI Fit Check**
- Bài toán nằm ở: Nhận diện hình ảnh đa dạng (Ambiguity cao) + Viết text lặp đi lặp lại (Complexity thấp) → **LLM Feature (Multimodal)**.

**UX Check**
- Nếu AI nhìn nhầm (VD: hộp bị bóng đèn phản chiếu, AI báo là hộp rách):
- Nhân viên QC nhìn form thấy sai → Xóa text của AI, tự gõ lại tay (như quy trình cũ).

**Future-State Flow**

```text
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Bước 1      │     │ Bước 2           │     │ Bước 3           │
│ QC Quét mã  │ ──→ │ QC Chụp ảnh      │ ──→ │ 🔵 AI Vision đọc │
│ & bóc hộp   │     │ kiện hàng        │     │ ảnh & draft form │
└─────────────┘     └──────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
┌──────────────────┐     ┌─────────────┐
│ Bước 5           │     │ Bước 4      │
│ 🟢 WMS Handoff   │ ──→ │ 🟢 QC review│
│ sang team Claim  │     │ & bấm Submit│
│                  │     │ 🔴 Boundary │
└──────────────────┘     └─────────────┘
```

**AI Fit Decision**
- **Chốt:** LLM Feature (Multimodal).
- **Vì sao không phải Agent:** Workflow hoàn toàn tuyến tính (Step 1 -> 2 -> 3 -> 4). Không cần suy luận logic nhiều bước, không cần tự gọi tool hay lên kế hoạch động. Chỉ cần đổi đầu vào (Ảnh) thành đầu ra (Text) trong 1 tíc tắc.

**Underspecification Check**

| Điều chưa rõ | Hậu quả | Cách tìm ra |
|---|---|---|
| Ánh sáng kho có đủ để AI nhìn rõ vết xước/rách nhỏ? | AI draft sai liên tục, QC phải sửa tay nhiều hơn cũ | Chụp thử 100 ảnh tại kho với độ sáng thực tế test prompt |
| API Latency mất bao lâu? | Nếu AI xoay mất 20s/ảnh, QC sẽ mất kiên nhẫn | Build POC nhỏ, đo thời gian response API |
| Chi phí API cho 1000 ảnh/ngày? | Vượt quá ngân sách tiết kiệm được | Chạy bảng tính giá token của GPT-4o/Claude |


---

# Phase 5 — EVALUATE

**AI Readiness Checklist**

| # | Câu hỏi | Kết quả | Ghi chú |
|---|---|---|---|
| 1 | Có data/input đủ chất lượng? | Yes | Có sẵn kho ảnh lịch sử chụp hàng hoàn 2 năm nay để test. |
| 2 | Có metric rõ? | Yes | 12 min → dưới 4 min; 15% reject → dưới 2%. |
| 3 | Sai thì hậu quả có chấp nhận được? | Yes | QC review trước khi chốt, hậu quả AI nhìn nhầm được chặn lại. |
| 4 | User sẵn sàng dùng AI? | Yes | QC rất chán việc gõ máy, cực kỳ welcome giải pháp tự điền form. |
| 5 | Có resource để maintain? | Not Yet | Cần resource dev nội bộ để nối API AI vào hệ thống WMS hiện tại. |

**Optimization Check**
- **Lợi ích:** Giải phóng mặt bằng kho gấp 3 lần, tiết kiệm hàng trăm giờ công mùa sale. Team Claim đỡ bực mình.
- **Rủi ro nếu optimize sai:** Hệ thống API sập, QC hoang mang không biết gõ tay ở đâu; AI hallucinate bịa ra lỗi không có thật.

**Quyết định:** **Go (với scope nhỏ)**.

**Justify**
- Có 4/5 điều kiện đủ.
- Sẽ Pilot trước với 1 team QC (khoảng 3 người) dùng một web app riêng, chưa tích hợp thẳng vào WMS vội để giảm lệ thuộc Dev resource.
- Nếu pilot xịt: Quay về Not Yet, nhân viên tiếp tục gõ tay.


---