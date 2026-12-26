# KẾ HOẠCH TRIỂN KHAI (MASTER PLAN) — VÒNG 1 & VÒNG 2

**Sinh viên:** Phùng Ngọc Châu — 2221050388 — CNPM K67B · **GVHD:** ThS. Ngô Hùng Long (0804-07)
**Đề tài:** Phân tích và thiết kế hệ thống quản lý dịch vụ cho thuê trang phục, phụ kiện tích hợp AI Chatbot tư vấn
**Hướng:** Phân tích & thiết kế hệ thống — BA (Mục 2.4) · **Ngày lập:** 26/12/2026
**Căn cứ:** KB `01_KB_...md` + lời thầy trong `thaoluan.txt` + nhận xét đề cương 20/12/2026.

---

## 1. Mục tiêu và nguyên tắc

| Hạng mục | Nội dung |
|---|---|
| **Mục tiêu Vòng 1** | Hoàn thành bản hồ sơ phân tích – thiết kế **đạt mức 5–6/10** theo thang bộ tiêu chí: không tiêu chí nào dưới mức 2, tổng ≥ 50%, mỗi tiêu chí có bằng chứng |
| **Mục tiêu Vòng 2** | Sau khi Vòng 1 đóng băng: rà soát theo bộ tiêu chí, nâng lên **8–9+/10** (mức 3–4) — chỉ thêm chiều sâu, không mở thêm phạm vi |
| **Nguyên tắc 1 — Đóng băng phạm vi** | Chốt danh sách tác nhân, chức năng, quy tắc ở Pha 1. Mọi ý tưởng mới ghi vào *danh sách Vòng 2*, không làm ngay |
| **Nguyên tắc 2 — Mỗi pha có DoD** | Không chuyển pha khi chưa đạt điều kiện đóng pha (mục 4) |
| **Nguyên tắc 3 — Báo cáo GVHD 2 mốc** | Sau Pha 1 (chốt đặc tả + quy tắc) và sau Pha 4 (đóng Vòng 1) |
| **Nguyên tắc 4 — Ghi nhật ký AI** | Mỗi lần dùng AI ghi vào mẫu ở Phụ lục A (đưa vào báo cáo cuối kỳ) |
| **Nguyên tắc 5 — Bằng chứng** | Mỗi mức điểm gắn với 1 tệp/sơ đồ/bảng cụ thể trong thư mục dự án |

**Ước lượng tổng:** Vòng 1 = **12 ngày làm việc** (~40 giờ, 2–3 giờ/ngày) · Vòng 2 = **5 ngày** (~15 giờ). Tổng ~2,5 tuần — đúng tinh thần "nửa tháng từ con số 0".

---

## 2. Khung 4 pha Vòng 1

| Pha | Tên pha | Ngày | Sản phẩm chính | Kiểm chứng ở đâu | Thời lượng |
|---|---|---|---|---|---|
| **P0** | Chuẩn bị & KB | D1 | KB, phạm vi chốt, mẫu khảo sát, kế hoạch + roadmap | Checklist tự kiểm KB; GVHD xác nhận phạm vi | 1 ngày (4h) |
| **P1** | Khảo sát & đặc tả yêu cầu | D2–D4 | Biên bản khảo sát, as-is/to-be, SRS (REQ-F, REQ-N), glossary, **bảng quy tắc BR**, ma trận phân quyền, mô hình tồn kho chốt | Checklist nhất quán; **review GVHD mốc 1**; bảng quy tắc đối chiếu từng BR có test | 3 ngày (12h) |
| **P2** | Mô hình hóa nghiệp vụ & UML | D5–D7 | Use Case (tổng quát + phân rã + đặc tả), Activity, State machine, Class, Sequence | Checklist 8 điểm (B9-KB); đi thử từng luồng trên đặc tả use case | 3 ngày (11h) |
| **P3** | Thiết kế dữ liệu, AI Chatbot, kiến trúc, giao diện | D8–D10 | ERD + lược đồ quan hệ + từ điển dữ liệu; thiết kế tích hợp AI Chatbot; Component Diagram; wireframe/prototype | Đối chiếu lớp ↔ bảng; thử luồng chat; rà soát prototype với 4 vai trò | 3 ngày (12h) |
| **P4** | Kiểm chứng, truy vết, rà soát & đóng Vòng 1 | D11–D12 | Bộ UAT test case, ma trận truy vết 100%, checklist nhất quán, biên bản tự đánh giá 0–4, **bản đóng băng Vòng 1** | Dry-run UAT; **review GVHD mốc 2**; chốt Vòng 1 | 2 ngày (7h) |

---

## 3. Chi tiết từng pha (làm gì · test ở đâu · đo bằng gì · thế nào là đạt)

### P0 — Chuẩn bị & KB (D1)
- **Làm:** đọc đề cương + KB; chốt 4 tác nhân và **mô hình tồn kho theo cá thể (serial)**; lập form khảo sát (Google Forms) gồm 15–20 câu; xin phỏng vấn 1–2 cửa hàng; tạo thư mục dự án + repo (Git) với các thư mục con `01_SRS`, `02_UML`, `03_CSDL`, `04_UI`, `05_UAT`, `06_BAO_CAO`.
- **Test ở đâu:** tự trả lời 10 câu hỏi tự kiểm KB; GVHD/ bạn học xác nhận phạm vi 1 câu.
- **Đo bằng gì:** KB có đủ 4 mảng, 30 câu hỏi tự kiểm đã trả lời được ≥ 25; 1 form khảo sát; 1 buổi phỏng vấn (biên bản có tên/ngày).
- **DoD:** phạm vi chốt bằng văn bản 1 trang: 4 tác nhân + danh sách chức năng Must (ghi rõ không thêm nữa).

### P1 — Khảo sát & đặc tả yêu cầu (D2–D4)
- **Làm:** tổng hợp khảo sát (3–4 phát hiện chính); vẽ **as-is → to-be**; viết **SRS**: REQ-F (mã, mô tả, tác nhân, ưu tiên MoSCoW) và REQ-N **có ngưỡng** (lịch trống ≤ 2 s/1.000 bản ghi; chatbot ≤ 5 s/lượt; phân quyền; dữ liệu cá nhân); glossary; **bảng quy tắc BR-01…BR-15** + bảng quyết định (quyết toán cọc) + **ma trận phân quyền** 4 vai trò × chức năng; bổ sung mục **bảo vệ dữ liệu cá nhân**.
- **Test ở đâu:** đối chiếu từng BR xem có test case tương ứng chưa (bảng 3 cột: BR – tình huống – test dự kiến); phát hiện mâu thuẫn bằng cách đọc chéo; **review GVHD mốc 1** cuối D4.
- **Đo bằng gì:** ≥ 25 REQ-F · ≥ 8 REQ-N có ngưỡng · ≥ 15 BR · 4/4 tác nhân có bảng quyền · 100% BR có test dự kiến.
- **DoD:** SRS v1 + bảng BR + glossary được GVHD xác nhận hướng; **phạm vi chính thức đóng băng**.

### P2 — Mô hình hóa nghiệp vụ & UML (D5–D7)
- **Làm:** Use Case tổng quát + phân rã (4 tác nhân, quan hệ Guest→Customer kế thừa) + **đặc tả chi tiết 10 use case trọng yếu** (luồng chính, rẽ nhánh, ngoại lệ, tiền/hậu điều kiện); Activity cho 4 luồng (đặt thuê & cọc; bàn giao; nhận trả & quyết toán; giặt là/bảo trì); **State machine** trang phục 5 trạng thái + đơn thuê; Class diagram mức phân tích; Sequence cho 4 luồng + luồng gọi AI Chatbot.
- **Test ở đâu:** **checklist nhất quán 8 điểm** (tên tác nhân/use case/lớp/trạng thái khớp nhau); thử "đóng vai" từng tác nhân đi qua use case; đếm use case ↔ REQ-F.
- **Đo bằng gì:** ≥ 12 use case có tên; 10 đặc tả đầy đủ (không thiếu mục nào); 4 activity; 1 state machine; 1 class diagram; 5+ sequence; 100% REQ-F Must có use case.
- **DoD:** checklist 8 điểm = 0 lỗi mức "chặn"; mỗi ngoại lệ trong KB (trùng lịch, giữ chỗ, đệm giặt là, hủy/đổi, hư hỏng/mất) có ít nhất 1 luồng ngoại lệ được mô tả.

### P3 — Thiết kế dữ liệu, AI Chatbot, kiến trúc, giao diện (D8–D10)
- **Làm:** ERD (12–16 thực thể) + lược đồ quan hệ + **từ điển dữ liệu** + ràng buộc; thiết kế **tích hợp AI Chatbot** (kiến trúc Web–Backend–dịch vụ AI, 3 phần dữ liệu tri thức, nguyên tắc lấy số liệu từ CSDL, fallback/handoff, giới hạn lượt cho Guest, log hội thoại không lưu số đo); **Component Diagram**; **wireframe/prototype** (Figma) cho 4 nhóm người dùng, có trạng thái rỗng/lỗi/loading.
- **Test ở đâu:** đối chiếu **lớp ↔ bảng** (mỗi lớp thực thể có bảng, mỗi thuộc tính có cột); đi thử prototype theo kịch bản khách mới thuê → trả đồ; kiểm tra luồng chat với 5 câu hỏi mẫu (giá? còn trống? phối đồ? hủy? ngoài phạm vi?).
- **Đo bằng gì:** ≥ 12 thực thể; từ điển dữ liệu đủ 100% cột; 0 lớp không có bảng / 0 bảng không có lớp; ≥ 12 màn hình; 1 prototype có ≥ 3 luồng bấm được; bảng kiểm chatbot 5 câu × kết quả mong đợi.
- **DoD:** ERD + từ điển dữ liệu + component + prototype được rà soát với checklist; mọi quy tắc BR ánh xạ được vào ít nhất một ràng buộc/luồng xử lý.

### P4 — Kiểm chứng, truy vết, rà soát & đóng Vòng 1 (D11–D12)
- **Làm:** viết **bộ UAT** 35–40 test case (mã TC, yêu cầu/BR, tiền điều kiện, dữ liệu, bước, kết quả mong đợi, ưu tiên; ≥ 30% ca biên/ngoại lệ); lập **ma trận truy vết** (REQ-F/BR → Use Case → Class/Bảng → Màn hình → TC); chạy **dry-run** UAT trên prototype; lập **checklist nhất quán** + biên bản tự đánh giá 0–4 (có bằng chứng); **review GVHD mốc 2**; chốt **bản đóng băng Vòng 1** (gắn nhãn `v1.0`, ghi ngày).
- **Test ở đâu:** dry-run UAT (đi theo test case trên prototype/đặc tả); đối chiếu ma trận truy vết; review GVHD.
- **Đo bằng gì:** 100% REQ-F và BR có ≥ 1 TC; 100% TC truy ngược được về yêu cầu (không thừa); 0 yêu cầu không có TC; ≥ 30% TC là biên/ngoại lệ; biên bản tự đánh giá có đủ 5 tiêu chí.
- **DoD:** bộ hồ sơ đủ 7 đầu ra (SRS, UML, CSDL, AI Chatbot, Component, UI, UAT + truy vết), GVHD xác nhận đã xem, đóng băng Vòng 1.

---

## 4. Bộ chỉ số đo lường & ngưỡng đạt (Vòng 1)

| Mã | Chỉ số | Ngưỡng đạt | Đo bằng |
|---|---|---|---|
| K1 | Yêu cầu chức năng có mã (REQ-F) | ≥ 25 | SRS |
| K2 | Yêu cầu phi chức năng có ngưỡng (REQ-N) | ≥ 8 (có con số) | SRS |
| K3 | Quy tắc nghiệp vụ (BR-xx) | ≥ 15, có bảng quyết định + ma trận quyền | Bảng BR |
| K4 | Use case có đặc tả đầy đủ | ≥ 10, không thiếu tiền/hậu điều kiện | file Use Case |
| K5 | Activity / State / Class / Sequence | ≥ 4 / 1 / 1 / 5 | thư mục 02_UML |
| K6 | Phủ yêu cầu bằng use case | 100% REQ-F Must có ≥ 1 UC | đối chiếu |
| K7 | Thực thể dữ liệu + từ điển dữ liệu | ≥ 12, 100% cột có mô tả | ERD + từ điển |
| K8 | Màn hình wireframe/prototype | ≥ 12 màn (đủ 4 vai trò), ≥ 3 luồng bấm được | Figma/PDF |
| K9 | Test case UAT | ≥ 35, ≥ 30% ca biên/ngoại lệ | file UAT |
| K10 | Ma trận truy vết | 100% REQ/BR ↔ TC, 0 yêu cầu thiếu TC | ma trận |
| K11 | Lỗi nhất quán chéo còn mở | 0 mức "chặn" | checklist 8 điểm |
| K12 | Tự đánh giá 0–4 | đủ 5 tiêu chí, mỗi mức có ≥ 1 bằng chứng | biên bản |
| K13 | Báo cáo GVHD | đúng 2 mốc (sau P1, sau P4) | biên bản |

`K13` và `K12` là hai chỉ số nhiều sinh viên bỏ quên nhưng lại quyết định điểm "Giao tiếp & thái độ" và "Trung thực".

---

## 5. Kế hoạch kiểm chứng — "test ở đâu, bằng gì"

| Tầng kiểm chứng | Làm gì | Khi nào | Bằng chứng để lại |
|---|---|---|---|
| **T1 — Tự kiểm** | Checklist nhất quán 8 điểm; đọc chéo SRS ↔ UML ↔ ERD ↔ UI | Sau mỗi pha | Phiếu checklist có ngày, dấu ✔/✘ |
| **T2 — Dry-run UAT** | Đi theo từng test case trên prototype/đặc tả để phát hiện thiếu luồng, thiếu trạng thái | D11 | File UAT + ghi chú kết quả giả lập |
| **T3 — Review chéo** | 1 bạn cùng lớp đóng vai "khách" đặt thử 3 kịch bản (đặt – trả – hủy) và 1 kịch bản chat | D10–D11 | Biên bản 30 phút (3 phát hiện) |
| **T4 — Review GVHD** | Trình bày 15 phút: phạm vi + SRS + BR (mốc 1); bộ hồ sơ + tự đánh giá (mốc 2) | Cuối P1, cuối P4 | Biên bản góp ý + bảng phản hồi |

> Với hướng BA, "test" không phải chạy mã nguồn mà là **kiểm chứng hồ sơ**: mỗi quy tắc có test case, mỗi yêu cầu có use case, mỗi sơ đồ khớp sơ đồ khác.

---

## 6. Ước lượng nguồn lực

| Công việc | Giờ | Ghi chú |
|---|---|---|
| Đọc KB + phỏng vấn/khảo sát | 5h | 1 buổi 60–90 phút + tổng hợp |
| SRS + glossary + bảng quy tắc + ma trận quyền | 12h | Phần nặng nhất của Vòng 1 |
| Use Case + đặc tả 10 UC | 8h | Viết theo mẫu, mỗi UC 30–40 phút |
| Activity + State + Class + Sequence | 8h | Dùng mẫu/PlantUML cho nhanh |
| ERD + từ điển dữ liệu | 7h | Chốt thực thể trước khi vẽ |
| Thiết kế AI Chatbot + Component | 4h | Chỉ mức khái niệm |
| Wireframe/prototype (Figma) | 7h | 12–15 màn, dùng component |
| UAT + ma trận truy vết | 7h | Làm song song từ D11 |
| Rà soát, tự đánh giá, báo cáo GVHD | 4h | 2 mốc |
| **Tổng Vòng 1** | **≈ 62h (12 ngày × 2–3h)** | Cộng Vòng 2: +15h |

**Công cụ (miễn phí):** draw.io/PlantUML · Figma free · Google Forms · GitHub/Git (repo riêng) · Markdown. *Không cần cài đặt gì thêm.*

---

## 7. Rủi ro & phòng ngừa (rút từ nhận xét đề cương ngày 20/12/2026)

| Rủi ro | Mức | Phòng ngừa ngay trong kế hoạch này |
|---|---|---|
| Phạm vi AI Chatbot mơ hồ / phình to | **Cao** | Chỉ thiết kế ở mức khái niệm: kiến trúc + 3 phần dữ liệu tri thức + nguyên tắc lấy số liệu từ CSDL + fallback + rate limit (P3, 4h). Không đi sâu kỹ thuật mô hình |
| Chưa có yêu cầu **dữ liệu cá nhân** (số đo cơ thể) | **Cao** | Đưa thành nhóm REQ-N bắt buộc ở P1 (đồng ý, phân quyền xem, thời hạn lưu, quyền xoá) + dẫn NĐ 13/2023, Luật 91/2025/QH15 |
| Chưa chốt mô hình tồn kho (cá thể vs SKU + số lượng) | **Cao** | Chốt ở P0: **theo cá thể (serial)** — đã ghi trong KB mảng A |
| Kế hoạch đề cương kéo tới 10/03/2027, trùng Tết | TB | Roadmap nén còn 2,5 tuần (26/12 → ~15/01/2027); còn thời gian dự phòng trước mốc 24/02 |
| Thiếu tài liệu tham khảo | TB | Bổ sung mục TLTK vào SRS/báo cáo ngay P1 (KB đã gợi ý 6 nguồn) |
| Không có bảng quy tắc / so sánh phương án mẫu | TB | P1 làm 15 BR + 1 bảng quyết định quyết toán cọc (đủ để chứng minh năng lực) |
| Thêm tính năng giữa chừng ("loạn bòng bong") | Cao | Quy tắc đóng băng: mọi ý mới ghi vào cột *"Vòng 2"* của sổ theo dõi; chỉ làm sau khi Vòng 1 đóng |
| Delay vì chờ khảo sát cửa hàng | TB | Nếu không gặp được: dùng Google Forms + phỏng vấn online 1 chủ cửa hàng; ghi rõ nguồn, ngày |

---

## 8. Vòng 2 — Kế hoạch nâng điểm (5 ngày, ~15h)

**Mục tiêu:** từ 5–6 điểm lên **8–9+/10** — tăng chiều sâu, không thêm phạm vi.

1. **Ngày 13:** đưa sản phẩm Vòng 1 + bộ tiêu chí cho AI rà soát (prompt ở README), lập **bảng điểm yếu → việc → ưu tiên → giờ**.
2. **Ngày 14:** bổ sung chiều sâu phân tích: mở rộng bảng quyết định (hủy/đổi lịch × hoàn cọc; hư hỏng × mất × trễ), thêm ca ngoại lệ cho 10 use case, thêm **ADR/ghi chú quyết định** (vì sao mô hình cá thể; vì sao chatbot lấy dữ liệu từ CSDL).
3. **Ngày 15:** hoàn thiện giao diện: thêm trạng thái rỗng/lỗi/loading, kiểm tra tương phản – nhãn – vùng bấm (a11y cơ bản), thêm 1 luồng prototype (luồng chat tư vấn).
4. **Ngày 16:** làm sạch truy vết & bằng chứng: ma trận 100%, cập nhật từ điển dữ liệu, bảng tự đánh giá 0–4 kèm đường dẫn bằng chứng cho từng mức.
5. **Ngày 17:** đóng gói: đọc soát toàn bộ hồ sơ theo checklist, viết mục hạn chế & hướng phát triển, làm slide/demo walkthrough 5 phút, tổng duyệt.

**Hạng mục ưu tiên Vòng 2 (chọn tối đa 5, mỗi mục phải nối được với 1 tiêu chí trong bộ tiêu chí):**
- Bảng quyết định & quy tắc ngoại lệ đầy đủ (tiêu chí Hiểu biết chuyên môn)
- State machine + mô tả điều kiện chuyển trạng thái (Chất lượng sản phẩm)
- Prototype tương tác đủ 4 vai trò, có trạng thái lỗi (Chất lượng sản phẩm / Giao tiếp)
- Ma trận truy vết 100% + UAT có ca biên (Chất lượng sản phẩm)
- Ghi chú quyết định (ADR) + tự đánh giá hạn chế (Tư duy phản biện / Trung thực)

---

## 9. Quy tắc làm việc với AI & ghi nhật ký

- Chỉ dùng AI để **mở rộng KB, gợi ý phương án, soát lỗi, viết nháp**; không bao giờ đưa vào báo cáo phần mình không hiểu.
- Mỗi lần dùng: ghi vào **Nhật ký AI** (Phụ lục A) — ngày, công cụ, mục đích, prompt chính, phần đã dùng, cách kiểm chứng, phần tự sửa.
- Với phần AI gợi ý về nghiệp vụ: **đối chiếu với bảng quy tắc và KB** trước khi giữ lại; nghi ngờ thì hỏi GVHD.
- Không dán dữ liệu cá nhân thật của khách/khảo sát vào prompt.

---

## Phụ lục A — Mẫu nhật ký AI

| Ngày | Công cụ | Mục đích | Prompt chính (tóm tắt) | Phần đã dùng | Cách kiểm chứng | Phần tự sửa |
|---|---|---|---|---|---|---|
| 26/12 | AI chat | Tạo KB | "Liệt kê kiến thức nền theo 4 mảng…" | Mục 1–5 | Tự trả lời 30 câu tự kiểm | Bỏ mục không liên quan |
| | | | | | | |

## Phụ lục B — Mẫu biên bản góp ý GVHD

| Ngày | Người góp ý | Nội dung góp ý | Mức độ | Đã sửa? (file/ngày) | Chưa sửa vì |
|---|---|---|---|---|---|
| | | | | | |

## Phụ lục C — Mẫu tự đánh giá 0–4

| Tiêu chí | Mức tự chấm | Bằng chứng (tệp/mục) | Điểm yếu còn lại | Kế hoạch sửa (Vòng 2?) |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | | | | |
| Hiểu biết chuyên môn | | | | |
| Chất lượng sản phẩm | | | | |
| Kỹ năng công cụ | | | | |
| Giao tiếp & thái độ | | | | |

---

*Kế hoạch này bám đúng 4 bước trong `thaoluan.txt`; chi tiết theo ngày xem `03_ROADMAP_PhungNgocChau_2221050388.md`.*
