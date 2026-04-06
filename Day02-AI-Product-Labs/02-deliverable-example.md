# Deliverable Example — Tổng hợp báo cáo tuần (v2 theo rubric mới)

> Ví dụ bài nộp hoàn chỉnh từ đầu đến cuối lab, đã được chỉnh lại để **khớp với metric/rubric mới**:
> - tách rõ phần nào là **cá nhân**
> - phần nào là **nhóm**
> - vì sao bài này đạt mức **Hiểu đầy đủ / gần Xuất sắc**
>
> Mục tiêu của file này không phải để học viên “copy”, mà để:
> 1. thấy output tốt trông như thế nào,
> 2. hiểu **điểm sẽ được chấm ở đâu**,
> 3. phân biệt bài làm “đủ dùng” với bài làm “thật sự chặt”.

---

## Cách đọc file ví dụ này

Trong rubric mới, điểm được chia theo hướng:

- **Điểm cá nhân (40%)**
  - Scan breadth + Quick Problem Cards
  - Pitch + Challenge participation
  - AI Support Log (log Phase 6 — Reflection)
  - Individual understanding check
- **Điểm nhóm (60%)**
  - Workflow Mapping
  - Problem Statement + Metrics + Boundary
  - AI Fit + Alternatives + Future Flow
  - Decision Quality

Vì vậy, trong file ví dụ này sẽ có 2 loại note:

- **[INDIVIDUAL SIGNAL]** = tín hiệu giúp học viên lấy điểm cá nhân
- **[GROUP SIGNAL]** = tín hiệu giúp nhóm lấy điểm chung

---

## Context: Tôi là ai?

Tôi là **Minh**, 26 tuổi, Junior Product Manager tại một công ty SaaS ~50 người. Mỗi tuần tôi phải:

- Tổng hợp số liệu từ nhiều nguồn (Google Sheets, Jira, Slack)
- Viết "Weekly Report" gửi cho Engineering Manager + CEO
- Theo dõi OKR tiến độ sprint

Ngoài ra tôi còn review PRD, họp daily standup, sync cross-team. Bài toán tôi mang vào lab hôm nay đến từ chính công việc hàng ngày.

**Vì sao context này tốt cho lab?**
- Có actor rõ
- Có workflow thật
- Có pain lặp lại
- Có metric đo được
- Không quá rộng

**[INDIVIDUAL SIGNAL]** Một bài toán tốt thường đến từ trải nghiệm thật, không phải ý tưởng “nghe hay”.
**[GROUP SIGNAL]** Một nhóm dễ deep-dive tốt hơn khi chọn bài toán mà ít nhất 1 người hiểu workflow thật.

---

# Phase 1 — SCAN: Tìm kiếm cơ hội

Dùng **4 Lenses** để quét. Ghi mọi thứ, không filter.

| #  | Lens               | Bài toán |
|----|--------------------|----------|
| 1  | Lặp lại            | Mỗi thứ Hai tổng hợp Weekly Report từ 4 nguồn dữ liệu |
| 2  | Lặp lại            | Copy-paste sprint velocity từ Jira vào Slides mỗi tuần |
| 3  | Tốn thời gian      | Review 10-15 trang PRD mỗi tuần, mất 45 phút/bản để hiểu context |
| 4  | Tốn thời gian      | Viết meeting notes sau mỗi buổi họp cross-team (30 min/buổi) |
| 5  | AI có thể tốt hơn  | App quản lý task (Notion) không gợi ý priority dựa trên deadline |
| 6  | AI có thể tốt hơn  | Slack search quá tệ — tìm quyết định cũ mất 10-15 phút |
| 7  | Pain từ người khác | Designer phàn nàn: spec từ PM mập mờ, phải hỏi lại 2-3 lần |
| 8  | Pain từ người khác | CEO hỏi: "Tuần này team làm gì?" mà report chưa sẵn thì không trả lời được |
| 9  | Tốn thời gian      | Mỗi tháng tổng hợp monthly KPI từ 3 dashboard khác nhau |
| 10 | Lặp lại            | Gửi standup update trên Slack mỗi sáng — cùng format, copy-paste |

**Tổng:** 10 bài toán.

### Vì sao phần SCAN này đạt điểm cao
- Có **10 bài toán**, vượt ngưỡng tối thiểu
- Dùng đủ **4 lenses**
- Có bài toán từ bản thân và từ người khác
- Có breadth trước khi converge

**[INDIVIDUAL SIGNAL]**
Một bài scan mạnh không chỉ là “đủ 5 ý”, mà phải cho thấy:
- breadth,
- đa dạng lens,
- có pain thật,
- có khả năng chọn được 1 bài toán để đi tiếp.

**Nếu chỉ scan kiểu yếu**
- 5 ý quá giống nhau
- chỉ dùng 1 lens
- toàn ý tưởng solution-first như “làm chatbot cho trường”
→ thì thường chỉ đạt mức pass tối thiểu.

---

# Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards

Chọn top 3 từ list:
- **#1 — Weekly Report**
- **#3 — Review PRD**
- **#6 — Slack Search**

## Card #1 — Tổng hợp Weekly Report

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                            │
│                                                  │
│ Bài toán: Mỗi thứ Hai tổng hợp Weekly Report    │
│ từ 4 nguồn, mất 90 phút, hay bị muộn deadline   │
│                                                  │
│ Ai đang đau? PM (tôi), CEO (chờ report)          │
│                                                  │
│ Workflow hiện tại:                                │
│   1. Mở Jira export data                         │
│   → 2. Mở Google Sheets lấy metrics              │
│   → 3. Đọc Slack recap tuần                      │
│   → 4. Viết narrative trong Google Docs          │
│   → 5. Gửi email cho stakeholders                │
│                                                  │
│ Bước nào tốn nhất? Bước 4 (⏱ 40 min/lần)        │
│                                                  │
│ AI có thể giúp ở bước nào? Bước 3-4              │
│ (tổng hợp thông tin + draft narrative)           │
│                                                  │
│ Đo thành công bằng gì?                           │
│ Giảm tổng thời gian từ 90 min → dưới 30 min     │
│                                                  │
│ Quick gut: ☑ LLM Feature                         │
└──────────────────────────────────────────────────┘
```

## Card #2 — Review PRD

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                            │
│                                                  │
│ Bài toán: Review PRD mất 45 min/bản vì phải     │
│ đọc hết 10-15 trang để hiểu context trước khi   │
│ comment                                          │
│                                                  │
│ Ai đang đau? PM reviewer, Design lead            │
│                                                  │
│ Workflow hiện tại:                                │
│   1. Nhận PRD link → 2. Đọc toàn bộ             │
│   → 3. Ghi chú câu hỏi → 4. Comment trên doc    │
│                                                  │
│ Bước nào tốn nhất? Bước 2 (⏱ 30 min/lần)        │
│                                                  │
│ AI có thể giúp ở bước nào? Bước 2               │
│ (tóm tắt + highlight gaps)                      │
│                                                  │
│ Đo thành công bằng gì?                           │
│ Giảm thời gian review từ 45 min → 20 min        │
│                                                  │
│ Quick gut: ☑ LLM Feature                         │
└──────────────────────────────────────────────────┘
```

## Card #3 — Slack Search

```text
┌──────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                            │
│                                                  │
│ Bài toán: Tìm quyết định cũ trên Slack mất      │
│ 10-15 phút, nhiều khi không tìm được             │
│                                                  │
│ Ai đang đau? Tất cả thành viên team (~12 người) │
│                                                  │
│ Workflow hiện tại:                                │
│   1. Nhớ keyword → 2. Search Slack              │
│   → 3. Scroll kết quả → 4. Đọc thread          │
│   → 5. Xác nhận đúng context                    │
│                                                  │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 10 min/lần)      │
│                                                  │
│ AI có thể giúp ở bước nào? Chưa rõ —            │
│ cần index Slack history trước                    │
│                                                  │
│ Đo thành công bằng gì?                           │
│ Tìm đúng quyết định trong < 2 phút              │
│                                                  │
│ Quick gut: ☑ Agent (cần RAG pipeline)            │
└──────────────────────────────────────────────────┘
```

### Vì sao 3 cards này mạnh
- Mỗi card đều có:
  - actor,
  - flow ngắn,
  - bottleneck,
  - metric có số,
  - quick hypothesis về mức giải pháp
- Card #3 rất hay vì **không chắc AI giúp ở đâu** — đây là dấu hiệu trung thực, không phải điểm yếu

**[INDIVIDUAL SIGNAL]**
Đây là chỗ người chấm nhìn ra học viên có hiểu “metric có số” hay chưa.
Ví dụ tốt:
- “90 phút → dưới 30 phút”
- “< 2 phút”
Ví dụ yếu:
- “nhanh hơn”
- “tốt hơn”
- “đỡ mệt hơn”

---

# Phase 3 — PITCH-CHALLENGE-VOTE

## Minh pitch Card #1 cho nhóm
# Phase 3 — PITCH-CHALLENGE-VOTE

## Hùng pitch Card #1 (Check Hàng Hoàn/Lỗi) cho nhóm

Hùng nói ngắn gọn:
> "Vào mùa Mega Sale, kho nhận lại hàng nghìn đơn hoàn trả. Nhân viên QC phải bóc từng hộp, chụp 3-4 kiểu ảnh và ngồi gõ mô tả 'rách bao bì', 'móp góc' mất hơn 10 phút/đơn. Hàng ứ đọng không xuất đi lại được, chiếm dụng mặt bằng kho nghiêm trọng. Nếu dùng AI phân tích ảnh và tự động điền form lỗi, ta rút xuống còn 2 phút/đơn, giải phóng kho nhanh hơn."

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

```text
### Vì sao PS này mạnh
- Cụ thể đúng 1 workflow nhỏ (nhập liệu hàng hoàn).
- Impact tính ra được bằng giờ công và không gian kho.
- Boundary rất rạch ròi: AI chỉ làm "mắt" và "tay gõ", quyền chốt hạ vẫn là con người.
```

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

```text
### Vì sao research này đạt điểm tốt
- Biết được software hiện tại (WMS) đang thiếu gì (chỉ có dropdown, thiếu AI vision).
- Có tham khảo case study industry chuẩn (DHL/Amazon).
- Tinh chỉnh lại giải pháp cho phù hợp với nguồn lực (dùng tablet + API thay vì mua giàn camera xịn).
```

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

```text
### Vì sao phần này mạnh
- Chọn đúng "Multimodal LLM Feature", không cố nhét chữ "Agent" vào cho sang.
- Có luồng Fallback cực kỳ thực tế.
- Bảng Underspecification nhắm thẳng vào các rủi ro chết người khi triển khai thật (Ánh sáng, độ trễ API, chi phí).
```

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
- **Quyết định:** **Go (với scope nhỏ)**.

**Justify (Biện luận)**
- Có 4/5 điều kiện đủ.
- Sẽ Pilot trước với 1 team QC (khoảng 3 người) dùng một web app riêng, chưa tích hợp thẳng vào WMS vội để giảm lệ thuộc Dev resource.
- Nếu pilot xịt: Quay về Not Yet, nhân viên tiếp tục gõ tay.

```text
### Vì sao quyết định này tốt
- Pilot scope nhỏ, cô lập rủi ro hệ thống.
- Chấp nhận việc thiếu dev resource là một trở ngại thực tế, thay vì vẽ ra một viễn cảnh màu hồng hoàn hảo.
```

---

# Phase 6 — AI Support Log (Log Phase Reflection)

| Câu hỏi | Trả lời |
|---|---|
| **AI giúp gì?** | Giúp format nhanh chóng, gợi ý được các case study về Computer Vision trong Logistics để làm dẫn chứng. |
| **AI sai ở đâu?** | Ban đầu lúc brainstorm, AI gợi ý dùng "Robotic Agent" tự động nhặt hàng và phân loại (quá đắt đỏ, viển vông) và metric đưa ra bị mơ hồ ("tăng hiệu quả"). |
| **Nhóm sửa gì bằng tay?** | Kéo scope AI từ "Robot" xuống thành "LLM Feature nhận diện ảnh". Tự thiết lập lại metric thời gian thực tế ở kho (12 phút xuống 4 phút) và tự đặt ra rủi ro về ánh sáng kho, độ trễ API. |
| **Prompt hay nhất?** | *"Cho tôi 3 case study thực tế về việc áp dụng AI Vision để phát hiện hư hỏng bao bì trong kho logistic, tóm tắt ý chính và rào cản triển khai."
