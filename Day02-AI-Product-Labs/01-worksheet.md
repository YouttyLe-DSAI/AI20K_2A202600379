# Lab 2 — AI Opportunity Discovery Sprint (v2)
## Worksheet + Self-Check Metric chi tiết

**Mục tiêu của bản v2:** giữ nguyên flow lab cũ, nhưng bổ sung rõ hơn cách tự kiểm tra chất lượng bài làm và cách điểm **nhóm / cá nhân** sẽ được tính.

---

## 1. Cách tính điểm tổng quát

### Tổng điểm: 100
- **Điểm nhóm:** 60
- **Điểm cá nhân:** 40

### Điểm nhóm (60 điểm)
| Gate | Điểm | Deliverable | Chấm cái gì |
|---|---:|---|---|
| G1. Workflow Mapping | 20 | Problem Deep-Dive | Flow hiện tại có đủ bước, bottleneck, thời gian, handoff |
| G2. Problem Statement + Metrics | 20 | Problem Deep-Dive | PS 6-field, metric có ngưỡng, boundary rõ |
| G3. AI Fit + Research + Future Flow | 10 | Problem Deep-Dive | So sánh mức giải pháp, research, future flow có AI/Human/Boundary/Fallback |
| G4. Decision Quality | 10 | Problem Deep-Dive | Go / Not Yet / No-Go có justify bằng evidence |

### Điểm cá nhân (40 điểm)
| Gate | Điểm | Deliverable | Chấm cái gì |
|---|---:|---|---|
| I1. Scan & Quick Cards | 15 | Scan & Filter Log | Breadth, 4 lenses, 3 cards đủ chất lượng |
| I2. Pitch + Challenge Participation | 10 | Quan sát Phase 3 | Pitch rõ, challenge đúng 3 câu chuẩn, có phản biện chất lượng |
| I3. AI Support Log + Reflection | 15 | AI Support Log (log Phase 6 — Reflection) | Ghi lại AI hỗ trợ gì trong từng phase, sai/hời hợt ở đâu, học viên sửa gì bằng tay, và rút ra bài học gì cho bản thân |

> **Nguyên tắc:** Một nhóm mạnh không đủ để kéo tất cả thành viên lên điểm cao. Mỗi người phải chứng minh được phần tư duy cá nhân.

---

## 2. Thang mức độ hiểu

| Mức | Điểm | Ý nghĩa |
|---|---:|---|
| **Không pass** | < 50 | Chưa nắm được problem-first, metric, boundary, hoặc gần như không đóng góp |
| **Vừa đủ pass** | 50–64 | Có làm được phần cơ bản nhưng còn mơ hồ, solution-first hoặc metric yếu |
| **Hiểu khá** | 65–79 | Logic tương đối rõ, có thể chọn bài toán và justify ở mức ổn |
| **Hiểu đầy đủ** | 80–89 | Bài làm chặt, nhất quán từ problem → workflow → metric → AI fit → decision |
| **Hiểu xuất sắc** | 90–100 | Tư duy rất chắc, phản biện tốt, chọn đúng mức giải pháp, quyết định trung thực và có chiều sâu |

---

## 3. Deliverables và điểm gắn với từng phần

| Deliverable | Ai làm | Điểm liên quan |
|---|---|---:|
| Scan & Filter Log | Cá nhân | 15 |
| Problem Deep-Dive | Nhóm | 60 |
| AI Support Log (log Phase 6 — Reflection) | Cá nhân | 15 |
| Pitch + Challenge Participation | Cá nhân (coach quan sát) | 10 |

> **Lưu ý:** Không có file riêng cho Pitch + Challenge Participation, nên phần này sẽ được coach/giảng viên đánh dấu trực tiếp trong lúc lab.

---

## 4. Self-check theo từng phase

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
Sau khi cả nhóm pitch xong: **3/4 phiếu cho Card #1**.

## Cards bị loại

| Card bị loại | Lý do |
|--------------|-------|
| #2 — Đối soát Hóa đơn | Metric tiết kiệm được 4-5 tiếng/tuần của 1 kế toán là khá nhỏ, quy ra chi phí không lớn bằng việc giải tỏa ách tắc kho của Card #1. |
| #3 — Tua Camera | Cần hạ tầng AI phân tích Video (Video Analysis) rất phức tạp và tốn kém tài nguyên máy chủ, khó làm demo nhanh trong phạm vi của khóa học/lab. |

# Phase 3 — PITCH-CHALLENGE-VOTE (Nhóm, NO-AI)

## Mục tiêu của phần này
- kiểm tra chất lượng ý tưởng bằng phản biện người thật
- loại bỏ confirmation bias
- buộc mỗi người phải nói được vì sao bài toán của mình đáng đi tiếp

## Điểm cá nhân I2 — Pitch + Challenge Participation (10 điểm)
| Mức | Mô tả |
|---|---|
| 0–2 | Không pitch rõ được, không challenge hoặc challenge rất hời hợt |
| 3–5 | Pitch được ý chính nhưng còn solution-first, challenge chưa sắc |
| 6–8 | Pitch rõ workflow, pain, metric; challenge bám đúng 3 câu chuẩn |
| 9–10 | Pitch rất rõ, challenge có chất lượng, giúp nhóm chọn tốt hơn |

## 3 câu challenge bắt buộc
1. **Rule/script đủ chưa? Có thật sự cần AI không?**
2. **Ngoài bạn, ai đau nữa? Bao nhiêu người?**
3. **Metric đo được không? Có số cụ thể chưa?**

### Checklist tự kiểm tra
- [ ] Tôi đã pitch rõ trong 2 phút
- [ ] Tôi đã challenge ít nhất 1 bạn khác bằng 3 câu chuẩn
- [ ] Tôi có thể nói rõ vì sao card của mình bị kill hoặc được chọn
- [ ] Tôi chấp nhận “No AI / Rule” là kết luận hợp lệ nếu đúng

---

# Phase 4 — DEEP-DIVE (Nhóm)

## G1. Workflow Mapping (20 điểm)

### Tiêu chí chấm
| Tiêu chí | Điểm tối đa | Cần có |
|---|---:|---|
| Số bước & cấu trúc diagram | 5 | Ít nhất 5 bước, không phải text list |
| Bottleneck & handoff | 5 | Có ít nhất 1 bottleneck, có handoff nếu có chuyển giao |
| Thời gian | 5 | Có thời gian từng bước hoặc đủ để suy ra tổng |
| Độ rõ | 5 | Người khác nhìn vào hiểu được workflow |

### Tự kiểm tra
- [ ] Flow có ít nhất 5 bước
- [ ] Có bottleneck đánh dấu rõ
- [ ] Có thời gian từng bước hoặc tổng workflow hợp lý
- [ ] Flow thể hiện được ai làm gì, không chỉ “hệ thống làm”

---

## G2. Problem Statement + Metrics (20 điểm)

### 6 field bắt buộc
1. Actor / Operator
2. Current Workflow
3. Bottleneck
4. Impact
5. Success Metric
6. Operational Boundary

### Tiêu chí chấm
| Tiêu chí | Điểm tối đa | Cần có |
|---|---:|---|
| Đủ 6 fields | 6 | Không thiếu field nào |
| Cụ thể & scope hẹp | 4 | Đúng 1 workflow, không solution-first |
| Success metrics | 5 | Ít nhất 2 metrics, có ngưỡng |
| Boundary + HITL | 5 | Rõ AI được/không được làm gì |

### Tự kiểm tra
- [ ] PS đủ 6 field
- [ ] Scope đủ hẹp để hình dung test case
- [ ] Metric có số/ngưỡng, không chỉ là mong muốn chung chung
- [ ] Boundary nói rõ AI không được làm gì

> **Test nhanh:** Nếu đọc PS mà chưa suy ra được test cases, eval metric, boundary, thì PS chưa đủ chặt.

---

## G3. AI Fit + Research + Future Flow (10 điểm)

### Tiêu chí chấm
| Tiêu chí | Điểm tối đa | Cần có |
|---|---:|---|
| AI Fit justification | 3 | So sánh Rule / LLM / Agent |
| Research | 2 | Có existing solution hoặc case study |
| Future-state flow | 3 | Có AI/Human/Boundary/Fallback |
| Underspecification / Suitability | 2 | Có ít nhất 2 assumptions hoặc điều chưa rõ |

### Tự kiểm tra
- [ ] Chúng tôi đã so sánh alternatives, không mặc định chọn Agent
- [ ] Có ít nhất 1 existing solution hoặc case study
- [ ] Future flow có AI/Human/Boundary/Fallback
- [ ] Có ít nhất 2 điều chưa rõ và cách tìm ra chúng

---

# Phase 5 — EVALUATE (Nhóm, NO-AI)

## G4. Decision Quality (10 điểm)

### Tiêu chí chấm
| Tiêu chí | Điểm tối đa | Cần có |
|---|---:|---|
| AI Readiness checklist | 3 | Điền đủ 5 câu, có ghi chú |
| Optimization check | 2 | Nêu benefits và risks cụ thể |
| Go / Not Yet / No-Go | 3 | Quyết định rõ |
| Justification | 2 | Bám evidence từ workflow, PS, research |

### Tự kiểm tra
- [ ] Chúng tôi điền đủ AI Readiness checklist
- [ ] Quyết định khớp với evidence
- [ ] Nếu chọn Not Yet, đã nói rõ cần validate gì tiếp
- [ ] Nếu chọn Go, đã nói rõ scope nhỏ/pilot là gì

> **Nhắc lại:** “Not Yet” với justify tốt có thể cao điểm hơn “Go” với lập luận yếu.

---

# Phase 6 — REFLECTION + AI SUPPORT LOG (Cá nhân, NO-AI)

> **03-ai-log.md** là log dành riêng cho phase này. Học viên ghi lại trung thực toàn bộ quá trình tương tác với AI trong buổi lab — không phải để "báo cáo dùng AI", mà để phản ánh tư duy.

## I3. AI Support Log + Reflection (15 điểm)

### Tiêu chí chấm
| Tiêu chí | Điểm tối đa | Cần có |
|---|---:|---|
| AI giúp gì | 4 | Nói rõ AI hỗ trợ phase nào |
| AI sai ở đâu | 4 | Chỉ ra lỗi, thiếu, hoặc hallucination |
| Tôi sửa gì | 4 | Có human correction cụ thể |
| Reflection quality | 3 | Nói được bài học và nếu làm lại sẽ đổi gì |

### Checklist tự kiểm tra
- [ ] Tôi ghi rõ AI giúp ở đâu, không viết chung chung “AI hỗ trợ tốt”
- [ ] Tôi ghi rõ AI sai/hời hợt ở đâu
- [ ] Tôi ghi rõ mình/nhóm đã sửa gì bằng tay
- [ ] Reflection trung thực, không “tô hồng” việc dùng AI

---

## 5. Cách tính điểm cuối cùng

### Bước 1 — Tính điểm nhóm
- G1 + G2 + G3 + G4 = **60 điểm**

### Bước 2 — Tính điểm cá nhân
- I1 + I2 + I3 = **40 điểm**

### Bước 3 — Cộng điểm
- **Final = Group Score (60) + Individual Score (40)**

---

## 6. Điều gì làm bài được điểm cao?

- Chọn **đúng bài toán**, không chọn bài “ngầu” nhưng mơ hồ
- Biết nói **“chưa cần AI”** hoặc **“rule đủ rồi”** khi phù hợp
- Metric đủ rõ để người khác thấy “thành công” là gì
- Boundary đủ rõ để biết AI **được phép làm gì / không được phép làm gì**
- Reflection trung thực về chỗ AI hữu ích và chỗ AI gây hại

---

## 7. Điều gì thường làm mất điểm?

- Chỉ liệt kê pain chung chung, không ra được workflow
- Metric kiểu “nhanh hơn / tốt hơn / user thích hơn”
- Mặc định chọn Agent mà không justify
- Không có fallback nếu AI sai
- AI Support Log (log Phase 6 — Reflection) kiểu copy-paste, không phản ánh gì thật

---

**Bản v2 này dùng để học viên tự kiểm tra chất lượng bài làm trước khi nộp.**
