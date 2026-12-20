# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Trương Văn Cường — 2121050428

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, Mục 2.1 (Lập trình full-stack), Mục 3.1, Mục 3.11.
**Hồ sơ:** `2121050428 - Truong Van Cuong - Đề cương 2026_TRƯƠNG VĂN CƯỜNG.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | DCCTCT66_05B / ThS. Ngô Ngọc Anh (CNPM, mã CB 0801-16) |
| Đề tài | Xây dựng nền tảng kết nối cơ hội nghề nghiệp cho sinh viên **Auto Carrer Bride** → tên tiếng Anh cũng ghi "Auto Carrer Bride" — **sai chính tả, nên là "Auto Career Bridge"** |
| Hướng | Lập trình full-stack (Mục 2.1) |
| Công nghệ | Laravel 12, Blade, Bootstrap 5, MySQL 8, Docker; MVC, Eloquent; AI tùy chọn cho CV |
| Vai trò | 6 nhóm: Quản trị viên, Doanh nghiệp, Nhân viên tuyển dụng, Trường đại học, Giáo vụ, Sinh viên |
| Thời gian | 10 tuần, 09/12/2026 – 19/02/2027 |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 3 | 15,00 | **Điểm sáng nhất:** nêu rõ AI chỉ hỗ trợ sàng lọc, khi thiếu API key thì ghi "chưa đánh giá" **thay vì bịa điểm số**; không cam kết kiểm duyệt dữ liệu người dùng hay thay nhà tuyển dụng quyết định; ghi rõ "một sinh viên, không vận hành thương mại". Danh sách ngoài phạm vi đầy đủ. **Thiếu:** so sánh phương án, bảng khai báo kế thừa/AI, tự nêu hạn chế. |
| Hiểu biết chuyên môn | 25% | 2 | 12,50 | Phân rã được 6 vai trò và nhóm chức năng (hồ sơ/CV, tin tuyển dụng, ứng tuyển, hợp tác trường–doanh nghiệp, thông báo, thống kê); có kế hoạch dùng sơ đồ ngữ cảnh, Use Case, DFD mức 0/1, ERD. **Nhưng chưa có quy tắc nghiệp vụ hay ngoại lệ cụ thể** (doanh nghiệp được đăng tin khi nào, trùng hồ sơ ứng tuyển, hạn nộp, rút hồ sơ, từ chối/hủy tin, xác thực doanh nghiệp) và chưa nêu kết quả khảo sát. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Kiến trúc MVC/Eloquent/middleware, kiểm tra quyền sở hữu dữ liệu, nhật ký quyết định tuyển dụng, thông báo in-app + email, thống kê, "kiểm thử tự động các luồng chính". **Thiếu:** yêu cầu phi chức năng có ngưỡng, bảo mật cụ thể (băm mật khẩu, quản lý khóa, rate limit), đơn vị/công cụ kiểm thử. |
| Kỹ năng công cụ | 15% | 2 | 7,50 | Nêu stack hiện đại (Laravel 12, MySQL 8, Docker). Thiếu: lý do chọn, Git/quản lý công việc, nhật ký AI. |
| Giao tiếp & thái độ | 15% | 2 | 7,50 | Ý rõ nhưng mục tiêu viết thành 9 gạch đầu dòng rời rạc, trùng ý; **lỗi ngày tháng trong kế hoạch: tuần 3 ghi "26/12 – 1/12/2026"** (phải là 01/01/2027); tuần dài 8–9 ngày; tên đề tài sai chính tả; không đánh số mục; email cá nhân. |
| **TỔNG** | **100%** |  | **55,00%** | **Đạt – Trung bình. Tư duy tốt ở điểm AI; nội dung nghiệp vụ còn mỏng.** |

**Điều kiện đạt (Mục 3.1):** tổng 55,00% ≥ 50% ✓; không tiêu chí nào mức 0 ✓; Trung thực mức 3 ✓.

## 2. Điểm mạnh

1. **Trung thực về AI**: "khi thiếu API key hoặc dịch vụ không hoạt động, hệ thống ghi trạng thái chưa đánh giá thay vì bịa điểm số" — đúng tinh thần Mục 3.4 và 3.7: không biến AI thành hộp đen tạo số liệu giả. Đây là câu hay nhất trong cả 7 đề cương.
2. **Phạm vi ngoài đề tài được viết như một cam kết trách nhiệm**: không thay nhà tuyển dụng quyết định, không cam kết kiểm duyệt dữ liệu, không làm nhân sự/lương/chấm công, không video phỏng vấn, không cổng thanh toán.
3. **Nhận diện đủ chuỗi nghiệp vụ 3 bên**: doanh nghiệp thiết lập hợp tác với nhà trường → đăng tin → sinh viên ứng tuyển → xử lý hồ sơ → thông báo → thống kê; có nhật ký thay đổi quyết định tuyển dụng.
4. **Phân vai chi tiết**: 6 vai trò cho thấy đã nghĩ tới cả giáo vụ (quản lý sinh viên/ngành) chứ không chỉ doanh nghiệp – sinh viên.
5. **Chọn stack hợp lý và có kiểm tra quyền sở hữu dữ liệu** (ownership) — thứ mà nhiều đề cương bỏ qua.

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| 1 | **Không có quy tắc nghiệp vụ / ngoại lệ nào được viết ra** — 6 vai trò nhưng không rõ ai được làm gì, khi nào. | Cao | Thêm bảng 8–10 quy tắc: doanh nghiệp phải được trường duyệt mới đăng tin; ứng tuyển tối đa 1 lần/công việc; rút hồ sơ khi chưa xử lý; từ chối thì khóa ứng tuyển; tin hết hạn tự đóng; ai được xem CV; AI chỉ gợi ý, nhà tuyển dụng quyết định. |
| 2 | **Không có yêu cầu bảo vệ dữ liệu cá nhân.** Hệ thống lưu CV, email, số điện thoại, lịch sử ứng tuyển của sinh viên — là dữ liệu cá nhân. | Cao | Bổ sung: đồng ý khi tạo CV/ứng tuyển; doanh nghiệp chỉ xem CV của ứng viên đã ứng tuyển tin của mình; thời hạn lưu; quyền rút/xóa; dẫn Nghị định 13/2023/NĐ-CP và Luật 91/2025/QH15. |
| 3 | **Chi tiết AI quá mỏng**: chưa nêu dùng mô hình/API nào, dữ liệu nào gửi đi, chi phí, giới hạn tần suất, tiêu chí đánh giá "điểm phù hợp" có đúng không, kết quả AI lưu ở đâu. | Cao | Thêm: nhà cung cấp/mô hình, chỉ gửi văn bản CV + mô tả công việc (không gửi thông tin định danh), giới hạn lượt/ngày, hiển thị rõ "điểm do AI gợi ý — chưa được kiểm chứng", cách đánh giá độ hợp lý trên 10–20 CV mẫu. |
| 4 | **Không có yêu cầu phi chức năng có ngưỡng** (chỉ nêu tên "yêu cầu phi chức năng" ở tuần 2). | Cao | Đặt ngưỡng: tìm kiếm tin tuyển dụng ≤ 1 s với 2.000 tin; upload CV ≤ 5 MB; gửi email thông báo trong ≤ 1 phút; 100 người dùng đồng thời. |
| 5 | **Phạm vi quá rộng so với 10 tuần, một sinh viên**: 6 vai trò, CV, tuyển dụng, hợp tác, thông báo email, AI, thống kê, nhật ký, kiểm thử tự động. | Cao | Xếp MoSCoW: Must = đăng ký/đăng nhập, hồ sơ, đăng tin, ứng tuyển, xử lý hồ sơ, phân quyền; Should = hợp tác, thông báo email, AI; Could = thống kê nâng cao. Cắt phần Should nếu trượt tiến độ. |
| 6 | **Kế hoạch lỗi ngày**: tuần 3 ghi "26/12 – 1/12/2026"; tuần 1 dài 8 ngày, tuần 2 dài 9 ngày. | Trung bình | Sửa thành 26/12/2026 – 01/01/2027; chuẩn hóa mỗi tuần 7 ngày; thêm cột sản phẩm bàn giao. |
| 7 | **Tên đề tài sai chính tả**: "Auto Carrer Bride" (cả tiếng Việt và tiếng Anh). | Trung bình | Sửa thành **Auto Career Bridge** trên toàn bộ đề cương/báo cáo. |
| 8 | **Thiếu khảo sát định lượng, tài liệu tham khảo, bảng rủi ro, khai báo AI/kế thừa, email trường.** | Trung bình | Bổ sung mỗi thứ vài dòng; dùng email `2121050428@student.humg.edu.vn`. |

## 4. Câu hỏi phản biện gợi ý

1. Doanh nghiệp tự đăng ký rồi đăng tin ngay được không, hay phải được trường xác nhận hợp tác trước? Ai xác nhận?
2. Một sinh viên nộp cùng một CV cho 13 tin trong 10 phút — hệ thống có chặn không? AI có bị gọi 13 lần không, chi phí bao nhiêu?
3. AI cho điểm phù hợp 85/100 nhưng nhà tuyển dụng thấy ứng viên không phù hợp. Hệ thống ghi nhận việc này ở đâu, và ảnh hưởng gì tới quyết định?
4. Ứng viên yêu cầu rút CV và xóa dữ liệu. Doanh nghiệp đã tải CV về máy — em xử lý tới đâu?
5. Trường đại học và Giáo vụ khác nhau ở chức năng nào? Vì sao cần cả hai vai trò?
6. Kế hoạch tuần 3 ghi "26/12 – 1/12/2026" — em đã rà soát lại kế hoạch chưa? Tuần nào làm kiểm thử tự động cho luồng chính?

## 5. Kết luận

Đề cương **đạt**, có một điểm sáng đáng khen về cách đối xử với AI (không bịa điểm khi thiếu dữ liệu) và cách viết phạm vi ngoài đề tài. Điểm 55,00% vì phần nghiệp vụ mới ở mức liệt kê vai trò – chức năng, chưa có quy tắc/ngoại lệ, thiếu bảo vệ dữ liệu cá nhân và phạm vi quá rộng.

Ba việc làm ngay: (1) **viết 8–10 quy tắc nghiệp vụ + 1 bảng ngoại lệ**; (2) **mô tả rõ tích hợp AI và bảo vệ dữ liệu CV**; (3) **xếp ưu tiên MoSCoW và sửa lỗi kế hoạch/tên đề tài**. Khi đó đề cương đạt khoảng **65–68%**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **chưa có** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
