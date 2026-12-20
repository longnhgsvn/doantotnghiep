# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Trần Ngọc Hà — 2221050343

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1 (thang 0–4), Mục 3.11 (công thức điểm).
**Hồ sơ:** `(2221050343_TranNgocHa) Đề cương ĐATN CNPM_TRẦN NGỌC HÀ.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | CNPM K67A / TS. Nguyễn Thị Hữu Phương (CNPM, mã CB 0801-10) |
| Đề tài | Xây dựng hệ thống quản lý xưởng sửa chữa và bảo dưỡng ô tô trên nền tảng web |
| Hướng | Lập trình full-stack (Mục 2.1) |
| Công nghệ | HTML/CSS/JS + Bootstrap, EJS, Node.js/Express, MariaDB (XAMPP), xuất Excel |
| Thời gian | 10 tuần, 09/12/2026 – 07/03/2027 |
| Email | `2221050343@student.humg,edu.vn` — **sai dấu phẩy** (đúng: `.edu.vn`) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 2 | 10,00 | Phạm vi làm/không làm rõ; **có quyết định thiết kế đúng: lưu đơn giá vào chi tiết báo giá tại thời điểm lập** để đổi danh mục sau này không làm sai báo giá/thanh toán cũ; nhận diện đủ ngoại lệ nghiệp vụ. Thiếu: so sánh phương án, khai báo kế thừa/AI, tự nêu hạn chế, tài liệu tham khảo. |
| Hiểu biết chuyên môn | 25% | 3 | 18,75 | Mô tả rất rõ quy trình 9 công đoạn từ đặt lịch đến bàn giao, thanh toán; nêu đúng các tình huống khó: hạng mục phát sinh ngoài báo giá, khách từ chối từng hạng mục, trả một phần/nhiều lần, xử lý lại sau kiểm tra chất lượng, số lượng không hợp lệ (âm, 0, trống). **Thiếu:** danh sách vai trò/ma trận phân quyền (chỉ nói "xác định các nhóm người dùng"). |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Có thiết kế liên kết dữ liệu (khách – xe – lịch hẹn – báo giá – lệnh sửa chữa – thanh toán), thiết kế phiếu Excel, kiểm thử đối chiếu dữ liệu giao diện – CSDL – file Excel. **Thiếu:** yêu cầu phi chức năng có ngưỡng; **không có yêu cầu bảo mật nào** (xác thực, băm mật khẩu, phân quyền); không có nhật ký thao tác cho tiền/báo giá; không có công cụ và chiến lược kiểm thử. |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu stack triển khai. Thiếu: lý do chọn công nghệ, Git/quản lý công việc, nhật ký AI, công cụ kiểm thử. |
| Giao tiếp & thái độ | 15% | 3 | 11,25 | Văn phong gọn, mạch lạc, dễ đọc; cấu trúc đúng mẫu; bảng chức năng 4 nhóm rõ ràng. Lỗi nhỏ: không đánh số mục, email sai dấu phẩy, ngày ký để trống. |
| **TỔNG** | **100%** |  | **60,00%** | **Đạt – Trung bình khá. Nội dung nghiệp vụ tốt; thiếu chiều sâu kỹ thuật và kiểm chứng.** |

**Điều kiện đạt (Mục 3.1):** tổng 60,00% ≥ 50% ✓; không tiêu chí nào mức 0 ✓; **Trung thực mức 2** → phải bổ sung bảng khai báo/ghi rõ không dùng AI và tự nêu hạn chế trước bảo vệ.

## 2. Điểm mạnh

1. **Bài toán được kể đúng như người trong nghề**: quy trình 9 bước, ai làm gì, thông tin nào chuyển sang bước sau (kết quả kiểm tra → báo giá; báo giá khách duyệt → lệnh sửa chữa).
2. **Ngoại lệ nghiệp vụ được bao phủ tốt**: báo giá bổ sung khi phát sinh, khách duyệt/từ chối từng hạng mục, trả cọc hoặc trả nhiều lần, xử lý lại khi kiểm tra chất lượng không đạt.
3. **Quyết định thiết kế có giá trị**: chốt đơn giá tại thời điểm lập báo giá (price snapshot) — tránh được lỗi kinh điển làm sai báo giá cũ khi cập nhật bảng giá.
4. **Đầu ra kiểm chứng được**: phiếu báo giá và phiếu thanh toán xuất Excel, có bước đối chiếu giao diện – CSDL – Excel.
5. **Phạm vi "không làm" sắc và hợp lý**: không quản lý kho/bán lẻ phụ tùng (danh mục chỉ để báo giá), không nhiều chi nhánh, không cổng thanh toán, không kế toán/hóa đơn điện tử — nhất quán với phần nội dung.
6. **Công nợ và quỹ thu/chi** được tách theo khách và theo hồ sơ sửa chữa, cập nhật khi khách trả thêm.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| 1 | **Không có bảo mật**: chưa nêu đăng nhập, băm mật khẩu, phân quyền theo vai trò — dù hệ thống có dữ liệu khách, doanh thu, quỹ tiền. | Cao | Bổ sung: xác thực bằng session/JWT, băm mật khẩu (bcrypt/PBKDF2), ma trận phân quyền vai trò × chức năng, kiểm tra quyền ở server. |
| 2 | **Tiền và báo giá không có dấu vết**: ai được sửa/hủy báo giá đã duyệt, xóa giao dịch quỹ, sửa công nợ? | Cao | Thêm nhật ký thao tác (ai, khi nào, giá trị cũ → mới, lý do); chỉ cho sửa báo giá khi chưa có lệnh sửa chữa; khóa/xóa mềm giao dịch tiền. |
| 3 | **Không có yêu cầu phi chức năng định lượng** và không có tiêu chí nghiệm thu. | Cao | Đặt ngưỡng: tra cứu danh sách ≤ 1 s; lập báo giá 30 hạng mục < 2 s; 20 người dùng đồng thời; tổng tiền báo giá khớp 100% khi kiểm thử. |
| 4 | **Vai trò chưa được liệt kê**: chỉ có "các nhóm người dùng", không nói gồm những ai (lễ tân, kỹ thuật viên, quản lý xưởng, thủ quỹ?). | Trung bình | Liệt kê 4–5 vai trò kèm chức năng chính của từng vai trò. |
| 5 | **Kế hoạch có lỗ hổng**: tuần 8 kết thúc 31/01 rồi nhảy sang tuần 9 ngày 22/02 (mất 3 tuần, không ghi là nghỉ Tết); kết thúc 07/03/2027 muộn hơn mốc chung 24/02/2027. | Trung bình | Ghi rõ khoảng nghỉ Tết; nén để kết thúc trước 24/02/2027; thêm cột sản phẩm bàn giao từng tuần. |
| 6 | **Thiếu tài liệu tham khảo, mục rủi ro, khai báo AI/kế thừa, bảng thuật ngữ.** | Trung bình | Bổ sung ngắn gọn (5 tài liệu; 4 rủi ro: mất dữ liệu, nhập sai đơn giá, trùng lịch hẹn, trượt tiến độ; `AI_LOG.md` hoặc ghi "không dùng AI"). |
| 7 | **Môi trường MariaDB (XAMPP) là môi trường phát triển** — chưa nêu nơi chạy thử sản phẩm để trình diễn và sao lưu dữ liệu. | Thấp | Ghi rõ: chạy local bằng Node + MariaDB, có script tạo CSDL và dữ liệu mẫu; sao lưu trước demo. |
| 8 | **Hình thức**: không đánh số mục; email sai (`humg,edu.vn`); ngày ký trống. | Thấp | Rà soát trước khi nộp. |

## 4. Câu hỏi phản biện gợi ý

1. Một khách có 3 lần sửa chữa khác nhau, mỗi lần trả góp 2 lần — công nợ tính theo khách hay theo hồ sơ, và báo cáo nào tổng hợp cả hai?
2. Khách đã duyệt báo giá, kỹ thuật viên phát hiện thêm hạng mục. Ai được sửa báo giá cũ, hay bắt buộc lập báo giá bổ sung? Báo giá cũ có bị ghi đè không?
3. Đơn giá phụ tùng đổi sau khi đã lập báo giá — báo giá cũ và phiếu thanh toán cũ có bị thay đổi số tiền không? Vì sao?
4. Ai là người dùng của hệ thống? Ai được quyền xóa một giao dịch quỹ hoặc sửa số tiền đã thu?
5. Mật khẩu nhân viên lưu thế nào? Nếu lễ tân biết mật khẩu của quản lý thì chuyện gì xảy ra?
6. Xe kiểm tra chất lượng không đạt phải làm lại — trạng thái hồ sơ và lệnh sửa chữa thay đổi thế nào? Có tính lại tiền công không?

## 5. Kết luận

Đề cương **đạt**, phần nghiệp vụ viết tốt hơn phần kỹ thuật: hiểu quy trình xưởng, nêu đủ ngoại lệ, có quyết định thiết kế đúng (chốt đơn giá tại thời điểm lập). Điểm 60,00%.

Ba việc cần làm ngay: (1) **bổ sung bảo mật và phân quyền**; (2) **nhật ký thao tác cho tiền/báo giá**; (3) **thêm chỉ tiêu đo lường và chỉnh kế hoạch về trước 24/02/2027**. Làm ba việc này, đề cương lên khoảng **70%**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **chưa có** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
