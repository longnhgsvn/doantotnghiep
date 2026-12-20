# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Phạm Quốc Cường — 2221050012

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1, Mục 3.11.
**Hồ sơ:** `De cuong DATN_Pham Quoc Cuong_2221050012(ver2_PHẠM QUỐC CƯỜNG.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | DCCTCT67_05C / ThS. Ngô Ngọc Anh (CNPM, mã CB 0801-16) |
| Đề tài | Phân tích, thiết kế và xây dựng hệ thống web quản lý gara sửa chữa ô tô thông minh tích hợp **kiểm tra xe 3D** và **cứu hộ trực tuyến** |
| Hướng | Lập trình full-stack (Mục 2.1) |
| Công nghệ | ReactJS, JavaScript, Node.js, ExpressJS, MongoDB; thư viện mô hình 3D, bản đồ số, tạo mã QR |
| Vai trò | Quản trị/Quản lý, Nhân viên cố vấn dịch vụ, Kỹ thuật viên, Khách hàng |
| Thời gian | 10 tuần, 09/12/2026 – 07/03/2027 (tuần 8 chỉ 5 ngày, có khoảng trống 01–21/02) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 2 | 10,00 | Khai báo rõ phần kế thừa (mô hình xe 3D dựng sẵn, bản đồ số, dịch vụ tạo mã QR) và ngoài phạm vi (không đối soát ngân hàng tự động, không hóa đơn điện tử, không đa chi nhánh, không app di động). **Thiếu:** so sánh phương án, khai báo AI/kế thừa có bảng, tự nêu hạn chế, tài liệu tham khảo. |
| Hiểu biết chuyên môn | 25% | 2 | 12,50 | Bao phủ quy trình gara ở mức tính năng: tiếp nhận → ghim lỗi 3D kèm ảnh → báo giá duyệt theo hạng mục → sửa chữa → kho/vật tư → cứu hộ → thanh toán → thống kê. Có nhận diện 4 nhóm người dùng. **Chưa có quy tắc/ngoại lệ**: điều kiện duyệt báo giá, quy trình cấp vật tư, tồn kho an toàn, điều phối cứu hộ, hủy/hoàn tiền, bảo hành. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Có định hướng công nghệ, phân quyền, nhật ký thao tác, QR thanh toán, hóa đơn PDF, thống kê doanh thu. **Thiếu:** kiến trúc/lớp, thiết kế CSDL MongoDB (quan hệ hay nhúng?), yêu cầu phi chức năng có ngưỡng, bảo mật (xác thực, băm mật khẩu, khóa), chiến lược kiểm thử (chỉ 1 dòng "kiểm thử các luồng nghiệp vụ chính"). |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu stack (React/Node/Express/MongoDB, Figma cho tuần 2). Thiếu: lý do chọn, Git/quản lý công việc, nhật ký AI. |
| Giao tiếp & thái độ | 15% | 2 | 7,50 | Ngắn gọn, dễ đọc, có mục tiêu và phạm vi rõ. **Yếu:** không có mục "nội dung nghiên cứu" chi tiết theo bước (chỉ 7 gạch đầu dòng); kế hoạch có khoảng trống không giải thích (tuần 8 kết thúc 31/01, tuần 9 bắt đầu 22/02), kết thúc 07/03/2027 muộn hơn mốc 24/02; không đánh số mục. |
| **TỔNG** | **100%** |  | **50,00%** | **Đạt sát ngưỡng. Ý tưởng giàu tham vọng nhưng đề cương chưa đủ đặc tả và phạm vi quá lớn.** |

**Điều kiện đạt (Mục 3.1):** tổng 50,00% ≥ 50% ✓ (vừa chạm); không tiêu chí nào mức 0 ✓; Trung thực mức 2 → cần bổ sung khai báo và tự đánh giá trước bảo vệ.

## 2. Điểm mạnh

1. **Ý tưởng khác biệt và có chiều sâu nghiệp vụ**: ghim lỗi trực tiếp trên mô hình xe 3D kèm ảnh, khách duyệt/từ chối **từng hạng mục** báo giá trực tuyến — giải quyết đúng nỗi đau "khách không biết gara đang làm gì".
2. **Kết nối hai phân hệ ít ai làm**: cứu hộ trực tuyến kèm bản đồ định vị + chat hỗ trợ, bên cạnh quản lý gara.
3. **Vòng đời tiền rõ ý**: báo giá theo hạng mục → duyệt → vật tư → QR thanh toán → hóa đơn PDF → nhật ký thao tác → thống kê doanh thu.
4. **Khai báo phần kế thừa ngay trong phạm vi** (mô hình 3D dựng sẵn, bản đồ số, dịch vụ QR) — đúng tinh thần Mục 3.3.6.
5. **Có ý thức quản trị vận hành**: nhật ký thao tác, quản lý nhân sự, ca làm việc, cảnh báo tồn kho an toàn.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| **1** | **Phạm vi quá lớn cho 10 tuần, một sinh viên**: 4 cổng giao diện, mô hình 3D ghim lỗi, cứu hộ có bản đồ, chat, kho + nhà cung cấp + duyệt vật tư, khuyến mãi, QR thanh toán, hóa đơn PDF, nhân sự/ca làm việc, thống kê, nhật ký. Không có ưu tiên MoSCoW. | **Nghiêm trọng** | Xếp MoSCoW và cắt: Must = đặt lịch, tiếp nhận, ghim lỗi 3D cơ bản, báo giá duyệt theo hạng mục, thanh toán QR; Should = cứu hộ, chat, kho; Could = khuyến mãi, nhân sự/ca, thống kê nâng cao. Ghi rõ "mức tối thiểu chấp nhận được". |
| 2 | **Chưa có quy tắc nghiệp vụ/ngoại lệ nào.** | Cao | Viết bảng 8–10 quy tắc: khách từ chối hạng mục thì lệnh sửa chữa lập thế nào; phát sinh thêm sau khi duyệt; vật tư vượt tồn kho; ca cứu hộ nhận/điều phối; điều kiện xuất hóa đơn; hủy/hoàn tiền; bảo hành. |
| 3 | **Thiếu kiến trúc, thiết kế dữ liệu và lựa chọn MongoDB chưa có lý do.** Dữ liệu đơn hàng, báo giá, hóa đơn, vật tư là dữ liệu quan hệ nhiều bảng; mô hình 3D ghim lỗi (tọa độ trên lưới, ảnh, hạng mục) cần dạng dữ liệu riêng. | Cao | Nêu rõ mô hình dữ liệu: collection nào, tham chiếu hay nhúng; vì sao MongoDB thay vì CSDL quan hệ (hoặc đổi sang PostgreSQL nếu dữ liệu chủ yếu quan hệ); lưu tọa độ ghim lỗi 3D thế nào. |
| 4 | **Không có yêu cầu phi chức năng có ngưỡng** và bảo mật chỉ nêu tên. | Cao | Thêm 5 ngưỡng đo được (tải trang ≤ 2 s; ghim lỗi 3D phản hồi ≤ 300 ms; 50 người đồng thời; ảnh lỗi ≤ 5 MB) và mục bảo mật (băm mật khẩu, JWT, phân quyền, kiểm tra quyền sở hữu). |
| 5 | **Dữ liệu cá nhân chưa được đề cập**: họ tên, số điện thoại, biển số xe, ảnh chụp hư hỏng, vị trí cứu hộ. | Cao | Thêm nguyên tắc tối thiểu hóa, ai được xem ảnh/biển số/vị trí, thời hạn lưu, xóa; dẫn Nghị định 13/2023/NĐ-CP và Luật 91/2025/QH15. |
| 6 | **Kiểm thử mới một dòng**; không có kịch bản demo/dữ liệu mẫu, không có kế hoạch dự phòng (nếu mô hình 3D hoặc bản đồ không tải được khi demo). | Trung bình | Thêm 4–5 kịch bản kiểm thử chính (duyệt/từ chối hạng mục, ghim lỗi 3D, cứu hộ, thanh toán QR), dữ liệu mẫu, phương án dự phòng. |
| 7 | **Trùng vùng đề tài với một đồ án cùng kỳ** (Trần Ngọc Hà — 2221050343: quản lý xưởng sửa chữa ô tô) — cần phân biệt rõ khác biệt. | Trung bình | Ghi rõ khác biệt: 3D inspection + cứu hộ + QR + MongoDB vs quản lý xưởng + báo giá + công nợ + MariaDB; tránh trùng phần lõi. |
| 8 | **Kế hoạch**: tuần 8 chỉ 5 ngày, có khoảng trống 01–21/02 không giải thích, kết thúc 07/03/2027. | Trung bình | Chuẩn hóa tuần 7 ngày, ghi rõ khoảng nghỉ Tết, nén trước 24/02/2027, thêm cột sản phẩm bàn giao. |
| 9 | **Thiếu tài liệu tham khảo, bảng rủi ro, khai báo AI/kế thừa, bảng thuật ngữ.** | Thấp | Bổ sung ngắn. |

## 4. Câu hỏi phản biện gợi ý

1. Ghim lỗi trên mô hình 3D được lưu thế nào để lần sau mở lại đúng vị trí trên mô hình đó? Mô hình 3D mới thay thế thì các ghim cũ ra sao?
2. Khách từ chối 2/5 hạng mục trong báo giá. Lệnh sửa chữa và tổng tiền thay đổi thế nào? Kỹ thuật viên thấy danh sách công việc nào?
3. Vì sao chọn MongoDB cho dữ liệu hóa đơn, báo giá, vật tư — những thứ vốn có quan hệ chặt? Nếu sau này cần báo cáo doanh thu theo tháng và theo vật tư thì truy vấn thế nào?
4. Kho còn 1 bộ má phanh, hai đơn cùng xin cấp. Ai được duyệt, hệ thống chống cấp trùng thế nào?
5. Khi demo, nếu mô hình 3D hoặc bản đồ không tải được vì mạng thì em làm gì?
6. Trong 10 tuần, nếu chỉ kịp 60% khối lượng, em giữ lại những chức năng nào? Vì sao?

## 5. Kết luận

Đề cương **đạt sát ngưỡng (50,00%)**. Ý tưởng có chất lượng (3D inspection, duyệt báo giá theo hạng mục, cứu hộ) và khai báo kế thừa đúng chỗ; nhưng phần đặc tả — quy tắc nghiệp vụ, dữ liệu, bảo mật, kiểm thử — chưa theo kịp tham vọng, và phạm vi vượt quá 10 tuần một sinh viên.

Cần làm ngay: (1) **MoSCoW và cắt phạm vi**; (2) **viết quy tắc nghiệp vụ + mô hình dữ liệu + lý do chọn MongoDB**; (3) **bổ sung NFR/ bảo mật/dữ liệu cá nhân và kế hoạch kiểm thử – demo**. Khi đó đề cương đạt khoảng **60–65%**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có bảng** · ma trận truy vết **chưa có** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
