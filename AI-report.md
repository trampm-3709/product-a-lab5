# AI Report – LAB-5 (Product A)

Mã học viên: B123709 ｜ Đề: Product A ｜ Ngày: 21/12/2026

Các file của bài nằm ở [README.md](README.md).

## 1. Skill, prompt và cách dùng Agent ghi SWP lên GitHub Project

### 1.1 Công cụ

| Bước | Công cụ | Đầu vào | Đầu ra |
|---|---|---|---|
| Soạn PREMISE, break task, estimate, báo cáo tiến độ | Claude Code (extension VS Code), model Claude Opus 5.5 | Spec LAB-4 `lab-4/specs`, Q&A và WBS của LAB-1 | `PREMISE.md`, `task-breakdown.md`, `estimate.md`, `progress-report.md` |
| Chấm SWP | Claude Code, theo prompt chấm SWP (không dùng skill riêng của khóa học; máy không có skill chấm SWP) | Danh sách issue trong `task-breakdown.md` | `swp-report/swp-report-product-a.html` |
| Ghi SWP và giờ lên GitHub Project | Agent: Claude Code chạy script Node.js gọi GitHub CLI (`gh api`, GraphQL). Người thực hiện tự đăng nhập GitHub CLI; Agent không giữ mật khẩu | SWP đã review trong `estimate.md` và báo cáo HTML | Field SWP, Giờ ước lượng, Status, Iteration, Người phụ trách (giả định) trên từng mục |

Không dùng skill nào khác trong Claude Code. Máy làm bài không có GitHub CLI (`gh`), nên Claude Code không đọc hay ghi trực tiếp lên GitHub.

### 1.2 Prompt cho từng việc

| Việc | Công cụ | Prompt viết thế nào | Output |
|---|---|---|---|
| Tiền đề (PREMISE) | Claude Code | Đối chiếu spec LAB-4 (kèm ngày nộp) với chỗ phát sinh khi chuẩn bị break; đúng 3 phần; cột "Vì sao" phải có **nguồn cụ thể**; giả định **không ghi đè RFP**; không đổi gì thì trả đúng 1 dòng | PREMISE.md |
| Break task | Claude Code | Đúng 4 phần; nêu rõ độ hạt, khi nào tách sub-issue, DoR/DoD, cách dùng epic → issue → sub-issue; **bắt buộc tách 完納奨励金** và giải thích; cột Xử lý **chỉ dùng 4 giá trị** | task-breakdown.md |
| Chấm SWP | Claude Code | Chấm từng issue theo ma trận Scope × Complexity, xuất **một file HTML độc lập** (CSS nhúng, không phụ thuộc file ngoài, không chép RFP); có tóm tắt theo epic, bảng chi tiết **đánh dấu rõ 完納奨励金**, giả định và danh sách issue cần PL review | `swp-report/swp-report-product-a.html`, estimate.md §2 |
| Quy ra giờ | Claude Code | Yêu cầu **một quy tắc áp dụng nhất quán**; dùng lại tỷ lệ effort của LAB-1 để so được; so với LAB-1 thì **chênh do PREMISE phải trỏ đúng dòng** | estimate.md §3–5 |
| Báo cáo tiến độ | Claude Code | 4 phần (Iteration, trạng thái, burndown, rủi ro trễ); số liệu phải khớp 44 issue / 229 SWP; ghi rõ là giả lập | progress-report.md |
| README, AI-report, đối chiếu với yêu cầu nộp | Claude Code | Đưa nguyên văn yêu cầu nộp bài, yêu cầu soát từng file theo đúng thứ tự phần và cột tối thiểu | README.md, AI-report.md; sửa lại các file trên |

**Đặc điểm chung:** mỗi prompt đặt sẵn **cấu trúc bắt buộc** (số phần, tên cột, tập giá trị) và **ràng buộc chống bịa** ("nguồn cụ thể", "trỏ đúng dòng", "không ghi đè RFP"). Nhờ vậy output kiểm tra được bằng script.

### 1.3 Cách dùng Agent ghi SWP lên GitHub Project

| Bước | Nội dung |
|---|---|
| Trước khi chạy | SWP đã review: lấy từ cột "Bạn chốt" của `estimate.md`, đối chiếu với báo cáo HTML `swp-report/swp-report-product-a.html`. Quy đổi giờ theo `estimate.md` §3: 1 SWP = 4 giờ dev = 6,67 giờ tổng |
| Prompt đưa cho Agent | "Tạo repo public và GitHub Project public cho backlog LAB-5: epic → issue → sub-issue theo task-breakdown.md; ghi SWP đã review và giờ ước lượng (1 SWP = 6,67 giờ, việc làm rõ 4 giờ) cho từng issue; trạng thái, Iteration và người phụ trách giả định theo progress-report.md; điền link vào README." Agent viết script có **lưu tiến độ** (`state.json`) để chạy lại không tạo trùng, và **chạy thử không ghi** trước khi tạo thật |
| Agent được phép sửa | Tạo issue và nhãn trong repo `product-a-lab5`; gắn sub-issue; thêm mục vào Project #1; sửa field Status, SWP, Giờ ước lượng, Iteration, Người phụ trách (giả định); đóng các issue Done. **SWP chỉ ghi ở cấp issue**, sub-issue ghi điểm trong mô tả, để tổng trên Project không bị cộng hai lần |
| Kiểm tra sau khi chạy | Đọc lại toàn bộ mục trên Project bằng `gh project item-list` và so: số mục, tổng SWP, tổng giờ, số mục trong Iteration 1, phân bố trạng thái. Gọi thử repo, Project, báo cáo HTML và một issue khi **không đăng nhập** |
| Kết quả | 100 mục (17 epic, 44 issue, 39 sub-issue); **tổng SWP 229**, tổng giờ 1.554,9 (lệch 0,2 giờ so với estimate do làm tròn từng issue); 18 mục trong Iteration 1; 7 issue Done đã đóng. Lỗi phải sửa: (1) chạy thử phát hiện tổng SWP 213 vì bỏ sót điểm của 3 issue có sub-issue làm rõ, sửa trước khi tạo thật; (2) lần chạy đầu dừng vì GitHub tự thêm sub-issue vào Project, sửa script lấy mục có sẵn rồi chạy tiếp, không tạo trùng |

## 2. Quy trình review của con người, lỗi AI sinh và cách sửa

### 2.1 Con người tham gia ở đâu

| Giai đoạn | Việc của con người | Việc AI tự kiểm |
|---|---|---|
| PREMISE | Đặt yêu cầu "nguồn cụ thể", "không ghi đè RFP" | Grep từng khẳng định trong file LAB-4 trước khi ghi (ví dụ ADR-003 dòng về khóa secret, D-14) |
| Break task | Quyết định dùng GitHub Project 3 cấp; bắt buộc tách 完納奨励金 | Đếm issue, kiểm tra cột Xử lý chỉ có 4 giá trị bằng script |
| Chấm SWP | **Chạy skill, xem báo cáo HTML, chốt SWP cuối cùng** | Đặt sẵn điểm đề xuất và quy tắc quy đổi; kiểm tra tổng SWP và giờ theo epic bằng script |
| Ghi lên Project | **Chạy Agent và kiểm tra kết quả trên GitHub** | — |
| Báo cáo tiến độ | Xác nhận số liệu giả lập khớp với Project | Kiểm tra 10 + 34 = 44 issue, 42 + 187 = 229 SWP |
| Review nội dung | Review ở mức định hướng và đối chiếu với yêu cầu nộp bài: yêu cầu soát lại toàn bộ file theo đúng output đề bài; tự cài và đăng nhập GitHub CLI; xem Project sau khi tạo. Chưa rà chi tiết từng điểm SWP | — |

### 2.2 Lỗi AI sinh và cách sửa

| # | Lỗi | Phát hiện bởi | Cách sửa |
|---|---|---|---|
| 1 | **Đề bài LAB-5 tiếp tục gọi Product A là "sàn đấu giá"**, dễ kéo thiết kế về せり | AI, đối chiếu spec LAB-4 | Giữ nguyên: 相対取引 là luồng chính. Ghi lại ở đầu PREMISE |
| 2 | **Spec LAB-4 (do AI viết) tự mâu thuẫn:** cấm khóa secret trên server nhưng chức năng quản lý tài khoản lại cần khóa đó | AI, khi break task | Sửa thiết kế: chỉ một Edge Function trong Supabase giữ khóa (PREMISE #1) |
| 3 | **Spec LAB-4 tự mâu thuẫn:** 参加上限 vừa "qua version" vừa "sửa trực tiếp từng người" | AI | Hạn mức là dữ liệu master (PREMISE #2) |
| 4 | **Spec LAB-4 thiếu:** 差戻し có ở màn hình và API nhưng database không có chỗ lưu; API COR-1 không lọc được theo người yêu cầu; bản markdown thiếu API xuất CSV kế toán | AI | PREMISE #3, #4, #5 |
| 5 | **Quy tắc nghiệp vụ trái HITL:** 参加上限 từ chối cả kết quả せり đã được xác nhận tại sàn | AI | せり chỉ cảnh báo (PREMISE #8) |
| 6 | **Tổng số trong task-breakdown sai:** ghi 40 issue và 6 việc làm rõ, đúng là 44 issue và 7 việc; bảng issue thiếu các sub-issue làm rõ | AI, đếm lại bằng script | Sửa số, thêm sub-issue |
| 7 | **Cột so sánh trong estimate không nhất quán:** chỗ cộng 4 giờ làm rõ, chỗ không | AI, kiểm tra cộng trừ bằng script | Mọi dòng cùng cộng giờ làm rõ; tổng khớp 1.554,7 giờ |
| 8 | **Hai issue vượt độ hạt khi chấm** (I-15-01b chấm 9 SWP, I-16-01 10 SWP), trái với nguyên tắc tối đa 3 ngày | AI, khi chấm SWP | Ghi trong estimate là cần tách sub-issue. Đã tách trên Project: I-15-01b1, I-15-01b2, I-16-01a, I-16-01b |
| 9 | **Không đọc được GitHub Project thật** (không có `gh`), nên báo cáo tiến độ là số liệu giả lập dựng từ file | AI tự báo | Ghi rõ "giả lập" ở đầu báo cáo; người thực hiện đối chiếu với Project |
| 10 | **Báo cáo chấm SWP và estimate cùng do AI chấm**, nên không có góc nhìn độc lập; điểm trùng nhau ở cả 8 issue mẫu | AI tự đánh dấu | Ghi rõ trong báo cáo HTML và estimate là "đề xuất, chờ PL chốt"; báo cáo liệt kê riêng các issue cần PL review |
| 11 | **Hai epic E09 (完納奨励金) và E16 là cận dưới** vì còn chờ khách trả lời | AI tự đánh dấu | Ghi rõ trong estimate, rủi ro trong progress-report |
| 12 | **Bản đầu các file chưa khớp yêu cầu nộp:** PREMISE thiếu cột "Ảnh hưởng tới issue/estimate" và "Các phương án ở LAB-4"; cột Xử lý của task-breakdown chưa trỏ dòng PREMISE; README thiếu mã học viên và `#số — tên` epic; một quyết định (khóa tài khoản dựa vào `is_active`) chỉ ghi ở task-breakdown, chưa có trong PREMISE | **Con người** (đưa yêu cầu nộp bài) | Soát lại từng file theo yêu cầu; thêm PREMISE #10 và G-7; cập nhật mọi link "PREMISE dòng n" |
| 13 | **Tên thật của người làm nằm trong file** sẽ đưa lên repo public | AI, khi soát luật public | Thay bằng mã học viên |

## 3. Hiệu quả và hạn chế

### 3.1 Hiệu quả

- **Break task phát hiện lỗi của chính spec LAB-4:** 10 điểm phải sửa trước khi làm. Nếu không phát hiện lúc này, sẽ thành bug hoặc thành câu hỏi giữa sprint.
- **Số liệu khớp xuyên suốt:** 44 issue và 229 SWP giống nhau ở task-breakdown, estimate, progress-report. Mỗi số đều kiểm bằng script.
- **Truy vết được:** mỗi chênh lệch so với LAB-1 trỏ đúng dòng PREMISE; mỗi issue ghi spec nguồn.
- **完納奨励金 tách riêng** với lý do rõ, nên phần bị chặn không kéo cả backlog dừng theo.

### 3.2 Hạn chế

| Hạn chế | Nguyên nhân | Nên làm trong thực tế |
|---|---|---|
| Báo cáo tiến độ là giả lập, không đọc từ Project | Không có GitHub CLI; bài tập yêu cầu giả lập | Cài `gh`, cho AI đọc Project rồi tính burndown từ dữ liệu thật |
| Hệ số 1 SWP = 4 giờ dev chưa được kiểm chứng | Chưa có số liệu tốc độ thật | Hiệu chỉnh sau 1–2 Iteration |
| Điểm SWP do cùng một AI chấm cho cả báo cáo và estimate | Máy không có skill chấm SWP riêng của khóa học | Dùng skill chấm độc lập, hoặc cho người thứ hai chấm mù rồi so |
| Cập nhật task-breakdown chưa theo kịp estimate (2 issue cần tách) | Làm tuần tự, sửa ở file sau | Sửa ngược file trước ngay khi phát hiện |
| Spec và giả định chưa có khách xác nhận | Khách hư cấu | Họp chốt các issue làm rõ trước Iteration 2 |

### 3.3 Thời gian, effort, token

| Hạng mục | Ghi nhận |
|---|---|
| Soạn 6 tài liệu với Claude Code | Khoảng 14:00–15:00 ngày 21/12/2026 |
| Agent ghi SWP lên Project, thao tác GitHub Project | Khoảng 1 giờ (cài và đăng nhập GitHub CLI, tạo repo, Project, 100 mục, kiểm tra) |
| Phân bổ effort của AI (ước lượng) | PREMISE 20%, task-breakdown 30%, estimate 25%, progress-report 15%, README + AI-report 10% |
| Token | Không đo được trong phiên. Phần tốn nhiều nhất: đọc lại spec LAB-4 và WBS LAB-1 để đối chiếu |
| Cách tiết kiệm | Grep đúng đoạn cần thay vì đọc lại toàn bộ file; dùng script để đếm và cộng |
