# Triển khai đồ án tốt nghiệp (ĐATN) cùng AI

> Bản tóm tắt ngắn gọn, rõ ràng lời chia sẻ và một vài gợi ý bổ sung thực tế dành cho sinh viên.

---

## 1. Tóm tắt lời chia sẻ

### Tâm thế & giá trị của ngành CNTT – AI

- Công nghệ thông tin và AI đang tạo ra cuộc cách mạng lớn, mang lại lợi thế ứng dụng trong mọi ngành nghề.
- Sinh viên trượt đồ án phần lớn do thiếu nền tảng hoặc không xác định theo nghề, chứ đồ án không hề quá khó nếu đi đúng hướng.

### Quy trình 4 bước làm ĐATN hiệu quả với AI

> Từ con số 0 chỉ mất khoảng nửa tháng nếu chăm chỉ.

1. **Bước 1 – Xây dựng nền tảng (Tuần đầu):**
   Khoan vội code. Hãy đưa đề cương cho AI để hỏi những kiến thức nền tảng cần biết theo hướng đề tài (Full-stack, BA, Test, hoặc Nghiên cứu chuyên sâu), sau đó lưu lại thành tài liệu (**Knowledge Base**) để nắm vững trước khi bắt tay vào làm.
2. **Bước 2 – Lập kế hoạch & Roadmap:**
   Nhờ AI chia giai đoạn (Pha 1, Pha 2...), xác định cách kiểm thử, tiêu chí đánh giá (đo lường, điều kiện đóng/chuyển pha) và ước tính thời gian.
3. **Bước 3 – Triển khai vòng 1 (Mức đạt 5–6 điểm):**
   Giao việc cho AI hỗ trợ thực hiện bám sát kế hoạch đã chốt. Tuyệt đối tránh thêm thắt tính năng hay sửa đổi lan man giữa chừng gây vỡ cấu trúc.
4. **Bước 4 – Nâng cấp vòng 2 (Tối ưu điểm số):**
   Sau khi xong bản chạy ổn định ở vòng 1, mới yêu cầu AI phân tích điểm yếu và lập kế hoạch nâng cấp để lấy điểm cao.

> **Lưu ý:** Luôn chủ động trao đổi với Giảng viên hướng dẫn (GVHD) khi gặp vướng mắc.

---

## 2. Gợi ý bổ sung cho sinh viên (tránh mất điểm đáng tiếc)

| Gợi ý | Nội dung |
|---|---|
| **Hiểu rõ những gì AI tạo ra** (chống "ảo giác") | Dùng AI để tăng tốc nhưng sinh viên bắt buộc phải đọc hiểu kiến trúc, luồng dữ liệu và code. Khi bảo vệ, hội đồng sẽ hỏi “Tại sao chọn giải pháp này?” chứ không chỉ xem sản phẩm chạy được hay không. |
| **Kiểm chứng và viết Test kỹ lưỡng** | AI viết code rất nhanh nhưng dễ sinh lỗi ngầm hoặc sai logic nghiệp vụ. Sinh viên nên dùng AI hỗ trợ viết thêm kịch bản kiểm thử (Unit Test, Test chức năng) và tự tay chạy thử các luồng chính để làm bằng chứng bảo chứng chất lượng trong báo cáo. |
| **Minh bạch quá trình sử dụng AI** | Nên lưu lại lịch sử các câu lệnh (prompt) quan trọng, cách phân rã bài toán và quá trình kiểm thử sản phẩm AI tạo ra để đưa vào phụ lục nếu bộ môn hoặc GVHD yêu cầu. |
| **Chốt lịch báo cáo tiến độ với GVHD theo từng pha** | Thay vì đợi làm xong hết mới hỏi, hãy báo cáo ngay khi xong Bước 2 (chốt kế hoạch/đặc tả) và Bước 3 (xong bản chạy được vòng 1) để kịp thời điều chỉnh nếu lệch hướng đề tài. |

---

## 3. Tạo file KB – Plan – Roadmap mẫu (xuất MD theo trình tự trên)

Tệp Markdown này cung cấp khung tài liệu mẫu đầy đủ cho sinh viên làm Đồ án tốt nghiệp cùng AI theo đúng trình tự 4 phần:

- **Phần 1 – Knowledge Base (KB):** Kèm prompt mẫu hỏi AI từ đề cương, khung tổng hợp kiến thức theo 4 mảng (nghiệp vụ, phân tích thiết kế, công nghệ, đặc thù đề tài) và checklist tự kiểm tra mức độ hiểu bài.
- **Phần 2 – Kế hoạch triển khai (Master Plan):** Bảng phân chia 4 pha cho Vòng 1 (mức đạt 5–6 điểm) kèm sản phẩm đầu ra, cách kiểm thử, tiêu chí đóng pha (DoD) và quy tắc đóng băng phạm vi.
- **Phần 3 – Roadmap chi tiết Vòng 1:** Lịch trình triển khai từng ngày (mẫu 12 ngày) từ thiết kế, dựng CSDL/API, ghép giao diện đến kiểm thử và chốt tiến độ với GVHD.
- **Phần 4 & Phụ lục – Kế hoạch nâng cấp Vòng 2 & Nhật ký:** Prompt phân tích nâng điểm lên 8–9+, danh sách hạng mục ưu tiên cho 3–5 ngày cuối, cùng biểu mẫu ghi chép lịch sử dùng AI và phản hồi của GVHD.

> **Gợi ý:** Bạn có thể gửi tên đề tài hoặc nội dung đề cương cụ thể (thuộc mảng Full-stack, BA, Test hay Nghiên cứu) để được điền sẵn toàn bộ phần KB, Plan và Roadmap chi tiết cho đề tài đó.
