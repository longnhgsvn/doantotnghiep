# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Lê Hoàng Dương — 2221050145

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1, Mục 3.11.
**Hồ sơ:** `Decuong-datn-2221050145-leHoangDuong_LÊ HOÀNG DƯƠNG.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | CNPM K67_D2 / ThS. Ngô Ngọc Anh (CNPM, mã CB 0801-16) |
| Đề tài | Xây dựng hệ thống quản lý bán hàng cho cửa hàng đồ ăn vặt |
| Hướng | Lập trình full-stack (Mục 2.1) |
| Công nghệ | Laravel, PHP, MySQL, Tailwind CSS, JavaScript, Docker, Progressive Web App (PWA) |
| Vai trò | Quản trị viên, nhân viên bán hàng, khách hàng |
| Thời gian | 10 tuần, 09/12/2026 – 07/03/2027 (tuần 8 chỉ 5 ngày; có khoảng trống 30/01–21/02) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 2 | 10,00 | Phạm vi có nêu (không hóa đơn điện tử; PWA không qua kho ứng dụng) và nói rõ công cụ sẽ dùng. **Thiếu:** không có quyết định thiết kế nào kèm lý do, không so sánh phương án, không khai báo kế thừa/AI, không tự nêu hạn chế, không tài liệu tham khảo. |
| Hiểu biết chuyên môn | 25% | **1** | 6,25 | Đề cương **chỉ liệt kê tên chức năng** (bán online, POS quét mã vạch, kho, khách hàng, công nợ, sổ quỹ, báo cáo, phân quyền, PWA) và 3 nhóm người dùng. **Không mô tả quy trình bán hàng, không có quy tắc hay ngoại lệ nào**: trừ tồn khi nào, xử lý trả hàng/hoàn tiền, khách trả góp công nợ, chiết khấu, đổi giá, quét mã vạch bằng gì (camera hay đầu đọc), chống bán âm kho. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Có danh mục 8 nhóm nội dung (khảo sát, thiết kế, 6 nhóm chức năng, kiểm thử) và kiến trúc công nghệ nêu tên (Laravel/MySQL/Tailwind/Docker/PWA). **Thiếu:** kiến trúc phân lớp, thiết kế dữ liệu, yêu cầu phi chức năng có ngưỡng, bảo mật, kế hoạch kiểm thử (chỉ một dòng "kiểm thử, đánh giá và hoàn thiện"), chi tiết PWA (service worker, offline, cài đặt). |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu stack. Thiếu: lý do chọn, Git/quản lý công việc, nhật ký AI. |
| Giao tiếp & thái độ | 15% | 2 | 7,50 | Văn bản ngắn, dễ đọc, đúng mẫu tối thiểu. **Yếu:** toàn bộ đề cương chỉ khoảng 1,5 trang chữ (98 dòng khi trích xuất) — mỏng hơn hẳn các đề cương cùng kỳ; kế hoạch tuần 8 chỉ 5 ngày, có khoảng trống 30/01–21/02 không giải thích, kết thúc 07/03/2027; không đánh số mục; ngày ký trống. |
| **TỔNG** | **100%** |  | **43,75%** | **Chưa đạt ngưỡng 50% theo Mục 3.1 — cần bổ sung trước khi triển khai.** |

**Điều kiện đạt (Mục 3.1):** tổng 43,75% **< 50%** ✗; không tiêu chí nào mức 0 ✓; Trung thực mức 2 (cần bổ sung khai báo). Lý do chính: **Hiểu biết chuyên môn ở mức 1** — đề cương mới dừng ở liệt kê chức năng, chưa mô tả quy trình và quy tắc nghiệp vụ.

## 2. Điểm mạnh

1. **Ý tưởng thực tế, phạm vi gọn**: bán hàng online kết hợp bán tại quầy (POS) + quản lý kho, công nợ, sổ quỹ — đúng bài toán cửa hàng nhỏ.
2. **Điểm nhấn công nghệ hợp lý**: Progressive Web App cho phép cài từ website lên điện thoại mà không cần kho ứng dụng — phù hợp cửa hàng nhỏ, chi phí thấp.
3. **Chọn stack phổ biến và đủ mạnh**: Laravel + MySQL + Tailwind + Docker, thuận lợi cho triển khai và bảo trì.
4. **Có ý thức về vai trò và phân quyền** (quản trị viên, nhân viên bán hàng, khách hàng) và về báo cáo kinh doanh (thống kê, sổ quỹ, công nợ).
5. **Có mốc thời gian 10 tuần** với trình tự khảo sát → thiết kế → xây dựng → PWA → kiểm thử.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| **1** | **Đề cương mới là dàn ý chức năng — thiếu toàn bộ phần nghiệp vụ**: không có quy trình bán hàng, không có quy tắc. | **Nghiêm trọng** | Viết 1 trang quy trình (đặt hàng online → xác nhận → đóng gói → giao/nhận tại quầy → thanh toán → trả hàng) và **bảng 8–10 quy tắc**: trừ kho khi nào (lúc xác nhận hay lúc giao); bán POS trừ kho ngay; không cho bán âm kho; trả hàng hoàn tiền/nhập lại kho; khách trả góp công nợ; chiết khấu tối đa; sửa giá khi đã lập đơn; ai được hủy đơn. |
| 2 | **Không rõ POS quét mã vạch hoạt động thế nào**: bằng camera điện thoại, đầu đọc USB hay nhập tay? Mã vạch do hệ thống tự sinh hay dùng mã có sẵn? | Cao | Nêu rõ thiết bị nhập, định dạng mã, trường hợp mã không đọc được (nhập tay), in tem mã vạch (nếu có). |
| 3 | **PWA chưa đủ chi tiết và có điểm cần nói đúng**: trên iOS, người dùng phải vào Safari → "Thêm vào màn hình chính" (không có nút cài tự động như Android); push notification bị hạn chế. | Cao | Ghi rõ: manifest, service worker (cache gì, hoạt động offline ở mức nào — chỉ xem? hay bán offline?), hướng dẫn cài trên Android và iOS, nêu rõ giới hạn iOS. Nếu không làm offline thì ghi "chỉ cài được như biểu tượng ứng dụng, vẫn cần mạng". |
| 4 | **Không có yêu cầu phi chức năng, bảo mật, dữ liệu cá nhân.** | Cao | Thêm ngưỡng (tải trang ≤ 2 s; POS phản hồi ≤ 500 ms/đơn; 5 thu ngân đồng thời); bảo mật (băm mật khẩu, phân quyền, khóa phiên); dữ liệu khách (tên, số điện thoại, công nợ) — đồng ý, phân quyền xem, thời hạn lưu theo NĐ 13/2023 và Luật 91/2025/QH15. |
| 5 | **Không có kế hoạch kiểm thử, không có kịch bản demo, không có dữ liệu mẫu.** | Cao | Thêm 5–6 kịch bản kiểm thử (bán online, bán POS + quét mã, trả hàng, thu công nợ, phân quyền, cài PWA trên Android/iOS), dữ liệu mẫu và phương án dự phòng khi demo. |
| 6 | **Kế hoạch**: tuần 8 chỉ 5 ngày; khoảng trống 30/01–21/02 không giải thích; kết thúc 07/03/2027 muộn hơn mốc chung 24/02; không cột sản phẩm bàn giao. | Trung bình | Chuẩn hóa tuần 7 ngày, ghi rõ nghỉ Tết, nén về trước 24/02/2027, thêm cột sản phẩm bàn giao. |
| 7 | **Thiếu tài liệu tham khảo, mục rủi ro, khai báo AI/kế thừa, bảng thuật ngữ; không đánh số mục.** | Trung bình | Bổ sung mỗi thứ vài dòng; đánh số mục 1–6. |

## 4. Câu hỏi phản biện gợi ý

1. Khách đặt 3 hộp nem chua rán qua web. Kho trừ lúc khách đặt, lúc xác nhận đơn, hay lúc giao? Nếu khách không nhận hàng thì hoàn kho thế nào?
2. Nhân viên quét mã vạch ở quầy nhưng mã không đọc được (tem bị rách). Quy trình thao tác thay thế là gì?
3. Khách quen mua chịu 200.000đ, trả 50.000đ. Công nợ và sổ quỹ cập nhật thế nào? Ai được xóa một khoản nợ?
4. Nhân viên vô tình bán cùng một món cho hai đơn khi kho chỉ còn 1. Hệ thống ngăn ở tầng nào?
5. Trên iPhone, làm sao khách "cài" ứng dụng từ website? Nếu máy không có mạng thì PWA của em làm được gì?
6. Em chọn PWA thay vì web thường vì lý do gì — ngoài việc "cài được lên màn hình chính"? Nó đem lại gì cho cửa hàng và cho khách?

## 5. Kết luận

Đề cương **chưa đạt ngưỡng 50% (43,75%)** theo Mục 3.1. Không phải vì ý tưởng kém — chủ đề bán hàng + POS + PWA là thực tế và phù hợp — mà vì **đề cương mới dừng ở dàn ý chức năng**: thiếu quy trình, quy tắc nghiệp vụ, ngoại lệ, yêu cầu phi chức năng, bảo mật và kiểm thử.

Để đưa lên mức đạt (khoảng 55–60%), cần bổ sung trong 1–2 ngày: (1) **quy trình bán hàng + 8–10 quy tắc nghiệp vụ kèm ngoại lệ**; (2) **làm rõ POS quét mã và PWA (gồm giới hạn iOS)**; (3) **thêm NFR, bảo mật, kiểm thử/demo và chỉnh kế hoạch**. Nên chủ động hẹn GVHD trước khi nộp lại.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **chưa có** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
