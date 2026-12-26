# ROADMAP CHI TIẾT — VÒNG 1 (12 NGÀY) & VÒNG 2 (5 NGÀY)

**Sinh viên:** Phùng Ngọc Châu — 2221050388 — CNPM K67B · **GVHD:** ThS. Ngô Hùng Long (0804-07)
**Đề tài:** Phân tích và thiết kế hệ thống quản lý dịch vụ cho thuê trang phục, phụ kiện tích hợp AI Chatbot tư vấn (BA — Mục 2.4)
**Bắt đầu:** 26/12/2026 · **Ngày gợi ý** (nghỉ CN 01/01/2027; có thể dịch chuyển nếu GVHD hẹn khác)

> **Cách dùng:** mỗi ngày mở đúng 1 khối, làm xong thì tick `[x]`; trượt ngày nào thì dồn vào ngày đệm gần nhất — **không cộng thêm việc** (giữ nguyên phạm vi). Cột "Kiểm chứng" là điều kiện để coi ngày đó đã xong.

---

## VÒNG 1 — Bản đạt mức 5–6 điểm (12 ngày)

| Ngày | Việc chính | Sản phẩm (nộp/lưu) | Kiểm chứng (đạt khi) |
|---|---|---|---|
| **D1** — 26/12 | Đọc KB; chốt 4 tác nhân + **mô hình tồn kho theo cá thể**; tạo cấu trúc thư mục + repo; lập Google Forms khảo sát (15–20 câu); liên hệ 1–2 cửa hàng | KB đã đọc; file `00_PHAM_VI_v1.md` (1 trang); link form khảo sát | Trả lời được ≥ 25/30 câu tự kiểm KB; phạm vi có chữ ký/xác nhận của GVHD (tin nhắn/email) |
| **D2** — 28/12 | Phỏng vấn/khảo sát cửa hàng; tổng hợp khảo sát (3–4 phát hiện); vẽ **as-is → to-be** vòng đời đơn thuê | Biên bản phỏng vấn (tên, ngày, giờ); bảng tổng hợp khảo sát; 2 sơ đồ as-is/to-be | Có ≥ 1 biên bản thật; as-is và to-be nêu đủ vai trò và bước |
| **D3** — 29/12 | Viết **SRS** phần chức năng: REQ-F01… (≥25, có tác nhân, ưu tiên MoSCoW); **glossary** | `SRS_v1.md` (mục 1–3) | ≥ 25 REQ-F; mỗi REQ-F có mã, tác nhân, ưu tiên; glossary ≥ 20 thuật ngữ |
| **D4** — 30/12 | Viết **SRS** phi chức năng có ngưỡng (≥8); **bảng quy tắc BR-01…BR-15**; bảng quyết định quyết toán cọc; **ma trận phân quyền** 4 vai trò; mục **dữ liệu cá nhân**; **Review GVHD mốc 1** | `SRS_v1.md` hoàn chỉnh + `BANG_QUY_TAC.md` + `MA_TRAN_QUYEN.md` + biên bản GVHD | ≥ 8 REQ-N có con số; ≥ 15 BR; mỗi BR có test dự kiến; 4/4 vai trò trong ma trận quyền; GVHD xác nhận hướng → **đóng băng phạm vi** |
| **D5** — 31/12 | Use Case tổng quát + phân rã (4 tác nhân, Guest→Customer kế thừa); bắt đầu đặc tả use case trọng yếu | `02_UML/UC_tongquat.png` + `UC_phanra.png` + `UseCase_dacta.md` (≥ 5 UC) | 100% REQ-F Must có use case; mỗi UC đặc tả có tiền/hậu điều kiện, luồng chính, rẽ nhánh, ngoại lệ |
| **D6** — 02/01 | Hoàn thành đặc tả 10 use case; **Activity Diagram** 4 luồng (đặt thuê & cọc; bàn giao; nhận trả & quyết toán; giặt là/bảo trì) | `UseCase_dacta.md` (10 UC) + 4 file Activity | 10 đặc tả đủ mục; mỗi activity có swimlane theo vai trò và nhánh lỗi |
| **D7** — 04/01 | **State machine** trang phục (5 trạng thái) + trạng thái đơn thuê; **Class diagram** mức phân tích; **Sequence** 4 luồng + luồng chat AI | `State_trangphuc.png`, `Class.png`, 5 file Sequence | State machine có điều kiện chuyển cho từng mũi tên; class có bội số; sequence có alt/opt cho ngoại lệ |
| **D8** — 05/01 | **ERD** (≥12 thực thể) + lược đồ quan hệ + **từ điển dữ liệu** + ràng buộc (UNIQUE serial, CHECK trạng thái, luật không trùng lịch) | `03_CSDL/ERD.png`, `LuocDoQuanHe.md`, `TuDienDuLieu.md` | 100% cột có mô tả; 12 thực thể khớp class; mỗi bảng có PK/FK; ràng buộc trùng lịch được diễn đạt rõ |
| **D9** — 06/01 | **Thiết kế tích hợp AI Chatbot**: kiến trúc Web–Backend–dịch vụ AI; 3 phần dữ liệu tri thức; nguyên tắc lấy số liệu từ CSDL; fallback & chuyển nhân viên; giới hạn lượt cho Guest; log hội thoại; luồng chat (activity/sequence) | `04_AI_CHATBOT/ThietKe_TichHopAI.md` + sơ đồ luồng chat + bảng kiểm 5 câu hỏi mẫu | Trả lời được 5 câu hỏi mẫu (giá, lịch trống, phối đồ, hủy, ngoài phạm vi) với kết quả mong đợi rõ; không có chỗ nào để AI tự bịa số liệu |
| **D10** — 07/01 | **Component Diagram**; **wireframe/prototype** Figma cho 4 nhóm người dùng (≥12 màn), có trạng thái rỗng/lỗi/loading; review chéo 30 phút với 1 bạn | `Component.png`, link/file prototype + ảnh chụp từng màn, biên bản review chéo | ≥ 12 màn phủ 4 vai trò; ≥ 3 luồng bấm được; có trạng thái rỗng/lỗi; biên bản ghi ≥ 3 phát hiện |
| **D11** — 08/01 | **Bộ UAT** 35–40 test case (≥30% ca biên/ngoại lệ); **ma trận truy vết** (REQ/BR → UC → lớp/bảng → màn hình → TC); **dry-run** UAT trên prototype | `05_UAT/UAT_TestCases.md`, `MaTranTruyVet.md`, ghi chú kết quả dry-run | 100% REQ-F & BR có ≥1 TC; 0 TC thừa; ≥ 30% TC biên/ngoại lệ; mỗi TC có dữ liệu + kết quả mong đợi |
| **D12** — 09/01 | **Checklist nhất quán 8 điểm**; **biên bản tự đánh giá 0–4** kèm bằng chứng; **Review GVHD mốc 2**; chốt **bản đóng băng Vòng 1** (nhãn `v1.0`, ngày) | `06_BAO_CAO/ChecklistNhatQuan.md`, `TuDanhGia_0-4.md`, biên bản GVHD, thẻ tag `v1.0` | 0 lỗi nhất quán mức chặn; đủ 5 tiêu chí tự đánh giá có đường dẫn bằng chứng; GVHD đã xem bản Vòng 1 |

**Ngày đệm (chưa tính lịch):** nếu trượt, dùng 10/01/2027 hoặc tối đa 1–2 ngày — vẫn phải xong Vòng 1 **trước 15/01/2027**.

### Mốc báo cáo GVHD (bắt buộc)

| Mốc | Khi nào | Nội dung gửi | Thời lượng đề nghị |
|---|---|---|---|
| **Mốc 1** | Cuối D4 | Phạm vi chốt + SRS v1 (REQ-F/REQ-N) + bảng BR + ma trận quyền + 3 câu hỏi | 20 phút |
| **Mốc 2** | Cuối D12 | Bộ hồ sơ Vòng 1 + ma trận truy vết + tự đánh giá + 3 câu hỏi | 20 phút |

---

## VÒNG 2 — Nâng điểm lên 8–9+ (5 ngày)

> Chỉ bắt đầu khi Vòng 1 đã đóng băng. Không mở thêm phạm vi — chỉ làm sâu hơn theo bảng ưu tiên lập ở D13.

| Ngày | Việc chính | Sản phẩm | Kiểm chứng (đạt khi) |
|---|---|---|---|
| **D13** — 11/01 | Đưa hồ sơ Vòng 1 + bộ tiêu chí cho AI rà soát; lập **bảng điểm yếu → việc → ưu tiên → giờ** (tối đa 5 hạng mục) | `06_BAO_CAO/DiemYeu_Vong2.md` | Mỗi tiêu chí 5 nhóm có ≥1 nhận xét kèm bằng chứng; 5 việc có ước lượng giờ |
| **D14** — 12/01 | Bổ sung chiều sâu **quy tắc & ngoại lệ**: bảng quyết định hủy/đổi lịch × hoàn cọc, hư hỏng × mất × trễ; thêm ca ngoại lệ cho 10 use case; viết **ADR/ghi chú quyết định** (mô hình cá thể; chatbot lấy dữ liệu từ CSDL) | `BANG_QUY_TAC_v2.md`, `UseCase_dacta_v2.md`, `ADR.md` | ≥ 3 bảng quyết định mới; mỗi use case có ≥ 2 ngoại lệ; ≥ 3 ADR ngắn |
| **D15** — 13/01 | Hoàn thiện **giao diện**: trạng thái rỗng/lỗi/loading, tương phản – nhãn – vùng bấm (a11y cơ bản), thêm luồng prototype **chat tư vấn** | Prototype v2 + ảnh chụp | Đủ trạng thái cho 5 màn chính; 4 nhóm vai trò đều có luồng bấm; luồng chat bấm được |
| **D16** — 14/01 | Làm sạch **truy vết & bằng chứng**: ma trận 100%, cập nhật từ điển dữ liệu, bảng tự đánh giá 0–4 với đường dẫn bằng chứng từng mức | `MaTranTruyVet_v2.md`, `TuDanhGia_0-4_v2.md` | 100% REQ/BR ↔ TC; mỗi ô tự đánh giá có ≥1 đường dẫn tệp |
| **D17** — 15/01 | Đọc soát toàn bộ theo checklist; viết **hạn chế & hướng phát triển**; slide + kịch bản demo walkthrough 5 phút; tổng duyệt | Bộ hồ sơ v2.0 + slide | Checklist = 100%; trả lời được 10 câu phản biện (mục 6 của KB) không cần mở tài liệu |

---

## Checklist đóng Vòng 1 (tick khi xong cả 12 ngày)

- [ ] Phạm vi 1 trang được GVHD xác nhận; không thêm chức năng sau D4
- [ ] SRS: ≥ 25 REQ-F, ≥ 8 REQ-N có ngưỡng, glossary ≥ 20 thuật ngữ
- [ ] ≥ 15 quy tắc BR + 1 bảng quyết định + ma trận phân quyền 4 vai trò
- [ ] Use Case tổng quát + phân rã + 10 đặc tả đầy đủ
- [ ] 4 Activity + 1 State machine + 1 Class + ≥ 5 Sequence
- [ ] ERD ≥ 12 thực thể + lược đồ quan hệ + từ điển dữ liệu đầy đủ
- [ ] Thiết kế tích hợp AI Chatbot (kiến trúc, dữ liệu tri thức, chống ảo giác, fallback, giới hạn)
- [ ] Component Diagram + ≥ 12 màn wireframe + prototype ≥ 3 luồng
- [ ] Bộ UAT ≥ 35 TC (≥ 30% biên/ngoại lệ) + ma trận truy vết 100%
- [ ] Checklist nhất quán = 0 lỗi mức chặn; tự đánh giá 0–4 có bằng chứng
- [ ] Biên bản GVHD mốc 1 và mốc 2; nhật ký AI đã ghi

## Checklist đóng Vòng 2

- [ ] Bảng điểm yếu Vòng 2 có ≥ 5 việc, có ước lượng, đã làm xong
- [ ] Bảng quyết định & ADR bổ sung; use case có ngoại lệ sâu hơn
- [ ] Prototype v2 có trạng thái đầy đủ + luồng chat
- [ ] Ma trận truy vết & tự đánh giá cập nhật; hồ sơ gắn nhãn v2.0

---

## Phụ lục A — Prompt AI theo ngày (dán cùng tệp/đoạn liên quan)

| Ngày | Prompt |
|---|---|
| D1 | "Từ đề cương này, kiểm tra giúp tôi 4 tác nhân và phạm vi chức năng Must; chỉ ra chỗ còn thiếu/sai" |
| D2 | "Từ ghi chép phỏng vấn sau, tóm tắt 3–4 phát hiện chính và đề xuất sơ đồ as-is/to-be dạng Mermaid hoặc mô tả bước" |
| D3–D4 | "Soát SRS dưới đây: yêu cầu nào chưa đo được? REQ-F nào mơ hồ? BR nào thiếu ngoại lệ? Trả về bảng: mã – vấn đề – đề xuất sửa" |
| D5–D6 | "Dựa trên 10 use case sau, chỉ ra chỗ thiếu luồng ngoại lệ / thiếu tiền – hậu điều kiện; gợi ý tên use case theo chuẩn động từ + đối tượng" |
| D7 | "Từ state machine trang phục, kiểm tra trạng thái nào không có đường vào/ra, điều kiện chuyển nào thiếu; đề xuất bảng chuyển trạng thái" |
| D8 | "Từ ERD mô tả bằng chữ sau, liệt kê thực thể – thuộc tính – quan hệ – bội số; chỉ ra chỗ có thể vi phạm 3NF" |
| D9 | "Góp ý thiết kế tích hợp chatbot: nguồn dữ liệu nào phải lấy từ CSDL? Liệt kê 5 tình huống chatbot có thể trả lời sai và cách chặn" |
| D10 | "Với 4 nhóm người dùng, liệt kê màn hình tối thiểu cần có; màn nào cần trạng thái rỗng/lỗi?" |
| D11 | "Từ SRS + BR, đề xuất ≥ 30 test case UAT gồm mã, dữ liệu, kết quả mong đợi, ưu tiên; tách riêng ca biên và ngoại lệ" |
| D12 | "Đối chiếu hồ sơ với bộ tiêu chí [link]: liệt kê điểm yếu theo từng tiêu chí, mức độ, bằng chứng còn thiếu" |
| D13 | "Từ bảng điểm yếu sau, lập kế hoạch 5 ngày nâng điểm: việc – tiêu chí tác động – giờ – thứ tự ưu tiên" |

## Phụ lục B — Mẫu biên bản góp ý GVHD

| Ngày | Người góp ý | Nội dung | Mức độ | Đã sửa (tệp/ngày) | Chưa sửa vì |
|---|---|---|---|---|---|
| | | | | | |

## Phụ lục C — Mẫu nhật ký AI (mỗi lần dùng 1 dòng)

| Ngày | Công cụ | Mục đích | Prompt chính (tóm tắt) | Phần đã dùng | Cách kiểm chứng | Phần tự sửa |
|---|---|---|---|---|---|---|
| | | | | | | |

## Phụ lục D — Mẫu tự đánh giá 0–4

| Tiêu chí | Mức (0–4) | Bằng chứng (tệp/mục) | Điểm yếu còn lại | Sửa ở Vòng 2? |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | | | | |
| Hiểu biết chuyên môn | | | | |
| Chất lượng sản phẩm | | | | |
| Kỹ năng công cụ | | | | |
| Giao tiếp & thái độ | | | | |

---

*Roadmap này bám theo `02_KE_HOACH_PhungNgocChau_2221050388.md` và `01_KB_KienThucNen_PhungNgocChau_2221050388.md` trong cùng thư mục. Ngày gợi ý có thể dịch chuyển nhưng phải giữ đúng thứ tự và các mốc báo cáo GVHD.*
