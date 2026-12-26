# HƯỚNG DẪN LÀM ĐATN THEO 4 BƯỚC — BỘ TÀI LIỆU MẪU

**Nguồn:** `thaoluan.txt` — lời chia sẻ của thầy (có bổ sung gợi ý thực tế).
**Áp dụng mẫu:** điền sẵn cho đề cương **Phùng Ngọc Châu — 2221050388** (Phân tích & thiết kế hệ thống quản lý dịch vụ cho thuê trang phục, phụ kiện tích hợp AI Chatbot tư vấn — hướng BA, Mục 2.4).
**Ngày lập:** 26/12/2026

---

## 1. Tinh thần (tóm tắt lời thầy)

- Trượt đồ án chủ yếu do **thiếu kiến thức nền** hoặc **không xác định theo nghề CNTT** — không phải vì đồ án khó.
- Quy trình 4 bước: **KB → Kế hoạch → Roadmap → làm Vòng 1 (5–6 điểm) → Vòng 2 (nâng 8–9+)**. Từ con số 0, làm chăm chỉ mất khoảng **nửa tháng**.
- **Tuần đầu đừng vội code**: ném đề cương cho AI hỏi "làm đề tài này cần kiến thức nền gì", lưu ra file để nhớ dần.
- Xác định hướng đề tài trước: **full-stack / BA / Test / nghiên cứu** — mỗi hướng có KB và sản phẩm khác nhau.
- **Chốt kế hoạch rồi thì đóng băng phạm vi**: không thêm tính năng, không sửa lan man giữa chừng ("loạn bòng bong").
- Làm xong bản 5–6 điểm ổn định rồi mới mở **Vòng 2** nhờ AI phân tích nâng điểm.
- Vướng mắc thì **trao đổi GVHD** ngay, nhất là sau Bước 2 (chốt kế hoạch/đặc tả) và sau Vòng 1.

## 2. Bốn bước

| Bước | Việc cần làm | Đầu ra | Khi nào |
|---|---|---|---|
| **Bước 1 — KB** | Hỏi AI kiến thức nền cần nắm theo 4 mảng: nghiệp vụ miền · phân tích–thiết kế · công nghệ/công cụ · đặc thù đề tài. Lưu file MD. Tự kiểm tra mức hiểu | `01_KB_...md` | Tuần đầu (1–2 ngày) |
| **Bước 2 — Kế hoạch** | Chia pha; mỗi pha: làm gì, **test ở đâu, đo bằng gì, thế nào là đạt**, điều kiện đóng pha, ước lượng thời gian | `02_KE_HOACH_...md` | Sau KB (0,5 ngày) |
| **Bước 3 — Roadmap** | Bản đồ các bước chi tiết theo ngày cho Vòng 1 và Vòng 2 | `03_ROADMAP_...md` | Cùng ngày với kế hoạch |
| **Bước 4 — Làm** | Vòng 1: bám đúng roadmap, không đổi phạm vi → bản đạt 5–6 điểm. Vòng 2: AI phân tích điểm yếu theo bộ tiêu chí → nâng 8–9+ | Sản phẩm + báo cáo | 12 ngày + 5 ngày |

## 3. Nguyên tắc chống mất điểm (gợi ý bổ sung)

1. **Hiểu cái AI tạo ra** — hội đồng hỏi "Tại sao chọn giải pháp này?", không chỉ xem sản phẩm chạy được.
2. **Kiểm chứng và viết test kỹ** — AI viết nhanh nhưng dễ sai logic nghiệp vụ; tự tay chạy lại các luồng chính để có bằng chứng.
3. **Minh bạch dùng AI** — lưu prompt quan trọng, cách phân rã bài toán, cách kiểm thử, đưa vào phụ lục.
4. **Báo cáo GVHD theo pha** — sau khi chốt đặc tả/kế hoạch và sau khi xong Vòng 1.

## 4. File trong thư mục này

| File | Nội dung |
|---|---|
| `00_README_QuyTrinh_4Buoc.md` | File này — quy trình, phân loại hướng, prompt mẫu |
| `01_KB_KienThucNen_PhungNgocChau_2221050388.md` | **Knowledge Base** điền sẵn cho đề cương Châu: 4 mảng kiến thức, bản đồ "kiến thức → dùng ở đâu", checklist tự kiểm tra, câu hỏi phản biện |
| `02_KE_HOACH_PhungNgocChau_2221050388.md` | **Master Plan**: 4 pha Vòng 1, sản phẩm, cách kiểm chứng, bộ chỉ số đo, điều kiện đóng pha, ước lượng giờ, rủi ro, Vòng 2 |
| `03_ROADMAP_PhungNgocChau_2221050388.md` | **Roadmap chi tiết**: 12 ngày Vòng 1 + 5 ngày Vòng 2, mốc báo cáo GVHD, checklist đóng vòng, mẫu nhật ký AI/biên bản/tự đánh giá |
| `04_MAU_TRONG_KB_KEHOACH_ROADMAP.md` | Mẫu trống để tái sử dụng cho đề cương khác |
| `thaoluan.txt` | Ghi chép gốc lời thầy |

## 5. Phân loại hướng đề tài (theo thầy)

| Hướng | Trọng tâm KB | Sản phẩm điển hình |
|---|---|---|
| **Full-stack** | Kiến trúc web, CSDL, REST API, xác thực, UI, kiểm thử, CI, triển khai | Web chạy được + mã nguồn + test + tài liệu |
| **BA / Phân tích – thiết kế** | BABOK, thu thập yêu cầu, BPMN/UML, BRD/SRS, bảng quy tắc, ERD, wireframe, UAT, ma trận truy vết | Bộ hồ sơ: SRS, UML, ERD + từ điển dữ liệu, kiến trúc, nguyên mẫu, UAT, truy vết |
| **Test** | ISTQB, kỹ thuật thiết kế test case, automation, API test, hiệu năng, bảo mật cơ bản, quản lý lỗi, CI | Test plan, test case, script tự động, báo cáo lỗi, báo cáo tổng kết |
| **Nghiên cứu** | Cơ sở lý thuyết, phương pháp nghiên cứu, dữ liệu, thực nghiệm, trình bày kết quả | Báo cáo nghiên cứu, bộ dữ liệu, kết quả thực nghiệm |

## 6. Prompt mẫu dùng ngay (dán đề cương vào chỗ `[...]`)

```
1) KB:
"Đây là đề cương đồ án tốt nghiệp của tôi: [...]. Hãy: (a) xác định hướng đề tài
(full-stack / BA / Test / nghiên cứu); (b) liệt kê kiến thức nền cần nắm theo 4 mảng:
nghiệp vụ miền, phân tích–thiết kế, công nghệ–công cụ, đặc thù đề tài; (c) mỗi mục ghi:
dùng ở đâu trong đồ án, mức cần đạt (biết / hiểu / vận dụng), câu hỏi tự kiểm tra.
Trình bày bảng Markdown tiếng Việt, không viết chung chung."

2) KẾ HOẠCH:
"Dựa trên KB và đề cương, lập kế hoạch 4 pha cho Vòng 1 (mức 5–6 điểm): mục tiêu, việc,
sản phẩm đầu ra, cách kiểm thử, chỉ số đo, điều kiện đóng pha, ước lượng ngày. Nguyên tắc:
phạm vi cố định, không thêm tính năng."

3) ROADMAP:
"Chia kế hoạch thành roadmap 12 ngày làm việc Vòng 1 (bảng Ngày – Việc – Sản phẩm – Kiểm chứng)
và 5 ngày Vòng 2 nâng điểm; gợi ý prompt AI cho từng ngày."

4) RÀ SOÁT VÒNG 1 (mở Vòng 2):
"Đối chiếu sản phẩm Vòng 1 với bộ tiêu chí [link bộ tiêu chí]; chỉ ra điểm yếu theo từng
tiêu chí, việc cần sửa, thứ tự ưu tiên; lập kế hoạch 5 ngày nâng điểm."
```

## 7. Quy ước đặt tên file

```
<số>_<LOẠI>_<TenSV>_<MSSV>.md        ví dụ: 01_KB_PhungNgocChau_2221050388.md
LOẠI: KB | KE_HOACH | ROADMAP | NHAT_KY_AI | BIEN_BAN_GVHD
```
Lưu cùng thư mục với đề cương; nộp kèm phụ lục báo cáo.

## 8. Tham chiếu

- Bộ tiêu chí đánh giá ĐATN CNPM: <https://github.com/longnhgsvn/graduation-project-evaluation-criteria>
- Thang điểm, mức 0–4, điều kiện đạt: Mục 3.1 và 3.11 của bộ tiêu chí.
