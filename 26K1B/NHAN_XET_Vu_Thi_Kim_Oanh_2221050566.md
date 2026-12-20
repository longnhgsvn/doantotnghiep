# BẢN NHẬN XÉT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## Vũ Thị Kim Oanh — 2221050566

**Học phần:** Đồ án tốt nghiệp – Khoa CNTT, Bộ môn CNPM · **Kỳ:** TERM 26K1B · **Ngày nhận xét:** 20/12/2026
**Căn cứ:** [Graduation Project Evaluation Criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria/blob/main/GraduationProjectEvaluationCriteria.MD) — Mục 1, **Mục 2.3 (Kiểm thử)**, Mục 3.1, Mục 3.11.
**Hồ sơ:** `De_cuong_DATN_VŨ THỊ KIM OANH.docx`

> Điểm là **điểm tạm tính ở giai đoạn đề cương**, dựa trên văn bản; chưa phải điểm bảo vệ.

| Hạng mục | Nội dung |
|---|---|
| Lớp / GVHD | CNPM K67A / ThS. Nguyễn Thị Thanh (CNPM, mã CB 0801-13) |
| Đề tài | Nghiên cứu và triển khai kiểm thử tự động bằng công cụ Selenium nhằm đánh giá chất lượng website bán đồ thể thao HT Sport |
| **Hướng** | **Kiểm thử phần mềm (Mục 2.3)** |
| Đối tượng kiểm thử (SUT) | Website HT Sport — ASP.NET Core MVC: 8 danh mục, 10 thương hiệu, ~55 sản phẩm; lọc/sắp xếp, chi tiết + đánh giá, giỏ hàng, đăng nhập/đăng ký, thanh toán COD và VNPay, tin tức, chính sách đổi trả |
| Công cụ | Selenium WebDriver (Page Object Model), JMeter, OWASP ZAP, SonarQube/SonarCloud, GitHub Actions (CI/CD) |
| Môi trường | Bản chạy thử do sinh viên kiểm soát (cục bộ/staging); VNPay sandbox |
| Thời gian | 10 tuần, 09/12/2026 – 07/03/2027 |
| Email | `oanhvuu24@gmail.com` (email cá nhân) |

## 1. Kết quả đánh giá

| Tiêu chí | Trọng số | Mức | Điểm | Cơ sở chấm |
|---|---|---|---|---|
| Trung thực & tư duy phản biện | 20% | 3 | 15,00 | Phạm vi trung thực và thận trọng: không sửa mã nguồn, chỉ phát hiện – ghi nhận – đề xuất; VNPay chỉ sandbox; hiệu năng/bảo mật chỉ chạy trên bản do sinh viên kiểm soát, **không chạy trên hệ thống đang vận hành của bên thứ ba**; nói rõ chỉ Chrome, "nếu còn thời gian mới mở rộng". **Thiếu:** khai báo quyền sở hữu/cho phép với HT Sport, bảng kế thừa/AI, tự nêu hạn chế. |
| Hiểu biết chuyên môn | 25% | 3 | 18,75 | Nắm đủ kỹ thuật thiết kế test case (phân vùng tương đương, giá trị biên, bảng quyết định), phân biệt cấp độ kiểm thử, OWASP Top 10; hiểu SUT ở mức chức năng và dữ liệu; có ưu tiên theo rủi ro. **Thiếu:** quy tắc nghiệp vụ cụ thể của SUT (giá, tồn kho, mã giảm giá, phí ship), chiến lược dữ liệu kiểm thử. |
| Chất lượng sản phẩm | 25% | 2 | 12,50 | Định hướng đầy đủ: Test Scenario/Test Case, khung Page Object, chụp ảnh khi lỗi, báo cáo kết quả, ma trận truy vết, đo độ bao phủ, báo cáo hiệu năng/bảo mật/mã nguồn, CI/CD. **Thiếu toàn bộ ngưỡng đo:** không có % bao phủ mục tiêu, không có ngưỡng thời gian phản hồi/thông lượng/tỷ lệ lỗi, không có tiêu chí phân loại lỗ hổng và điều kiện dừng; không có mẫu báo cáo lỗi và công cụ quản lý lỗi. (Mức 2 ở ranh giới trên.) |
| Kỹ năng công cụ | 15% | 3 | 11,25 | Bộ công cụ đầy đủ và đúng mục đích: Selenium + POM cho chức năng, JMeter cho hiệu năng, OWASP ZAP cho bảo mật, SonarQube cho phân tích tĩnh, GitHub Actions cho CI/CD; có lý do chọn Selenium (mã nguồn mở, đa trình duyệt, đa ngôn ngữ). **Thiếu:** Git cho test script, so sánh nhanh với Playwright/Cypress. |
| Giao tiếp & thái độ | 15% | 3 | 11,25 | Kết cấu tốt: mục 5.1–5.8 rõ ràng; mỗi tuần có "Kết quả:" — dễ theo dõi tiến độ. Lỗi nhỏ: một câu lặp ở tuần 5 ("để mô phỏng thao tác…"), thiếu dấu cách "kiểm thử.Chuẩn bị", tuần 9 nhảy từ 31/01 sang 22/02 (Tết) không ghi chú, kết thúc 07/03 muộn hơn mốc chung 24/02; không đánh số mục lớn; email cá nhân; trang bìa còn ký tự số lạ. |
| **TỔNG** | **100%** |  | **68,75%** | **Đạt – Khá. Bộ công cụ và quy trình tốt; thiếu chỉ tiêu định lượng và cơ chế quản lý lỗi.** |

**Điều kiện đạt (Mục 3.1):** tổng 68,75% ≥ 50% ✓; không tiêu chí nào mức 0 ✓; Trung thực mức 3 ✓.

## 2. Điểm mạnh

1. **Đúng đặc thù hướng kiểm thử và phủ rộng có chủ đích**: chức năng (Selenium + POM) → bảo trì (CI/CD) → hiệu năng (JMeter) → bảo mật cơ bản (ZAP + OWASP Top 10) → chất lượng mã (SonarQube) → quản lý lỗi. Không chỉ "viết test chức năng".
2. **Có ý thức đo lường ngay từ đề cương**: ma trận truy vết chức năng – test case – script, tính tỷ lệ bao phủ, chỉ ra phần còn thiếu; xuất báo cáo tự động sau mỗi lần chạy CI.
3. **Tôn trọng giới hạn đạo đức và môi trường**: kiểm thử hiệu năng/bảo mật chỉ trên bản staging do mình kiểm soát, VNPay sandbox, không tác động hệ thống của bên thứ ba.
4. **Mô tả SUT đủ cụ thể** (8 danh mục, 10 thương hiệu, ~55 sản phẩm, các luồng và phương thức thanh toán) — người đọc hình dung được phạm vi kiểm thử.
5. **Kế hoạch có sản phẩm kết quả từng tuần** ("Kết quả: …") — thuận lợi cho việc theo dõi tiến độ.
6. **Nhận diện đúng rủi ro của kiểm thử tự động**: test cần chạy lại sau mỗi thay đổi giao diện → đưa CI/CD vào từ tuần 10 (nên sớm hơn).

## 3. Điểm cần bổ sung (ưu tiên giảm dần)

| # | Vấn đề | Mức | Cách sửa |
|---|---|---|---|
| **1** | **Không có chỉ tiêu định lượng/tiêu chí dừng**: đo độ bao phủ nhưng không nói bao nhiêu % là đạt; JMeter không có ngưỡng thời gian phản hồi/tỷ lệ lỗi; ZAP không có mức độ nghiêm trọng nào phải xử lý; không có điều kiện dừng. | **Nghiêm trọng** | Thêm bảng chỉ tiêu: bao phủ ≥ 80% chức năng ưu tiên cao, 100% test case ưu tiên cao được thực thi; JMeter: 50 người đồng thời → p95 ≤ 2 s, lỗi < 1%; bảo mật: 0 lỗ hổng High/Critical chưa xử lý; mục tiêu 0 lỗi về chức năng mức Major trở lên còn mở khi kết thúc. |
| **2** | **Chưa nêu HT Sport là của ai và em có quyền gì.** Đề tài cần đọc và phân tích **mã nguồn** cho SonarQube — nếu website không do em viết thì cần sự đồng ý của chủ website và quyền truy cập repo. | **Nghiêm trọng** | Ghi rõ: HT Sport do ai phát triển, văn bản/email cho phép kiểm thử và đọc mã nguồn, phạm vi được phép (chỉ staging), ranh giới đóng góp (báo cáo, script, test case thuộc về sinh viên); khai báo vào `REUSE.md`. |
| **3** | **Không có quy trình quản lý lỗi**: "ghi nhận và quản lý các lỗi phát hiện" nhưng không có công cụ (Jira/GitHub Issues), không có mẫu báo cáo lỗi, không có vòng đời/trạng thái và mức độ ưu tiên. | Cao | Thêm: mẫu báo cáo lỗi (môi trường, bước tái hiện, kết quả mong đợi/thực tế, mức độ, bằng chứng, trạng thái), công cụ quản lý, quy ước mức độ. |
| **4** | **Thiếu chiến lược dữ liệu và chống test chập chờn**: không nói cách tạo/dọn dữ liệu test (tài khoản, đơn hàng, tồn kho), cách xử lý ảnh hưởng giữa các test, cách chờ phần tử (explicit wait), xử lý test flaky. | Trung bình | Bổ sung: dữ liệu test riêng và reset trước mỗi lần chạy; explicit wait; ghi lại tỷ lệ flaky; chụp ảnh + log khi fail (đã có chụp ảnh — nói thêm log). |
| **5** | **5 loại kiểm thử trong 10 tuần, một sinh viên — rủi ro dàn mỏng.** | Trung bình | Xếp ưu tiên: Selenium + CI là Must; JMeter là Should; ZAP cơ bản và SonarQube là Could (hoặc chạy ở mức quét nhanh, báo cáo ngắn). Ghi rõ mức tối thiểu chấp nhận được. |
| **6** | **Kế hoạch**: tuần 9 nhảy từ 31/01 sang 22/02 (Tết) không ghi chú; kết thúc 07/03/2027 muộn hơn mốc 24/02; tuần 5 còn câu lặp; thiếu dấu cách; không cột sản phẩm bàn giao (đã có "Kết quả" trong nội dung — tốt). | Trung bình | Ghi rõ nghỉ Tết; nén kế hoạch về trước 24/02; rà soát lỗi gõ; đưa CI/CD lên tuần 5–6 thay vì tuần 10 (để test chạy tự động sớm). |
| **7** | **Thiếu tài liệu tham khảo** (ISTQB, Selenium docs, OWASP Top 10, JMeter, SonarQube). | Trung bình | Thêm 5–6 mục, trích tại vị trí dùng. |
| **8** | **Hình thức**: không đánh số mục lớn; email cá nhân; trang bìa có ký tự số thừa; ngày ký trống. | Thấp | Rà soát template, dùng email trường. |

## 4. Câu hỏi phản biện gợi ý

1. HT Sport là website của ai? Em có văn bản cho phép đọc mã nguồn và chạy kiểm thử trên bản staging không?
2. Độ bao phủ bao nhiêu thì em dừng? Con số ấy lấy ở đâu ra, và nó đo theo chức năng hay theo test case?
3. 50 người dùng đồng thời vào trang danh sách sản phẩm: em kỳ vọng thời gian phản hồi bao nhiêu, tỷ lệ lỗi bao nhiêu? Đo ở đâu?
4. ZAP báo 20 cảnh báo, trong đó 3 mức High. Em phân loại thế nào, cảnh báo nào bỏ qua được, vì sao?
5. Giao diện website đổi tên nút "Thêm vào giỏ" thành icon. Bao nhiêu script Selenium phải sửa? Vì sao em chọn Page Object Model?
6. Test chạy 10 lần thì 1 lần fail ngẫu nhiên. Nguyên nhân thường gặp và em xử lý thế nào?
7. Trong 10 tuần em làm 5 loại kiểm thử. Nếu tuần 8 mới xong Selenium thì phần nào em cắt?

## 5. Kết luận

Đề cương **đạt – Khá (68,75%)**, đúng hướng kiểm thử, bộ công cụ và quy trình được chọn hợp lý, có ý thức về bao phủ, truy vết, CI/CD và giới hạn đạo đức khi kiểm thử hệ thống ngoài.

Khoảng cách tới mức tốt hơn nằm ở **các con số và quy trình lỗi**: (1) **thêm bảng chỉ tiêu có ngưỡng và tiêu chí dừng**; (2) **làm rõ quyền sở hữu HT Sport và quyền đọc mã nguồn**; (3) **bổ sung mẫu báo cáo lỗi, công cụ quản lý lỗi và chiến lược dữ liệu test**, đồng thời xếp ưu tiên để tránh dàn mỏng 5 loại kiểm thử. Khi đó đề cương đạt khoảng **78–82%**.

---

*Phụ lục — Checklist trước bảo vệ: khai báo kế thừa/AI **chưa có** · ma trận truy vết **có trong kế hoạch** · kịch bản demo **chưa nêu** · ≥ 3 hạn chế **chưa nêu** · tự đánh giá 0–4 **chưa có** · biên bản góp ý **chưa có**.*
