# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Lê Văn Dũng — 2221050817

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1, Mục 3.11.
**Hồ sơ:** `2221050817-LEVANDUNG DeCuong DATN CNPM  (2)_LÊ VĂN DŨNG.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | DCCTCT67_05A / ThS. Đặng Hữu Nghị (CNPM, mã CB 0802-02) |
| Đề tài | Thiết kế và xây dựng hệ thống web tìm kiếm, đặt và quản lý sân thể thao |
| Hướng | Lập trình full-stack, **trọng tâm backend** (Mục 2.1) |
| Công nghệ | Node.js/Express (route – middleware – controller – model – service – config); MySQL (`sport_booking.sql`); VNPay; JWT/RBAC |
| Vai trò | 3 nhóm: người đặt sân, chủ sân/nhân viên vận hành, quản trị viên |
| Thời gian | 10 tuần, 01/10 – 17/12/2026 (**toàn bộ mốc đã ở quá khứ**, đề ngày 14/12/2026) |
| Email | `Dunglv270404@gmail.com` (email cá nhân) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 2 | 10,00 | Xác định đúng bài toán khó nhất (xung đột khung giờ khi nhiều người cùng đặt) và hướng xử lý đúng (giao dịch + `FOR UPDATE`, trạng thái đơn). **Nhưng:** đề cương không nói rõ đâu là phần đã làm – đâu là kế hoạch (lịch sử 01/10–17/12 đã qua, tên controller/middleware được nêu như đã tồn tại); không có so sánh phương án, khai báo AI/kế thừa, tự đánh giá hạn chế, tài liệu tham khảo. |
| Hiểu biết chuyên môn | 25% | 2 | 12,50 | Mô tả được chuỗi nghiệp vụ: tìm sân → xem lịch/khung giờ → giữ chỗ → đặt cọc/thanh toán → đánh giá; nêu đúng vấn đề giá theo giờ thường/cao điểm/cuối tuần. **Thiếu quy tắc cụ thể:** giá từng loại khung giờ, tỷ lệ đặt cọc, chính sách hủy/đổi/hoàn tiền, thời hạn giữ chỗ, xử lý khi hai người giữ cùng slot — đều mới chỉ nhắc tên. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Có định hướng thiết kế tốt: phân tầng backend, chuẩn hóa phản hồi API, xử lý lỗi tập trung, ràng buộc toàn vẹn, khóa bản ghi trong giao dịch, đồng bộ trạng thái thanh toán với đơn. **Thiếu:** yêu cầu phi chức năng có ngưỡng; chi tiết bảo mật (băm mật khẩu, quản lý khóa, chữ ký/đối soát VNPay, idempotency); chiến lược và công cụ kiểm thử. |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu công nghệ chính (Node/Express, MySQL, VNPay, JWT). Thiếu: lý do chọn, Git/Docker, quản lý công việc, nhật ký AI. |
| Giao tiếp & thái độ | 15% | 2 | 7,50 | Văn phong kỹ thuật rõ. **Yếu:** kế hoạch lỗi thời và hình thức — mỗi tuần 8 ngày, tuần 9 (3/12–10/12) chồng tuần 10 (10/12–17/12), không có ngày năm; phần "ngoài phạm vi" viết mơ hồ ("không nằm trong trọng tâm triển khai chính"); không đánh số mục; thiếu tài liệu tham khảo. |
| **TỔNG** | **100%** |  | **50,00%** | **Đạt sát ngưỡng. Định hướng kỹ thuật tốt nhưng đề cương chưa đủ để triển khai.** |

**Điều kiện đạt (Mục 3.1):** tổng 50,00% ≥ 50% ✓ (vừa chạm); không tiêu chí nào mức 0 ✓; Trung thực mức 2 → phải bổ sung khai báo và tự đánh giá trước bảo vệ.

## 2. Điểm mạnh

1. **Chọn đúng trọng tâm kỹ thuật**: xung đột khung giờ khi nhiều người cùng đặt một slot là bài toán khó nhất của miền này, và đề cương xử lý đúng hướng — giao dịch có khóa bản ghi (`FOR UPDATE`), vòng đời trạng thái đơn, kiểm tra trùng khoảng thời gian.
2. **Kiến trúc backend được nêu cụ thể theo tầng** (routes, middleware, controllers, models, services, config) kèm chuẩn hóa phản hồi API và xử lý lỗi tập trung — hiếm đề cương nào nói tới mức này.
3. **Tách rõ các module nghiệp vụ**: xác thực/phân quyền (authMiddleware, role.middleware), sân – lịch sân – giá sân (san, lichSan, giaSan), đặt sân (datSan), thanh toán/đặt cọc (thanhToan, vnpay.service), đánh giá (danhGia), thống kê.
4. **Nhận diện đúng điểm dễ sai của thanh toán**: đồng bộ trạng thái giao dịch VNPay với trạng thái đơn đặt sân, đối soát mã giao dịch, tính phần còn lại tại sân.
5. **Phân vai đủ dùng**: người đặt sân – chủ sân/nhân viên vận hành – quản trị viên.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| **1** | **Trùng hướng đề tài với một đồ án khác cùng kỳ**: Ngô Trọng Hoàng (2221050302) — "Xây dựng website đặt lịch và quản lý sân thể thao" (Node/Express + MySQL, chống trùng lịch). Hai đề tài gần như cùng bài toán, cùng công nghệ. | **Nghiêm trọng** | Báo Bộ môn để phân biệt rõ hoặc điều chỉnh: ví dụ đề tài của em đi sâu backend/API + VNPay + đặt cọc + đa cơ sở; bổ sung phần so sánh khác biệt so với hướng còn lại; đặt tên đề tài thể hiện rõ khác biệt. |
| 2 | **Đề cương không nói rõ trạng thái thực hiện** dù lịch 01/10–17/12/2026 đã qua và văn bản nhắc tên các tệp/controller như đã tồn tại. | Cao | Tách rõ: "đã có gì" (mã nguồn, CSDL, kết quả) – "sẽ làm gì"; cập nhật kế hoạch theo mốc mới (từ 15/12/2026, kết thúc trước 24/02/2027) nếu đây không phải đồ án làm từ tháng 10. |
| 3 | **Thiếu quy tắc nghiệp vụ định lượng**: bảng giá theo khung giờ/cuối tuần, tỷ lệ đặt cọc, thời hạn giữ chỗ, chính sách hủy/đổi/hoàn tiền, xử lý khi khách đến muộn, khi VNPay trả kết quả chậm. | Cao | Viết bảng 8–10 quy tắc (mã – điều kiện – hành động – ngoại lệ – test) và nêu giá trị cụ thể (ví dụ: giữ chỗ 10 phút; cọc 30%; hủy trước 24 h hoàn 100%). |
| 4 | **Không có yêu cầu phi chức năng có ngưỡng.** | Cao | Đặt ngưỡng: 50 yêu cầu đồng thời cùng 1 slot → đúng 1 thành công, còn lại 409; tra cứu lịch ≤ 1 s; p95 API ≤ 300 ms; 0 đơn trùng. |
| 5 | **Bảo mật và VNPay chỉ nêu tên**: chưa nói băm mật khẩu, lưu khóa, xác thực chữ ký/đối soát IPN, chống gửi lặp (idempotency), xử lý hoàn tiền. | Cao | Bổ sung 4–5 dòng cho từng điểm; đặc biệt nêu cách xác thực callback VNPay và cách tránh ghi nhận thanh toán 2 lần. |
| 6 | **Kế hoạch sai hình thức**: tuần 8 ngày, tuần 9–10 chồng ngày (3/12–10/12 và 10/12–17/12), không có năm, không có cột sản phẩm bàn giao. | Trung bình | Chuẩn hóa 7 ngày/tuần, ghi năm, thêm cột sản phẩm bàn giao, thêm tuần đệm quanh Tết. |
| 7 | **Phần "ngoài phạm vi" mơ hồ** ("không nằm trong trọng tâm triển khai chính") — nên là danh sách dứt khoát. | Trung bình | Liệt kê rõ: không làm app di động native, không kế toán doanh nghiệp, không tự xây cổng thanh toán (chỉ tích hợp), không làm chuỗi nhiều chi nhánh, không bảo trì thiết bị phần cứng. |
| 8 | **Thiếu tài liệu tham khảo, bảng rủi ro, khai báo AI/kế thừa, bảng thuật ngữ; email cá nhân.** | Trung bình | Bổ sung ngắn gọn; dùng email trường. |

## 4. Câu hỏi phản biện gợi ý

1. Hai người cùng bấm đặt slot 19:00–20:00 của sân số 3 trong cùng một giây. Em mô tả chính xác điều gì xảy ra trong CSDL, và người thứ hai nhận gì?
2. Em dùng `FOR UPDATE` trên bảng nào, khóa theo dòng nào? Nếu hai giao dịch khóa theo thứ tự khác nhau thì có thể deadlock không?
3. Quy tắc giá của em thế nào: giờ thường, giờ cao điểm, cuối tuần — tính theo từng khung 30/60 phút hay theo cả đơn? Nếu đặt 18:30–20:30 thì tính ra sao?
4. VNPay gọi callback (IPN) hai lần cho cùng một giao dịch. Hệ thống ghi nhận thanh toán mấy lần? Em xác thực chữ ký thế nào?
5. Đề cương ghi lịch 01/10–17/12/2026 nhưng hôm nay đã 20/12. Những gì trong phần nội dung đã làm xong, những gì còn lại? Kế hoạch cho 10 tuần tới là gì?
6. Đề tài này gần giống một đề tài khác cùng kỳ cũng làm đặt sân bằng Node/Express/MySQL. Phần khác biệt của em là gì?

## 5. Kết luận

Đề cương **đạt sát ngưỡng (50,00%)**. Điểm mạnh nằm ở định hướng kỹ thuật: xác định đúng bài toán xung đột khung giờ và chọn hướng xử lý chuẩn (giao dịch + khóa bản ghi), kiến trúc phân tầng và tách module rõ.

Điểm yếu là **đề cương của một hệ thống đã/đang làm nhưng thiếu phần đặc tả** (quy tắc, ngưỡng, bảo mật, kế hoạch). Cần làm ngay: (1) **làm rõ khác biệt với đề tài đặt sân cùng kỳ**; (2) **bổ sung bảng quy tắc nghiệp vụ và chỉ tiêu đo được**; (3) **nêu rõ trạng thái đã làm và cập nhật kế hoạch về trước 24/02/2027**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **chưa có** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
