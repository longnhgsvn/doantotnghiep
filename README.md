# Graduation Project Reviews — Software Engineering (ĐATN)

Instructor review notes and feedback for graduation projects (đồ án tốt nghiệp) of the **Software Engineering** major, Faculty of Information Technology, Hanoi University of Mining and Geology (HUMG).

The repository is organised **by term/cohort: one folder per term**. Each folder holds one Markdown review per student.

> **Advisory only.** These documents are reviewer notes and suggested scores. They do not replace official grades, the defence panel's decision, or the institution's academic regulations.

---

## English

### Repository structure

```
.
├── README.md
├── TERM 26K1A/
│   └── ...
└── TERM 26K1B/
    └── ...
```

| Path | Meaning |
|---|---|
| `TERM <code>/` | One folder per term/cohort, e.g. `TERM 26K1A`, `TERM 26K1B` |
| `NHAN_XET_<Name>_<StudentID>.md` | Review of a **proposal** (đề cương), Markdown (UTF-8) |
| `..._v2.md`, `..._Kiem_thu_...md` | A later revision of the proposal, or a change of project direction |
| `DANH_GIA_TRIEN_KHAI_<Name>_<StudentID>_<YYYYMMDD>.md` | Mid-term review of an **implementation** based on repository evidence (code, commits, documents, tests) |
| `PHAN_BIEN_<Name>_<StudentID>.md` | **Defence reviewer report** (phiếu phản biện) for the final report (term 26K1A) |

### What each review contains

**Proposal review (`NHAN_XET_...md`)** — a review of one submitted proposal document:

1. **Header** — term, review date, evaluation criteria source, reviewed file.
2. **Project information** — student, ID, class, supervisor, title, project direction, technology stack, schedule.
3. **Result table** — five criteria with weights, level 0–4, converted score, and the evidence behind each level.
4. **Strengths** — what the proposal does well, with references to the text.
5. **Gaps to fix** — prioritised, with a concrete action for each.
6. **Suggested defence questions** — questions a supervisor or panel may ask.
7. **Conclusion** — score, what is needed to reach the next level.
8. **Appendix** — quick check against the pre-defence checklist.

**Defence reviewer report (`PHAN_BIEN_...md`)** — a report on the final thesis:

1. Project information · 2. Score summary by criterion · 3. Summary of the reviewed content · 4. Detailed comments by criterion · 5. Comments by review-form headings (presentation, necessity, objectives, references, method, results, creativity, issues to fix) · 6. Strengths · 7. Limitations and required changes · 8. Defence questions · 9. Recommendation (eligible / eligible with conditions) · 10. Evidence checked.

### Scoring scheme

Levels **0–4** per criterion (0 = none/serious violation · 1 = superficial · 2 = minimum met · 3 = mastery with evidence · 4 = exceeds requirements):

| Criterion | Weight |
|---|---|
| Integrity & critical thinking | 20% |
| Domain knowledge | 25% |
| Product quality | 25% |
| Tool proficiency (AI, Git, tools, progress management) | 15% |
| Communication & attitude | 15% |

- Criterion score = weight × level / 4; **total = sum**, expressed as a percentage.
- **Pass conditions (suggested):** total ≥ 50%, no criterion at level 0, integrity at level 3 (level 2 = must remediate and be re-assessed before the defence), all other criteria ≥ level 2.
- The detailed criteria are chosen according to the **project direction**: 2.1 Full-stack development, 2.2 Front-end development, 2.3 Testing, 2.4 Systems analysis and design (business analysis).
- In the defence reviewer reports (term 26K1A) the total is converted to a **/10** scale (total % / 10) and the recommendation follows the review form.

The full rubric: <https://github.com/longnhgsvn/graduation-project-evaluation-criteria> (`GraduationProjectEvaluationCriteria.MD`).

### How to read the reviews

- **Tentative scores.** Proposal reviews assess the *readiness of the proposal at submission time*, based only on the submitted document. They are not defence scores — criteria that depend on the product (code quality, testing, demo, Git, AI declaration) can only be confirmed when the product exists.
- **Evidence-based.** Each level must point to something observable in the document (a rule, a table, a plan, a reference). *No evidence, no points.*
- **Two numbers per review.** The **original submission** and, where available, an **upgraded revision** (e.g. `_v2`) can be reviewed separately; the file name makes clear which version is being read.
- **Direction matters.** A proposal is scored against the criteria of its own direction (2.1–2.4), not against a single "coding" standard.

### Adding a new term

1. Create a folder named `TERM <code>` (same spelling as the term code, e.g. `TERM 26K1A`).
2. Add one Markdown file per student, named `NHAN_XET_<Name>_<StudentID>.md` (or `PHAN_BIEN_<Name>_<StudentID>.md`).
3. Keep the section structure above so reviews stay comparable across terms.
4. Optional: add a small `README.md` inside the term folder with a summary table (student, ID, title, direction, score).

### Privacy and responsible use

- File names include the student's name and student ID because they are needed for identification.
- **Do not commit** phone numbers, personal email addresses, API keys, passwords, or unpublished personal data. (A review may mention an email only when the email itself is an administrative remark.)
- Review notes are advisory and work in progress; they may be revised and should not be treated as final grades.
- When re-using the rubric, cite its source repository.

---

## Tiếng Việt

### Giới thiệu

Kho này tập hợp **các bản nhận xét và góp ý của giảng viên** cho đồ án tốt nghiệp (ĐATN) chuyên ngành **Công nghệ phần mềm**, Khoa Công nghệ thông tin, Trường Đại học Mỏ – Địa chất (HUMG).

Kho được tổ chức **theo từng khóa/kỳ: mỗi khóa một thư mục**. Trong mỗi thư mục là các tệp nhận xét (Markdown, UTF‑8) cho từng sinh viên.

> **Lưu ý:** đây là ghi chú nhận xét và điểm gợi ý của người nhận xét. Tài liệu **không thay thế** điểm chính thức, kết luận của hội đồng bảo vệ hay quy chế đào tạo của nhà trường.

### Cấu trúc kho

```
.
├── README.md
├── TERM 26K1A/
│   └── ...
└── TERM 26K1B/
    └── ...
```

| Đường dẫn | Ý nghĩa |
|---|---|
| `TERM <mã>/` | Mỗi khóa/kỳ một thư mục, ví dụ `TERM 26K1A`, `TERM 26K1B` |
| `NHAN_XET_<Họ tên>_<MSSV>.md` | Nhận xét **đề cương** đồ án, định dạng Markdown (UTF‑8) |
| `..._v2.md`, `..._Kiem_thu_...md` | Bản sửa đổi sau của đề cương, hoặc hướng đề tài được thay đổi |
| `DANH_GIA_TRIEN_KHAI_<Họ tên>_<MSSV>_<YYYYMMDD>.md` | Đánh giá **triển khai** giữa kỳ dựa trên bằng chứng trong kho mã (code, commit, tài liệu, kiểm thử) |
| `PHAN_BIEN_<Họ tên>_<MSSV>.md` | **Phiếu phản biện** đồ án (báo cáo cuối kỳ, áp dụng cho TERM 26K1A) |

### Nội dung mỗi bản nhận xét

**Bản nhận xét đề cương (`NHAN_XET_...md`)** gồm 8 phần:

1. **Đầu file** — kỳ, ngày nhận xét, căn cứ tiêu chí, tệp được nhận xét.
2. **Thông tin đề cương** — sinh viên, MSSV, lớp, GVHD, tên đề tài, hướng đề tài, công nghệ, tiến độ.
3. **Bảng kết quả** — 5 tiêu chí kèm trọng số, mức 0–4, điểm quy đổi và phần cơ sở chấm.
4. **Điểm mạnh** — nêu kèm dẫn chứng trong văn bản.
5. **Điểm cần bổ sung** — xếp theo mức ưu tiên, mỗi mục có việc cần làm cụ thể.
6. **Câu hỏi phản biện gợi ý** — những câu GVHD/hội đồng có thể hỏi.
7. **Kết luận** — điểm hiện tại và việc cần làm để lên mức cao hơn.
8. **Phụ lục** — đối chiếu nhanh với danh mục kiểm tra trước bảo vệ.

**Phiếu phản biện (`PHAN_BIEN_...md`)** gồm 10 phần: thông tin dự án; tổng hợp điểm theo tiêu chí; tóm tắt nội dung đã đọc; nhận xét chi tiết theo tiêu chí; nhận xét theo các mục của phiếu phản biện (hình thức, tính cấp thiết, mục tiêu – nội dung, tài liệu tham khảo, phương pháp, kết quả, sáng tạo – ứng dụng, vấn đề cần bổ sung); điểm mạnh; hạn chế và yêu cầu chỉnh sửa; câu hỏi phản biện; đề nghị (được bảo vệ / có điều kiện / không); minh chứng đã kiểm tra.

### Cách chấm điểm

Mỗi tiêu chí chấm theo **mức 0–4** (0 = không có/vi phạm nghiêm trọng · 1 = sơ sài · 2 = đạt tối thiểu · 3 = làm chủ, có bằng chứng · 4 = vượt yêu cầu):

| Tiêu chí | Trọng số |
|---|---|
| Phẩm chất và tư duy (trung thực, tư duy phản biện, giải quyết vấn đề) | 20% |
| Hiểu biết chuyên môn | 25% |
| Chất lượng sản phẩm | 25% |
| Kỹ năng sử dụng công cụ (AI, Git, công cụ, quản lý tiến độ) | 15% |
| Giao tiếp và thái độ | 15% |

- Điểm tiêu chí = trọng số × mức / 4; **tổng = cộng các tiêu chí**, quy về phần trăm.
- **Điều kiện đạt (gợi ý):** tổng ≥ 50%, không tiêu chí nào ở mức 0, trung thực học thuật đạt mức 3 (nếu mức 2 phải khắc phục và đánh giá lại trước bảo vệ), các tiêu chí còn lại từ mức 2 trở lên.
- Tiêu chí chi tiết lấy theo **hướng đề tài**: 2.1 Lập trình full-stack, 2.2 Lập trình giao diện, 2.3 Kiểm thử, 2.4 Phân tích và thiết kế hệ thống (phân tích nghiệp vụ).
- Ở phiếu phản biện (TERM 26K1A), tổng điểm được quy đổi thang **/10** (tổng % chia 10) và kết luận theo mẫu phiếu.

Bộ tiêu chí đầy đủ: <https://github.com/longnhgsvn/graduation-project-evaluation-criteria> (`GraduationProjectEvaluationCriteria.MD`).

### Cách đọc bản nhận xét

- **Điểm là điểm tạm tính.** Bản nhận xét đề cương đánh giá *mức độ sẵn sàng của đề cương tại thời điểm nộp*, chỉ dựa trên văn bản đề cương — không phải điểm bảo vệ. Các tiêu chí gắn với sản phẩm (chất lượng mã, kiểm thử, demo, Git, khai báo AI) chỉ xác nhận được khi có sản phẩm.
- **Mỗi mức điểm đều phải có bằng chứng** quan sát được trong văn bản (quy tắc, bảng, kế hoạch, tài liệu tham khảo). *Không có bằng chứng thì không có điểm.*
- **Một sinh viên có thể có nhiều bản.** Bản gốc và bản nâng cấp (ví dụ `_v2`) được nhận xét riêng; tên tệp cho biết đang đọc bản nào.
- **Đúng hướng đề tài.** Đề cương được chấm theo tiêu chí của chính hướng đó (2.1–2.4), không dùng một thang chung cho mọi hướng.

### Thêm một khóa mới

1. Tạo thư mục `TERM <mã>` (viết đúng mã kỳ, ví dụ `TERM 26K1A`).
2. Thêm mỗi sinh viên một tệp Markdown, đặt tên `NHAN_XET_<Họ tên>_<MSSV>.md` (hoặc `PHAN_BIEN_<Họ tên>_<MSSV>.md`).
3. Giữ cấu trúc mục như trên để các khóa so sánh được với nhau.
4. (Tùy chọn) thêm `README.md` nhỏ trong thư mục khóa: bảng tổng hợp sinh viên, MSSV, tên đề tài, hướng, điểm.

### Riêng tư và sử dụng có trách nhiệm

- Tên tệp có họ tên và MSSV vì mục đích nhận diện.
- **Không đưa lên kho** số điện thoại, email cá nhân, khóa API, mật khẩu hay dữ liệu cá nhân chưa công bố. (Bản nhận xét chỉ nhắc email khi chính email đó là điểm cần góp ý về hành chính.)
- Bản nhận xét là ý kiến góp ý, có thể được cập nhật; không dùng làm điểm chính thức.
- Khi trích dẫn lại bộ tiêu chí, ghi rõ nguồn.

---

*Maintainer: Ngô Hùng Long · Criteria: [graduation-project-evaluation-criteria](https://github.com/longnhgsvn/graduation-project-evaluation-criteria)*
