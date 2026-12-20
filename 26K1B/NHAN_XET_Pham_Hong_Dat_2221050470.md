# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Phạm Hồng Đạt — 2221050470

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1, Mục 3.11.
**Hồ sơ:** `DeCuong_PhamHongDat_PHẠM HỒNG ĐẠT.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | CNPM K67B / TS. Nguyễn Thế Lộc (CNPM, mã CB 0801-02) |
| Đề tài | Xây dựng hệ thống đặt món trực tuyến qua mã QR cho nhà hàng, quán cà phê |
| Hướng | Lập trình full-stack (Mục 2.1) |
| Công nghệ | Node.js + Express + Socket.IO + MySQL; HTML/CSS/JavaScript thuần; Cloudinary (ảnh); VietQR động; Chart.js |
| Vai trò | Khách hàng (không đăng nhập, qua QR), Nhân viên, Admin/chủ quán |
| Demo | Chạy local qua hotspot laptop; khách quét QR từ điện thoại cùng mạng |
| Thời gian | 10 tuần, 01/12/2026 – 08/02/2027 (đề ngày tháng 11/2026) |
| Email | `Phamhongdat314@gmail.com` (email cá nhân) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 3 | 15,00 | Nêu khoảng trống thị trường cụ thể (giải pháp sẵn có đắt; đề tài trong nước dừng ở menu tĩnh) và lựa chọn có lý do (nhẹ, chạy local qua hotspot, không phụ thuộc cloud); **phạm vi "không làm" chi tiết kèm lý do** (không cổng thanh toán — dùng VietQR + thu ngân xác nhận; không app native; không in bill; không ca nhân viên/ghép bàn/loyalty; **không cho hủy món khi đã "Đang pha chế"**). Thiếu: so sánh phương án bằng văn bản, bảng khai báo kế thừa/AI, tự nêu hạn chế, tài liệu tham khảo. |
| Hiểu biết chuyên môn | 25% | 3 | 18,75 | Mô tả đủ 3 vai trò, vòng đời đơn/món (Đang chờ → Đang pha chế → Hoàn thành), quy tắc hủy món có điều kiện, đánh số đơn mang về reset mỗi ngày, tách phiên mang về bằng `sessionId` cho nhiều khách dùng chung một mã QR, reset bàn sau thanh toán, badge "Mang về" theo từng món. **Thiếu:** quy tắc giá/khuyến mãi, xử lý khách gọi món trùng, giới hạn số món/lần, thời gian chờ ước tính. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Có kiến trúc rõ (REST API + Socket.IO, phòng theo bàn, sự kiện `new_order`, `order_updated`, `order_status_changed`), ERD nêu tên 6 bảng, biểu đồ Use Case/Activity/Sequence/mockup cho 3 actor, kế hoạch rà soát 4 nhóm (chức năng, real-time nhiều client, mang về đồng thời, URL VietQR theo mức giá). **Thiếu:** yêu cầu phi chức năng có ngưỡng (độ trễ Socket.IO, số client đồng thời), **bảo mật** (đăng nhập cho nhân viên/admin, chống spam đơn ẩn danh, giới hạn tần suất), kiểm thử tự động. |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu đủ công cụ (Socket.IO, Cloudinary, Chart.js, VietQR). Thiếu: lý do chọn so với phương án khác, Git/quản lý công việc, nhật ký AI. |
| Giao tiếp & thái độ | 15% | 3 | 11,25 | Rất cụ thể, dễ hiểu, có kịch bản demo thực tế (hotspot) và cấu trúc mục rõ; mô tả chi tiết từng màn hình/actor. Lỗi nhỏ: không đánh số mục; kế hoạch không ghi năm và cột sản phẩm bàn giao; ngày ký trống; email cá nhân. |
| **TỔNG** | **100%** |  | **65,00%** | **Đạt – Khá. Đề cương cụ thể, sát thực tế; cần bổ sung chỉ tiêu đo và bảo mật.** |

**Điều kiện đạt (Mục 3.1):** tổng 65,00% ≥ 50% ✓; không tiêu chí nào mức 0 ✓; Trung thực mức 3 ✓.

## 2. Điểm mạnh

1. **Đề cương cụ thể nhất trong nhóm**: nêu rõ từng màn hình, từng sự kiện Socket.IO, từng bảng dữ liệu, từng biểu đồ báo cáo — người đọc hình dung được sản phẩm cuối.
2. **Quyết định sản phẩm đúng chỗ khó**: tách phiên bằng `sessionId` để nhiều khách cùng quét **một mã QR mang về** mà không lẫn đơn; đánh số đơn mang về reset theo ngày; hủy món chỉ khi còn "Đang chờ"; reset bàn sau thanh toán.
3. **Phạm vi "không làm" có lý do**, đặc biệt câu "không cho phép hủy món khi trạng thái đã chuyển sang 'Đang pha chế' — khách cần liên hệ nhân viên trực tiếp": biết đặt ranh giới kỹ thuật cho một quy tắc nghiệp vụ.
4. **Phương án demo thực tế**: chạy local qua hotspot, không phụ thuộc cloud — hợp lý với điều kiện bảo vệ và giảm rủi ro mạng.
5. **Có kế hoạch rà soát cụ thể theo 4 nhóm** (chức năng, real-time nhiều client, mang về đồng thời, URL VietQR theo mức giá) — đúng chỗ dễ sai.
6. **Tính chi phí thấp**: không cần cổng thanh toán, không cần app, dùng VietQR động — phù hợp quán vừa và nhỏ.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| 1 | **Không có chỉ tiêu đo lường**: "kiểm tra độ trễ Socket.IO", "đặt món từ nhiều client đồng thời" nhưng không nói bao nhiêu client, độ trễ bao nhiêu là đạt. | Cao | Đặt ngưỡng: 20 client đồng thời, độ trễ hiển thị đơn ở màn hình nhân viên p95 ≤ 1 s; 50 đơn/giờ; 5 khách cùng quét một QR mang về → 5 phiên riêng, 0 lẫn đơn; trang menu tải ≤ 2 s trên 4G. |
| 2 | **Không có bảo mật**: ai được vào màn hình nhân viên/admin, xác thực bằng gì; khách ẩn danh có thể gửi hàng loạt đơn giả từ xa; mã QR bàn bị chụp gửi cho người ngoài quán. | Cao | Nêu: đăng nhập cho nhân viên/admin (băm mật khẩu, JWT/session), giới hạn tần suất tạo đơn theo phiên/IP, QR có tham số bàn không đoán được, nhân viên xác nhận đơn trước khi vào bếp. |
| 3 | **Thanh toán chỉ ghi nhận tay**: VietQR động chỉ sinh URL, thu ngân tự xác nhận đã nhận tiền — cần quy tắc tránh xác nhận nhầm/trùng. | Trung bình | Thêm quy tắc: mỗi đơn có mã tham chiếu chuyển khoản duy nhất; nhân viên đối chiếu nội dung chuyển khoản trước khi xác nhận; trạng thái "Đã thanh toán" không sửa được sau khi đóng phiên. |
| 4 | **Thiếu xử lý lỗi & phương án dự phòng khi demo**: hotspot hết pin/mất kết nối, Cloudinary quá hạn mức, hai nhân viên cùng xác nhận một món. | Trung bình | Ghi rõ: ảnh lưu cục bộ dự phòng; kịch bản demo không cần ảnh nếu mạng kém; khóa trạng thái món khi cập nhật (tránh hai nhân viên xác nhận trùng). |
| 5 | **Chưa nêu cấu trúc dữ liệu chi tiết và ràng buộc**: 6 bảng đã nêu tên nhưng thiếu khóa ngoại, trạng thái, ràng buộc một món không bị hủy sau khi pha chế. | Trung bình | Thêm 1 đoạn: quan hệ bảng, trạng thái đơn/món, ràng buộc và khóa. |
| 6 | **Kế hoạch**: không ghi năm; không có cột sản phẩm bàn giao; tuần 8 ghi "Báo cáo tiến độ" lẫn vào nội dung công việc; không có tuần đệm. | Trung bình | Thêm năm, cột sản phẩm bàn giao, tách mốc báo cáo tiến độ; kiểm tra tuần 1–2 đã qua (01/12–14/12) so với ngày nộp. |
| 7 | **Thiếu tài liệu tham khảo, mục rủi ro, khai báo AI/kế thừa, email trường.** | Thấp | Bổ sung ngắn gọn. |

## 4. Câu hỏi phản biện gợi ý

1. Ba khách khác nhau cùng quét một mã QR "mang về" tại quầy. Hệ thống phân biệt ba phiên bằng gì, và nếu một khách xóa lịch sử trình duyệt thì phiên của họ ra sao?
2. Khách gọi món lúc 9:00, nhân viên bấm "Đang pha chế" lúc 9:03, khách bấm hủy lúc 9:04. Chuyện gì xảy ra ở hai màn hình?
3. Nhân viên bấm xác nhận thanh toán nhầm đơn. Có cách nào sửa không, ai được sửa, dấu vết ở đâu?
4. Người ngoài quán chụp được mã QR bàn số 5 rồi đặt 50 đơn từ xa. Hệ thống chặn bằng gì?
5. Vì sao chọn Socket.IO mà không phải polling? Nếu 20 client cùng bấm gửi một lúc thì màn hình nhân viên nhận đơn thế nào?
6. Đề bài nói quán "vừa và nhỏ", vậy quán đông 30 bàn, mỗi bàn 4 khách, giờ cao điểm 100 khách đang xem menu — kiến trúc của em chịu được không, đo bằng gì?

## 5. Kết luận

Đề cương **đạt – Khá (65,00%)**, là đề cương cụ thể và sát thực tế nhất nhóm. Điểm mạnh nằm ở việc chốt rõ phạm vi, quy tắc trạng thái món, tách phiên mang về và phương án demo local.

Cần bổ sung ngay: (1) **chỉ tiêu đo lường** (độ trễ, số client, số đơn); (2) **bảo mật cho vai trò nhân viên/admin và chống đơn giả**; (3) **quy tắc đối chiếu thanh toán** và kế hoạch có năm/sản phẩm bàn giao. Khi đó đề cương đạt khoảng **72–75%**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **chưa có** · kịch bản demo **có** (hotspot) · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
