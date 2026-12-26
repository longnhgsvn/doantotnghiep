# KNOWLEDGE BASE — KIẾN THỨC NỀN TẢNG CẦN NẮM

**Sinh viên:** Phùng Ngọc Châu — 2221050388 — CNPM K67B
**GVHD:** ThS. Ngô Hùng Long (CNPM, mã CB 0804-07)
**Đề tài:** Phân tích và thiết kế hệ thống quản lý dịch vụ cho thuê trang phục, phụ kiện tích hợp AI Chatbot tư vấn
**Hướng đề tài:** **Phân tích và thiết kế hệ thống — BA (Mục 2.4)** — *không lập trình, không triển khai*
**Nguồn tạo KB:** đề cương `DE_CUONG_DATN_PHUNG_NGOC_CHAU_2221050388.docx` + hỏi AI theo 4 mảng (prompt ở Phụ lục)
**Ngày lập:** 26/12/2026

> **Cách dùng file này:** đọc 1 lần từ đầu đến cuối (≈ 45 phút), sau đó mỗi ngày trước khi làm mở đúng mảng tương ứng. Không cần học thuộc — cần **trả lời được câu hỏi tự kiểm tra** ở cuối mỗi mảng. Chỗ nào chưa trả lời được thì đánh dấu `[?]` để hỏi GVHD.

---

## 0. Hồ sơ đề tài (để KB bám sát đề cương)

| Hạng mục | Nội dung |
|---|---|
| Sản phẩm của đồ án | Bộ **hồ sơ phân tích – thiết kế**: SRS (chức năng, phi chức năng, glossary), bảng quy tắc nghiệp vụ, Use Case (tổng quát, phân rã, đặc tả), Activity, Class, Sequence, ERD + lược đồ quan hệ + từ điển dữ liệu, Component Diagram, wireframe/nguyên mẫu giao diện, bộ kịch bản UAT, ma trận truy vết 100% |
| 4 nhóm tác nhân | **Khách (Guest)** — chưa đăng nhập; **Khách hàng thành viên (Customer)**; **Nhân viên cửa hàng (Staff)**; **Quản trị viên (Admin)** |
| Nghiệp vụ cốt lõi | Tư vấn chọn mẫu → kiểm tra lịch trống → giữ chỗ → đặt lịch thuê + đặt cọc → bàn giao → nhận trả → quyết toán cọc/phí phạt → giặt là/bảo trì |
| Trạng thái trang phục | Sẵn sàng → Đã đặt → Đang thuê → Giặt là → Sẵn sàng (nhánh **Bảo trì**) |
| Ngoại lệ phải xử lý | Xung đột lịch thuê, giữ chỗ tạm thời, thời gian đệm giặt là, hủy/đổi lịch, hư hỏng/mất phụ kiện |
| AI Chatbot | Tư vấn mở cho cả Guest và Customer (gợi ý phối đồ theo dáng người/sự kiện, tra mẫu còn trống); Admin quản lý **dữ liệu tri thức**; **không** tự phát triển/huấn luyện LLM |
| Pháp lý / dữ liệu cá nhân | Số đo cơ thể, số điện thoại, lịch sử thuê → cần yêu cầu bảo vệ dữ liệu cá nhân |
| Thời hạn | Đề cương: 10 tuần 11/12/2026 – 10/03/2027 → **cần đối chiếu mốc chung 24/02/2027 và tránh tuần Tết** (xem kế hoạch) |

---

## 1. Bản đồ kiến thức (4 mảng)

| Mảng | Nội dung chính | Dùng để làm gì trong đồ án | Mức cần đạt |
|---|---|---|---|
| **A. Nghiệp vụ miền** | Quy trình cửa hàng cho thuê trang phục, vòng đời đơn thuê & trạng thái trang phục, cọc – phạt – hoàn cọc, giặt là, xung đột lịch | Chương khảo sát, bảng quy tắc nghiệp vụ BR-xx, bảng quyết định | **Hiểu → Vận dụng** |
| **B. Phân tích & thiết kế (BA)** | BABOK, thu thập yêu cầu, BRD/SRS, BPMN, UML (Use Case, Activity, Sequence, Class, State), ERD & chuẩn hóa, từ điển dữ liệu, wireframe, UAT, ma trận truy vết | Toàn bộ sản phẩm của đồ án (hướng 2.4) | **Vận dụng** |
| **C. Công cụ** | draw.io / Visual Paradigm / PlantUML, Figma, Google Forms, Jira/Trello, Markdown + Git | Tạo và quản lý sản phẩm, quản lý phiên bản | **Biết → Vận dụng** |
| **D. Đặc thù đề tài** | AI Chatbot tích hợp (kiến trúc, dữ liệu tri thức, chống ảo giác, fallback), dữ liệu cá nhân (NĐ 13/2023, Luật 91/2025/QH15) | Mục thiết kế AI Chatbot, yêu cầu phi chức năng bảo mật | **Hiểu → Vận dụng** |

---

## 2. Mảng A — Nghiệp vụ cho thuê trang phục, phụ kiện

### A1. Khái niệm gốc (cần nói đúng khi bảo vệ)
- **Mẫu / SKU** (ví dụ "Áo dài lụa đỏ – mẫu AD01") và **cá thể trang phục** (serial: mỗi món có mã riêng, cùng mẫu nhưng có lịch sử thuê, tình trạng riêng).
- **Thuộc tính**: kích cỡ (S/M/L/…), màu, chất liệu, phong cách/ý tưởng sự kiện (concept), tình trạng (mới/tốt/cần vệ sinh/hư hỏng), giá thuê (theo ngày/gói), **tiền cọc**.
- **Số đo cơ thể**: các số đo cần cho việc "phối đồ theo dáng" và chọn size (chiều cao, cân nặng, vai, ngực, eo, hông, dài chân/tay) — là **dữ liệu cá nhân** (xem mảng D).
- **Thuật ngữ tiền**: cọc (đặt cọc), hoàn cọc, khấu trừ, phí trễ hạn (theo ngày), phí hư hỏng/mất phụ kiện (theo mức), phí vệ sinh.
- **Thời gian đệm giặt là (buffer)**: khoảng thời gian bắt buộc giữa hai lượt thuê của cùng một cá thể (ví dụ 1 ngày) để vệ sinh/kiểm tra.
- **Giữ chỗ tạm thời (hold)**: khóa mềm một cá thể trong X phút khi khách đang trong bước đặt, tự nhả nếu quá hạn.

### A2. Vòng đời một đơn thuê (as-is → to-be)
```
[Khách hỏi/tư vấn] → [Kiểm tra lịch trống] → [Giữ chỗ] → [Xác nhận đơn + cọc]
→ [Chuẩn bị hàng: giặt là/kiểm tra] → [Bàn giao: kiểm tra tình trạng + biên bản]
→ [Khách sử dụng] → [Nhận trả: đối chiếu, tính phí phát sinh, quyết toán cọc]
→ [Giặt là] → [Đóng đơn]
```
- **As-is** (hiện trạng): sổ giấy/bảng tính, ghi tay lịch, dễ trùng lịch, khó tính cọc–phạt, khó tra mẫu còn trống.
- **To-be** (đề xuất): lịch trống theo cá thể, giữ chỗ có hạn, đơn có trạng thái, quyết toán tự động theo bảng giá phạt, báo cáo.

### A3. Trigram trạng thái trang phục (state machine)

| Trạng thái | Ý nghĩa | Chuyển sang khi |
|---|---|---|
| **Sẵn sàng** | Có thể cho thuê | Đặt / giữ chỗ thành công → **Đã đặt**; chuyển sửa chữa → **Bảo trì** |
| **Đã đặt** | Gắn với một đơn/giữ chỗ | Bàn giao → **Đang thuê**; hủy đơn → **Sẵn sàng** |
| **Đang thuê** | Khách đang giữ | Nhận trả → **Giặt là** |
| **Giặt là** | Vệ sinh/kiểm tra sau thuê | Xong → **Sẵn sàng**; phát hiện hỏng → **Bảo trì** |
| **Bảo trì** | Không cho thuê được | Sửa xong → **Sẵn sàng** |

> Nguyên tắc thiết kế: **cùng lúc một cá thể chỉ ở một trạng thái hợp lệ**; mọi chuyển trạng thái phải có điều kiện và người thực hiện (Staff/Admin) + ghi vết.

### A4. Quan hệ đơn – trang phục – lịch
- Một **đơn thuê** gồm nhiều **dòng đơn** (mỗi dòng gắn một cá thể hoặc một SKU + size); một cá thể không thể nằm trong hai đơn có khoảng thời gian giao nhau (tính cả đệm giặt là).
- **Quan hệ với lịch trống**: lịch trống = cá thể ở trạng thái *Sẵn sàng* và không nằm trong khoảng [nhận, trả + đệm] của đơn/giữ chỗ nào.
- **Giá**: giá theo ngày × số ngày, có thể khác theo gói/combo; cần chốt **đơn giá tại thời điểm đặt** (đổi bảng giá không làm sai đơn cũ).

### A5. Các quy tắc đề cương đã nêu — cần chốt thành quy tắc có mã
| Nhóm | Câu hỏi phải trả lời để chốt quy tắc |
|---|---|
| Giữ chỗ | Giữ bao lâu? Tối đa mấy cá thể/lần? Quá hạn ai hủy? |
| Trùng lịch | Chồng lấn tính thế nào (khoảng đóng/mở)? Xử lý khi hai yêu cầu cùng lúc? |
| Đệm giặt là | Mặc định bao lâu? Khác nhau theo loại trang phục không? |
| Hủy / đổi lịch | Trước bao nhiêu giờ được hủy? Hoàn cọc bao nhiêu %? Đổi lịch mấy lần? |
| Trả muộn | Tính phí theo ngày hay theo giờ? Mốc bắt đầu tính? |
| Hư hỏng / mất | Bảng mức phí; ai xác định; khách có quyền khiếu nại? |
| Cọc | Tỷ lệ cọc (theo % tiền thuê?); hoàn cọc thế nào khi có phí phát sinh? |
| Quyền | Ai được tạo đơn, duyệt, bàn giao, nhận trả, khóa bảo trì, xem số đo? |

### A6. Tự kiểm tra mảng A (trả lời không cần mở tài liệu)
1. Phân biệt "mẫu" và "cá thể trang phục". Vì sao lịch thuê phải gắn với cá thể?
2. Kể 5 trạng thái trang phục và điều kiện chuyển trạng thái. Trạng thái nào không cho thuê?
3. Vì sao phải có thời gian đệm giặt là? Nếu bỏ đệm thì hệ quả gì?
4. Một khách đặt áo cho ngày 10/1–12/1, khách khác hỏi thuê ngày 12/1. Có cho thuê được không? Vì sao?
5. Tổng tiền của một đơn thuê gồm những khoản nào? Khoản nào phát sinh sau khi trả đồ?
6. Ai được xem số đo cơ thể của khách? Ai được khóa một trang phục để bảo trì?

---

## 3. Mảng B — Phân tích & thiết kế hệ thống (BA)

### B1. Vai trò BA và BABOK (biết để trả lời "em dùng phương pháp gì")
- BA **không phải** người viết code: BA làm rõ vấn đề, yêu cầu, quy trình, dữ liệu, giao diện để đội phát triển làm đúng.
- 6 miền kiến thức BABOK (chỉ cần nắm ý): lập kế hoạch & giám sát BA · thu thập yêu cầu & cộng tác · quản lý vòng đời yêu cầu · phân tích chiến lược · phân tích & định nghĩa yêu cầu · đánh giá giải pháp.
- Trong đồ án: **thu thập → phân tích → đặc tả → mô hình hóa → thiết kế → kiểm chứng (UAT, truy vết)**.

### B2. Thu thập yêu cầu (elicitation)
- **Phỏng vấn** (bán cấu trúc): câu hỏi mở, hỏi "tại sao" 5 lần; ghi biên bản có người trả lời + ngày.
- **Quan sát** quy trình tại cửa hàng (nhận đồ, kiểm tra, ghi sổ); **khảo sát** bằng Google Forms (nếu khó gặp trực tiếp); **workshop**; **phân tích tài liệu** (sổ sách, bảng giá, quy định của cửa hàng).
- **Bản đồ bên liên quan**: chủ cửa hàng, nhân viên, khách; mỗi bên quan tâm gì / lo gì.
- **20 câu hỏi mẫu cho chủ cửa hàng**: quy trình 1 đơn thuê gồm mấy bước; ai làm; ghi chép ở đâu; bao nhiêu mẫu/món; lỗi trùng lịch xảy ra thế nào; cọc bao nhiêu %; trả muộn xử lý sao; hư hỏng/mất phạt thế nào; giặt là mất bao lâu; khách hỏi tư vấn qua đâu; ai quyết định duyệt đơn; hủy/đổi lịch; báo cáo doanh thu gồm gì; phần nào đang mất thời gian nhất…

### B3. Yêu cầu chức năng – phi chức năng – đặc tả
- **REQ-F (chức năng)**: hệ thống *làm gì* — viết dạng "Hệ thống cho phép [tác nhân] [làm gì] [với điều kiện gì]". Có mã `REQ-F01…`, mô tả, tác nhân, ưu tiên (MoSCoW).
- **REQ-N (phi chức năng)**: chất lượng — hiệu năng (thời gian phản hồi), bảo mật, khả dụng, dễ dùng, tương thích, dễ bảo trì, **phải có ngưỡng đo được** (ví dụ: tra cứu lịch trống ≤ 2 s với 1.000 bản ghi; phản hồi chatbot ≤ 5 s).
- **Tiêu chí nghiệm thu (acceptance criteria)**: điều kiện để coi yêu cầu đạt — dạng `Given … When … Then …`.
- **Bảng thuật ngữ (glossary)**: mỗi thuật ngữ 1 dòng định nghĩa — tránh mỗi sơ đồ hiểu một kiểu.
- Phân loại theo ưu tiên: **Must / Should / Could / Won't** (MoSCoW).

### B4. Mô hình hóa quy trình (as-is / to-be)
- Sơ đồ **as-is** (hiện trạng) và **to-be** (đề xuất) cho vòng đời đơn thuê, có vai trò (swimlane) và ngoại lệ.
- BPMN cơ bản: pool/lane, activity, gateway (XOR: một nhánh; AND: song song), event start/end, message flow. Nếu chỉ dùng UML thì dùng Activity Diagram có swimlane — nhưng phải **nhất quán một kiểu ký hiệu**.

### B5. UML — những ký hiệu cần dùng đúng
| Sơ đồ | Khái niệm phải nhớ | Lỗi hay gặp |
|---|---|---|
| **Use Case** | actor, system boundary, **include** (bắt buộc gọi), **extend** (mở rộng có điều kiện), generalization giữa actor | Nhầm include/extend; vẽ luồng tuần tự trong use case; tên use case là "Quản lý…" thay vì "động từ + đối tượng" |
| **Đặc tả Use Case** | mã, tên, tác nhân, mô tả, tiền điều kiện, hậu điều kiện, **luồng chính**, **luồng rẽ nhánh**, **luồng ngoại lệ** | Thiếu ngoại lệ; không có hậu điều kiện; 1 use case gộp quá nhiều chức năng |
| **Activity** | node bắt đầu/kết thúc, decision/merge, fork/join, swimlane theo vai trò | Thiếu nhánh lỗi; thiếu vai trò |
| **Sequence** | lifeline (actor, giao diện, xử lý, CSDL), message đồng bộ/bất đồng bộ, return, khung **alt/opt/loop** | Vẽ theo thời gian thực tế thay vì thứ tự thông điệp; thiếu return |
| **Class (mức phân tích)** | lớp thực thể, thuộc tính, phương thức, quan hệ: kết hợp, tổng hợp, thành phần, phụ thuộc, kế thừa; bội số (1, 0..*, 1..*) | Đưa cột khóa ngoại vào lớp như dữ liệu thừa; bội số sai |
| **State machine** | state, transition, event, guard, action | Trùng trạng thái "Sẵn sàng" với "Đã đặt"; thiếu điều kiện chuyển |

### B6. Quy tắc nghiệp vụ (business rules)
- Viết thành bảng: `Mã BR | Tình huống | Quy tắc xử lý | Ngoại lệ | Mức (Must/Should) | Test case`.
- **Bảng quyết định (decision table)**: khi kết quả phụ thuộc nhiều điều kiện (ví dụ: quá hạn × hư hỏng × mất phụ kiện → mức phí/hoàn cọc). Cột = điều kiện; mỗi dòng = tổ hợp; ghi hành động. Kiểm tổ hợp đủ và không mâu thuẫn.
- **Ma trận phân quyền**: hàng = chức năng, cột = 4 vai trò, ô = C/R/U/D hoặc ✔/✘. Dùng cho BR phân quyền và để kiểm tra use case có đúng tác nhân không.

### B7. Dữ liệu: ERD, chuẩn hóa, từ điển dữ liệu
- Thực thể chính dự kiến: Người dùng (Guest là khách vãng lai không có tài khoản / Customer có tài khoản / Staff / Admin), Hồ sơ khách (số đo), Trang phục (cá thể) – Mẫu (SKU) – Danh mục – Phụ kiện, Đơn thuê – Dòng đơn, Giữ chỗ, Bảng giá, Thanh toán/Cọc, Phí phát sinh, Đánh giá, Dữ liệu tri thức Chatbot, Hội thoại (log), Bảo trì/Giặt là, Thông báo, Nhật ký thao tác.
- **Khóa**: khóa chính (PK) đại diện duy nhất; khóa ngoại (FK) liên kết; **ràng buộc**: UNIQUE (serial trang phục), CHECK (trạng thái hợp lệ), NOT NULL; ràng buộc nghiệp vụ (không trùng lịch) → diễn đạt bằng quy tắc + (nếu có CSDL) bằng chỉ mục/bảng giữ chỗ.
- **Chuẩn hóa**: 1NF (giá trị nguyên tử), 2NF (phụ thuộc đầy đủ vào khóa), 3NF (không phụ thuộc bắc cầu). Chỉ **phi chuẩn hóa có chủ đích** khi cần và nói rõ lý do.
- **Từ điển dữ liệu**: mỗi bảng gồm tên bảng, mô tả, tên trường, kiểu, ràng buộc, nguồn/ghi chú.
- **ERD** vẽ theo chuẩn (chân gà / crow's foot hoặc UML class): thể hiện thực thể, thuộc tính khóa, bội số.

### B8. Giao diện: wireframe → prototype
- **Wireframe** (khung xám, bố cục, không màu/ảnh chi tiết) → **mockup** (màu, chữ, trạng thái) → **prototype tương tác** (Figma: bấm chuyển màn hình, có trạng thái loading / rỗng / lỗi).
- Nguyên tắc: phân cấp thông tin; nhất quán nhãn; phản hồi trạng thái hệ thống; báo lỗi nhập liệu tại chỗ; **mobile-first cho khu khách** (điện thoại); vùng bấm ≥ 44 px; tương phản màu đủ; nhãn rõ cho trường số đo; không đưa số liệu không cần thiết lên màn hình.
- Phủ **4 nhóm người dùng**: khách vãng lai (xem danh mục, lọc, kiểm tra lịch, chat thử) · khách thành viên (số đo, giỏ, đặt, thanh toán cọc, lịch sử) · nhân viên (bàn giao, nhận trả, quyết toán, đổi trạng thái) · quản trị (danh mục, giá, khuyến mãi, dữ liệu chatbot, thống kê).

### B9. Kiểm chứng thiết kế
- **Ma trận truy vết**: mỗi yêu cầu (REQ/BR) → use case → lớp/bảng dữ liệu → màn hình → test case. Yêu cầu không có test case = thiếu; test case không gắn yêu cầu = thừa.
- **UAT test case**: mã `TC-xx`, tên, yêu cầu/quy tắc liên quan, tiền điều kiện, dữ liệu, các bước, **kết quả mong đợi**, mức ưu tiên, người thực hiện. Có **ca biên** và **ca ngoại lệ** (≥ 30%).
- **Checklist nhất quán chéo** (kiểm sau mỗi pha): tên tác nhân giống nhau ở mọi sơ đồ; tên use case trùng với đặc tả; mã REQ/BR xuất hiện đủ trong bảng quy tắc và test case; tên lớp ↔ bảng trong ERD; thuộc tính lớp ↔ cột dữ liệu; trạng thái trong state machine ↔ trạng thái trong CSDL/màn hình; phân quyền ↔ ma trận quyền; mỗi yêu cầu ưu tiên cao có ≥ 1 test case.

### B10. Tự kiểm tra mảng B
1. Phân biệt include và extend; cho ví dụ trong đề tài của em.
2. Một Use Case đặc tả đầy đủ cần những mục nào? Vì sao cần tiền/hậu điều kiện?
3. Khi nào dùng bảng quyết định thay vì mô tả bằng văn xuôi?
4. 1NF/2NF/3NF khác nhau ở đâu? Cho một ví dụ vi phạm 3NF và cách sửa.
5. Ma trận truy vết dùng để làm gì? Nếu 1 yêu cầu không có test case thì sao?
6. Vì sao wireframe phải có trạng thái rỗng/lỗi, không chỉ trạng thái có dữ liệu?

---

## 4. Mảng C — Công cụ & kỹ thuật

| Việc | Công cụ | Ghi chú dùng đúng |
|---|---|---|
| Vẽ UML / ERD | draw.io (diagrams.net), Visual Paradigm, PlantUML/Mermaid | Lưu file nguồn `.drawio`/`.puml` vào thư mục dự án; đặt tên có phiên bản |
| Wireframe / prototype | Figma (gói miễn phí) | Dùng component cho nút/ô nhập; tạo link prototype cho 3–4 luồng chính; xuất PDF/PNG đính báo cáo |
| Khảo sát | Google Forms | Câu hỏi ngắn, có 1–2 câu mở; xuất kết quả kèm ngày |
| Quản lý công việc | Trello / GitHub Projects / Jira | Thẻ theo pha & ngày, cột To do – Doing – Done; dùng để chứng minh tiến độ |
| Tài liệu | Markdown + Git (hoặc Google Docs) | Mỗi sản phẩm 1 file; commit theo mốc; không sửa đè mất bản cũ |
| Nhất quán chéo | Checklist 8 điểm (B9) | Chạy sau mỗi pha, ghi biên bản |

---

## 5. Mảng D — Đặc thù đề tài: AI Chatbot & dữ liệu cá nhân

### D1. AI Chatbot: ba cách làm (phải biết để chọn)
| Cách | Ưu | Nhược | Dùng khi |
|---|---|---|---|
| **Rule-based** (cây quyết định / kịch bản) | Kiểm soát 100%, không tốn phí, không bịa | Cứng, khó hiểu câu hỏi tự do | Câu hỏi thường gặp, luồng cố định |
| **LLM (gọi API)** | Hiểu câu hỏi tự do, tư vấn linh hoạt | Có thể "bịa" (hallucination), tốn phí, phụ thuộc mạng | Tư vấn phối đồ, hỏi đáp mở |
| **Kết hợp (khuyến nghị)** | LLM trả lời + số liệu lấy từ CSDL qua backend | Phức tạp hơn khi thiết kế | Đề tài này |

### D2. Thiết kế tích hợp (mức khái niệm — đủ cho hướng BA)
```
Người dùng (Guest/Customer) ⇄[Web]⇄ Backend ⇄ CSDL (mẫu, size, giá, tồn, lịch trống)
                                    ⇅
                         Dịch vụ AI (LLM API hoặc mô phỏng)
```
- **Dữ liệu tri thức** gồm 3 phần: (a) danh mục ý định / câu hỏi thường gặp; (b) dữ liệu mẫu – size – giá – tồn kho **lấy từ CSDL**; (c) quy tắc phối đồ theo dáng người / sự kiện do **Admin cấu hình**.
- **Luồng**: khách hỏi → backend gom ngữ cảnh + dữ liệu → gọi dịch vụ AI → trả lời + gợi ý (kèm mẫu còn trống) → khách có thể bấm sang màn hình chi tiết/đặt.
- **Nguyên tắc chống "ảo giác"**: mọi con số (giá, tồn kho, lịch trống) lấy từ CSDL; không hứa giảm giá; câu trả lời là **tham khảo**, không thay nhân viên; khi thiếu dữ liệu/không chắc → hiện câu trả lời mẫu + chuyển nhân viên.
- **Vận hành**: lưu lịch sử hội thoại (không lưu số đo cơ thể), giới hạn số lượt/phút cho Guest, ghi nhận chi phí mỗi lượt gọi AI.

### D3. Dữ liệu cá nhân và pháp luật
- Dữ liệu cá nhân trong đề tài: **số đo cơ thể**, họ tên, số điện thoại, lịch sử thuê, hội thoại.
- Nguyên tắc cần đưa vào SRS:
  1. **Đồng ý** khi tạo hồ sơ/đo (nói rõ mục đích, ai xem, lưu bao lâu).
  2. **Tối thiểu hóa**: chỉ thu trường cần dùng; tên/SĐT có thể tùy chọn.
  3. **Phân quyền xem**: chỉ chủ hồ sơ và nhân viên phụ trách đơn; Admin không xem số đo mặc định.
  4. **Thời hạn lưu** + cơ chế xóa/ẩn danh; quyền yêu cầu xóa của khách.
  5. **Che thông tin** khi trích xuất báo cáo/ảnh minh chứng.
- Văn bản cần trích dẫn trong báo cáo: **Nghị định 13/2023/NĐ-CP** và **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** (hiệu lực 01/01/2026) cùng văn bản hướng dẫn hiện hành — **đối chiếu số hiệu, ngày hiệu lực trước khi nộp**.

### D4. Tự kiểm tra mảng D
1. Vì sao chatbot phải lấy giá và lịch trống từ CSDL thay vì để LLM tự nói?
2. Khi chatbot không chắc câu trả lời thì luồng xử lý thế nào?
3. Số đo cơ thể là dữ liệu gì? Cần xin đồng ý khi nào và ai được xem?
4. Kể 3 giới hạn cần đặt cho tính năng chat của Khách vãng lai.

---

## 6. Bộ câu hỏi phản biện thường gặp (chuẩn bị trước, trả lời 2–3 câu)

1. Vì sao quản lý lịch theo **cá thể trang phục** mà không theo mã hàng + số lượng?
2. Nếu hai khách cùng giữ chỗ một chiếc áo duy nhất cho cùng ngày thì hệ thống xử lý thế nào?
3. "Thời gian đệm giặt là" đặt ở đâu trong mô hình dữ liệu và quy tắc nào?
4. Khách trả muộn 1 ngày và làm hỏng phụ kiện — quyết toán cọc thế nào? (bảng quyết định)
5. Số đo cơ thể là dữ liệu cá nhân — em bảo vệ thế nào? Căn cứ pháp lý nào?
6. AI Chatbot lấy dữ liệu từ đâu để tư vấn? Làm sao ngăn chatbot bịa giá/lịch trống?
7. Khi Chatbot không trả lời được thì chuyển cho ai?
8. Vì sao chọn hướng phân tích – thiết kế mà không lập trình? Sản phẩm bàn giao là gì?
9. Em kiểm chứng tính nhất quán giữa các sơ đồ bằng cách nào?
10. Ma trận truy vết của em chứng minh điều gì?

---

## 7. Checklist tự đánh giá mức hiểu (đánh dấu khi trả lời được không cần xem tài liệu)

- [ ] Giải thích được vòng đời một đơn thuê từ đầu đến cuối bằng lời của mình
- [ ] Vẽ được state machine 5 trạng thái của trang phục và nêu điều kiện chuyển
- [ ] Nêu được 8–10 quy tắc nghiệp vụ kèm mã BR và ngoại lệ
- [ ] Phân biệt include/extend; biết 1 đặc tả Use Case gồm những mục gì
- [ ] Biết khi nào cần bảng quyết định và cách lập
- [ ] Phân biệt 1NF/2NF/3NF và sửa được một ví dụ vi phạm
- [ ] Nêu được 6 thành phần của bản đồ tri thức Chatbot và nguyên tắc chống ảo giác
- [ ] Nêu được 4 nguyên tắc xử lý dữ liệu cá nhân + 2 văn bản pháp lý
- [ ] Trả lời được 10 câu hỏi phản biện ở mục 6 mà không cần mở file
- [ ] Biết 3 công cụ em sẽ dùng (vẽ UML/ERD, wireframe, quản lý công việc)

> Chưa tick được mục nào → ghi `[?]` và đưa vào câu hỏi cho GVHD trong buổi báo cáo gần nhất.

---

## 8. Tài liệu tham khảo nên đọc (chọn lọc, không cần đọc hết)

1. IIBA, *A Guide to the Business Analysis Body of Knowledge (BABOK)* — đọc phần tổng quan 6 miền kiến thức.
2. Object Management Group, *UML 2.5 Specification* (hoặc tài liệu nhập môn UML có hình minh họa).
3. ISO/IEC/IEEE 29148 — *Requirements Engineering* (khái niệm yêu cầu tốt, SRS).
4. Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân; Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15.
5. Tài liệu công cụ: draw.io docs, Figma help center, Google Forms help.
6. Bộ tiêu chí đánh giá ĐATN CNPM (Mục 2.4 và 3.1): <https://github.com/longnhgsvn/graduation-project-evaluation-criteria>

---

## Phụ lục — Prompt đã dùng để tạo KB này (ghi vào nhật ký AI)

```
"Đây là đề cương đồ án tốt nghiệp của tôi: [DE_CUONG_DATN_PHUNG_NGOC_CHAU_2221050388.docx].
Hãy: (a) xác định hướng đề tài (full-stack / BA / Test / nghiên cứu) và trọng tâm;
(b) liệt kê kiến thức nền tảng cần nắm theo 4 mảng: nghiệp vụ miền, phân tích–thiết kế,
công nghệ–công cụ, đặc thù đề tài; (c) mỗi mục ghi: dùng ở đâu trong đồ án, mức cần đạt
(biết / hiểu / vận dụng), câu hỏi tự kiểm tra. Trình bày bảng Markdown, tiếng Việt,
không viết chung chung; chỉ rõ chỗ đề cương còn thiếu để tôi bổ sung."
```

*Câu hỏi theo ngày và prompt từng pha: xem `03_ROADMAP_PhungNgocChau_2221050388.md`.*
