# Task breakdown – Product A (LAB-5)

| | |
|---|---|
| Căn cứ | Spec LAB-4 `lab-4/specs` (nộp 20/12/2026) và [PREMISE.md](PREMISE.md) của LAB-5 |
| Công cụ | GitHub Issues + GitHub Project |
| Cập nhật | 21/12/2026 |

Mã issue trong file này (`E04`, `I-04-02`, `I-04-02a`) là **mã tạm**. Khi tạo trên GitHub, mã tạm được ghi ở đầu tiêu đề để tra ngược; số issue `#n` do GitHub tự sinh.

## 1. Nguyên tắc chia task

### 1.1 Ba cấp trên GitHub Project

| Cấp | Là gì | Trên GitHub | Ví dụ |
|---|---|---|---|
| **Epic** | Một nhóm chức năng của LAB-1 (F01–F16), cộng một epic nền tảng | Issue gắn nhãn `epic`; các issue con gắn làm sub-issue | `E04 相対取引` |
| **Issue** | Một phần **giao được và demo được**: đủ DB + API + màn hình + test cho một hành vi | Sub-issue của epic | `I-04-02 差戻し và sửa nháp` |
| **Sub-issue** | Một bước của issue cần làm riêng hoặc review riêng | Sub-issue của issue | `I-04-02a Migration + function return_trade()` |

Không dùng quá 3 cấp. Việc nhỏ hơn sub-issue ghi bằng checklist trong mô tả issue.

### 1.2 Độ hạt

- **Một issue** do một người làm trong **tối đa 3 ngày công**, và kết thúc bằng một thứ demo được trên môi trường staging.
- **Chia theo lát dọc** (một hành vi từ DB đến màn hình), không chia theo tầng ("làm hết API" rồi "làm hết màn hình"). Lý do: quy tắc nghiệp vụ nằm trong function Postgres (ADR-003), nên API và màn hình chỉ test được khi function đã có.
- **Một issue chỉ gắn với một màn hình chính** (SCR-xx). Phần dùng chung (common spec, thanh ngày nghiệp vụ) có issue riêng ở epic nền tảng.

### 1.3 Khi nào tách sub-issue

Tách sub-issue khi có **ít nhất một** trong các điều kiện sau:

1. **Có migration DB** làm đổi bảng hoặc dữ liệu có sẵn. Migration làm trước và review riêng, vì khó quay lại.
2. **Có ràng buộc đặc thù** (mục 3): pháp lý, tiền, HITL. Phần mang ràng buộc tách ra để có người review riêng và test riêng.
3. **Ước lượng vượt 3 ngày.**
4. **Một phần bị chặn** bởi câu hỏi chưa có đáp án. Tách phần bị chặn ra để phần còn lại làm được.
5. **Cần môi trường khác:** Edge Function, job trên Supabase Cron, dịch vụ AWS.

### 1.4 Definition of Ready (DoR): issue được kéo vào làm khi

- [ ] Có **tham chiếu spec**: SCR / FT / API / DB-xx / D-xx. Màn hình chưa có detail design thì tham chiếu Function specifications LAB-1 và prototype LAB-2 (G-6)
- [ ] Có **tiêu chí nghiệm thu** dạng Given / When / Then, gồm cả trường hợp bị từ chối (mã E_xx)
- [ ] Ghi rõ **role nào được làm, role nào bị chặn**
- [ ] **Không còn câu hỏi mở** làm đổi hành vi. Còn câu hỏi thì tạo issue làm rõ (nhãn `clarification`), issue chính để trạng thái `Blocked`
- [ ] Issue phụ thuộc đã xong, hoặc ghi rõ thứ tự

### 1.5 Definition of Done (DoD): issue được đóng khi

- [ ] Code và migration đã merge; migration chạy được trên DB trống và DB có dữ liệu seed
- [ ] **Function Postgres có test SQL** (PGlite như LAB-2), gồm trường hợp hợp lệ và mọi mã từ chối
- [ ] **Test phân quyền:** role không được phép gọi API thì nhận 403
- [ ] **Audit được ghi** cho thao tác ghi, kể cả thao tác bị từ chối
- [ ] Ngày nghiệp vụ tính theo JST
- [ ] **Review:** 1 người. Nhãn `constraint:money` hoặc `constraint:legal` cần **2 người**, trong đó 1 người hiểu nghiệp vụ
- [ ] Demo trên staging; nếu hành vi khác spec thì cập nhật spec (file xlsx là bản chính, H-6)
- [ ] Không có secret trong code, log hay mô tả issue

### 1.6 Quy ước trên GitHub Project

| Thành phần | Giá trị |
|---|---|
| Tiêu đề | `[I-04-02] SCR-10 差戻し và sửa nháp` |
| Status | Backlog → Ready (đạt DoR) → In progress → Review → Done; thêm `Blocked` |
| Field tùy chỉnh | `Epic`, `Spec ref`, `Estimate (ngày)`, `Priority` (P0 / P1, theo LAB-1), `Phase` |
| Nhãn | `epic`, `db`, `api`, `ui`, `job`, `infra`, `clarification`, `constraint:legal`, `constraint:money`, `hitl` |
| View | Board theo Status · Bảng theo Epic · Danh sách `Blocked` + `clarification` để họp với khách |

## 2. Bảng Spec → issue

Mã issue `I-xx-xx` là tiền tố trong tiêu đề issue trên GitHub Project (ví dụ `[I-04-02] …`). Gõ mã vào ô tìm kiếm của Project để ra số `#n`.

| Spec (mã / file LAB-4, hoặc dòng PREMISE) | Epic | Issue / sub-issue | Phần spec chưa thành issue và vì sao |
|---|---|---|---|
| H-1, PREMISE #6 | E00 Nền tảng | I-00-01 Hạ tầng job: Supabase Cron + pg_net | — |
| CMN-3, CS-01..12, H-2 của SCREEN-DESIGN | E00 Nền tảng | I-00-02 Thanh ngày nghiệp vụ và common spec | — |
| P-21, P-22 | E00 Nền tảng | I-00-03 Hạ tầng production: gói trả phí, PITR, diễn tập khôi phục | Làm sau khi khách chọn gói hạ tầng (mục 4 #20) |
| P-15, DB-18 | E01 Xác thực, phân quyền | I-01-01 RLS giới hạn đọc theo role | — |
| P-17, H-4 | E01 Xác thực, phân quyền | I-01-02 MFA TOTP, bắt buộc `aal2`<br>a) Bật MFA, màn hình đăng ký · b) Kiểm tra `aal2` ở API và `require_role()` | — |
| SCR-02, ACC-1..3, PREMISE #1, G-5 | E01 Xác thực, phân quyền | I-01-03 SCR-02 quản lý tài khoản<br>a) Edge Function `admin-accounts` · b) Function SQL đọc `auth.users` · c) Màn hình SCR-02 | — |
| DB-20, P-19 | E01 Xác thực, phân quyền | I-01-04 Audit sự kiện đăng nhập, đổi quyền | — |
| DB-01, P-01, PREMISE #9, G-1, G-2 | E02 Người tham gia, tư cách | I-02-01 Lịch sử tư cách<br>a) Migration: bỏ UNIQUE, ràng buộc kỳ không chồng nhau, chuyển dữ liệu cũ · b) `trade_block_reason()` lấy dòng theo ngày · c) API PAR-5..7 | — |
| SCR-03 | E02 Người tham gia, tư cách | I-02-02 SCR-03/05 danh sách, tab, lọc theo căn cứ | — |
| SCR-04, DB-02, DB-04 | E02 Người tham gia, tư cách | I-02-03 SCR-04 chi tiết, cấp mới, đổi trạng thái, email<br>c) Làm rõ sự đồng ý nhận mail (`clarification`) | — |
| D-11, H-5, PREMISE #2, #8 | E02 Người tham gia, tư cách | I-02-04 参加上限<br>a) Cột `daily_limit_jpy` + PAR-8 · b) Kiểm tra: 相対 chặn, せり cảnh báo · c) TRD-7 + hiển thị ở SCR-10 | — |
| DB-24, G-3 | E02 Người tham gia, tư cách | I-02-05 Job chuyển 失効 lúc 00:10 JST | — |
| P-25, D-18 | E03 Lô, 目利き | I-03-01 SCR-06/07/08: hoàn thiện, thử tablet tại bến | — |
| FT-03-04, DB-12, D-17 | E03 Lô, 目利き | I-03-02 SCR-09 điều chỉnh thuộc tính lô<br>c) Làm rõ ảnh hưởng tới giao dịch đã chốt (`clarification`) | Blocked bởi I-03-02c |
| SCR-10, D-09 | E04 相対取引 | I-04-01 SCR-10: lọc người mua theo quyền mua, phím tắt, tự tải lại | — |
| SCR-10 B-11/B-12, DB-25 (PREMISE #3) | E04 相対取引 | I-04-02 差戻し và sửa nháp<br>a) Migration + function `return_trade()` · b) API TRD-3, TRD-8 + màn hình | — |
| SCR-11 | E04 相対取引 | I-04-03 SCR-11: lọc trạng thái giao hàng, dòng tổng | — |
| SCR-12, D-04 | E05 せり | I-05-01 SCR-12: lọc quyền mua せり, giờ không ở tương lai, bảng "直近の登録" | — |
| SCR-13 | E05 せり | I-05-02 SCR-13: lọc theo phiên, CSV | — |
| DB-09, G-4 | E06 Sửa sau chốt | I-06-01 補足依頼 / 再申請<br>a) Migration enum `needs_info` · b) COR-3, COR-5 + màn hình | — |
| COR-4 (phụ thuộc I-14-01) | E06 Sửa sau chốt | I-06-02 Đính kèm bằng chứng cho yêu cầu sửa | Phụ thuộc I-14-01 |
| PREMISE #4 | E06 Sửa sau chốt | I-06-03 COR-1: server tự lọc theo người yêu cầu | — |
| DB-11, P-06, FT-07-04, FT-08-05 | E07 Giao hàng | I-07-01 Ngoại lệ giao hàng và tranh chấp<br>a) Migration bảng ngoại lệ, tranh chấp · b) SCR-18 · c) SCR-20 | — |
| FT-07-05 | E07 Giao hàng | I-07-02 Liên kết giao hàng – quyết toán | — |
| SCR-19 | E08 Đối soát, khóa ngày | I-08-01 SCR-19: dòng tổng, nhắc yêu cầu sửa đang chờ | — |
| PREMISE #7, D-22, D-28 | E08 Đối soát, khóa ngày | I-08-02 Batch báo cáo chạy khi khóa ngày + cảnh báo lúc 10:50 | — |
| D-23, QA#23/24 | E09 完納奨励金 | I-09-00 Làm rõ quy tắc 完納奨励金 (`clarification`) | Chi tiết ở mục 3.2 |
| FT-09-03, SCR-22 | E09 完納奨励金 | I-09-01 Ghi nhận thanh toán<br>a) Bảng `payments` + `incentive_periods` · b) SCR-22 nhập tay | Blocked bởi I-09-00 |
| FT-09-01, D-23, P-08 | E09 完納奨励金 | I-09-02 Hàm tính 完納奨励金<br>a) Hàm tính theo version · b) Test vector Appendix C | Blocked bởi I-09-00, I-10-01 |
| FT-09-02 | E09 完納奨励金 | I-09-03 Chênh lệch kỳ sau | Blocked bởi I-09-02 |
| SCR-21, FT-13-03 | E09 完納奨励金 | I-09-04 SCR-21 bản thật + hiển thị version<br>a) Màn hình · b) Bỏ bảng mock và nhãn サンプルデータ | Blocked bởi I-09-02 |
| DB-05, ADR-002, D-14 | E10 Version quy chế | I-10-01 `rule_versions` + `rule_at()` + lập ≠ duyệt + tối đa 4 lần/năm<br>a) Migration · b) Function + test ranh giới ngày | — |
| FT-10-01..04 | E10 Version quy chế | I-10-02 SCR-23 lập / duyệt / rollback | — |
| H-2, DB-17, D-29 | E11 Thông báo | I-11-01 Hạ tầng gửi: Edge Function + Amazon SES + log + thử lại 3 lần | — |
| FT-11-01..03 | E11 Thông báo | I-11-02 Sự kiện baseline + SCR-24/25<br>c) Làm rõ người nhận, ngưỡng (`clarification`) | Blocked bởi I-11-02c |
| D-28, P-10 | E12 Báo cáo, kế toán | I-12-01 Báo cáo ngày RPT-01..09<br>Mỗi nhóm báo cáo là 1 sub-issue; c) Xin mẫu báo cáo của khách (`clarification`) | Một phần Blocked bởi I-12-01c |
| FT-12-02 | E12 Báo cáo, kế toán | I-12-02 Báo cáo tháng RPT-10..12 | — |
| DB-14, DB-15, D-21, D-24, PREMISE #5 | E12 Báo cáo, kế toán | I-12-03 CSV kế toán ACT-1 + bảng lần xuất + thuế 8% | — |
| FT-13-01..02 | E13 Audit | Không có issue riêng (gộp vào I-01-04) | Audit bằng trigger, chỉ ghi thêm, đã có ở prototype; phần còn thiếu (log đăng nhập) nằm ở I-01-04 |
| DB-16, P-13 | E14 Đính kèm, lưu trữ | I-14-01 Bucket Storage riêng tư + bảng `attachments` + link có hạn | — |
| H-3, D-31 | E14 Đính kèm, lưu trữ | I-14-02 Chuyển sang S3 Glacier sau 3 năm + khôi phục | — |
| D-19, P-23, SCR-30 | E15 Vận hành | I-15-01 Offline cho tiếp nhận lô và giao hàng<br>a) Làm rõ cách cấp mã lô khi offline (`clarification`) · b1) Lưu tạm, hàng đợi · b2) Gửi lại, chống trùng, ngày ghi nhận (G-7) | Sub b tách b1/b2 vì chấm 9 SWP (estimate §2) |
| P-24 | E15 Vận hành | I-15-02 Giám sát SCR-29 | — |
| P-26, ADR-003 | E15 Vận hành | I-15-03 Load test giờ cao điểm, gồm chốt đồng thời | — |
| D-25, DB-23 | E16 Di chuyển dữ liệu | I-16-01 Công cụ nhập, đối chiếu, rehearsal<br>a) Nhập, mapping, làm sạch · b) Đối chiếu số bản ghi và số tiền, rehearsal · c) Xin file dữ liệu mẫu (`clarification`) | Thêm sub a/b vì chấm 10 SWP (estimate §4); Blocked bởi c |
| LAB-3: 6 hạng mục upsale (QR, portal, cá ngừ vây xanh…) | — | **Chưa thành issue** | Ngoài phạm vi hợp đồng; chỉ thành issue khi khách đặt hàng option |
| PREMISE LAB-4 §3: điểm "Đạt" P-16, P-20, P-27, P-28; DATABASE §4: điểm "Giữ" DB-07, DB-08, DB-10, DB-21, DB-22 | — | **Chưa thành issue** | Prototype đã làm đúng thiết kế hoặc giữ có chủ đích; test nằm trong DoD của issue liên quan |
| ADR-001..003 | — | **Chưa thành issue** | Là quyết định, không phải việc; được thực thi qua I-01-*, I-02-01, I-10-01 |
| SCR-01, SCR-06..08, SCR-16..17 (đã chạy ở prototype) | — | **Chưa thành issue** | Không đổi hành vi; chỉ có việc thử tablet (I-03-01) |
| D-28: bố cục in / PDF của báo cáo | — | **Chưa thành issue** | Ngoài phạm vi (chỉ màn hình + CSV) |
| WBS LAB-1 PRJ-07..09: UAT, đào tạo, hỗ trợ 30 ngày | — | **Chưa thành issue** | Hoạt động dự án, quản lý trong kế hoạch dự án, không phải issue phát triển |
| D-21: tự động gửi CSV kế toán (SFTP / API) | — | **Chưa thành issue** | Option ngoài baseline |

**Tổng:** 17 epic (E00–E16), 44 issue. Có 7 việc làm rõ: issue I-09-00 và 6 sub-issue (I-02-03c, I-03-02c, I-11-02c, I-12-01c, I-15-01a, I-16-01c). Riêng 完納奨励金 có 1 epic, 5 issue và 6 sub-issue (mục 3.2).

## 3. Hạng mục chịu ràng buộc đặc thù

### 3.1 Tổng quan

| Ràng buộc | Issue | Vì sao tách riêng | Nhãn | Cách kiểm soát |
|---|---|---|---|---|
| **2 cấp pháp lý 許可 / 承認** | I-02-01 (a, b), I-02-03 | Luật chợ bán buôn; RFP 02-08, 12-06 cấm gộp. Sai là bán cho người không có tư cách. Tách riêng để có nhãn, người review và bộ test riêng | `constraint:legal` | Ràng buộc ở DB (`basis_matches_type`, kỳ không chồng nhau); test mọi mã E_06..E_10 |
| **せり chỉ ghi kết quả do người xác nhận** | I-05-01, I-02-04b | Ký hiệu tay 手やり / 符丁 là phán đoán của người (CAP-HUMAN-01, SCOPE-OUT-02). Tách riêng để có nhãn, người review và bộ test riêng | `hitl` | Không OCR, không đặt giá online; 参加上限 chỉ cảnh báo với せり |
| **相対 hai người (nhập ≠ chốt)** | I-04-01, I-04-02 | Kiểm soát nội bộ, tránh một người tự nhập tự chốt. Tách riêng để có nhãn, người review và bộ test riêng | `hitl` | CHECK `aitai_two_people` + test SAME_PERSON |
| **Quy tắc riêng của chợ có version** | I-10-01, I-10-02 | 業務規程 do chợ tự ban hành (luật sửa đổi 2020), tối đa 4 lần/năm. Tách riêng để có nhãn, người review và bộ test riêng | `constraint:legal` | Lập ≠ duyệt ở DB; test ranh giới ngày hiệu lực |
| **Khóa ngày, không sửa đè** | I-08-01, I-08-02, I-06-01 | Kiểm toán: số đã khóa không được đổi. Tách riêng để có nhãn, người review và bộ test riêng | — | Trigger chặn; delta vào ngày đang mở |
| **完納奨励金** | E09, xem 3.2 | Tính ra **tiền trả cho người tham gia**, theo quy chế riêng của chợ; RFP chưa có bảng tỷ lệ. Tách riêng để có nhãn, người review và bộ test riêng | `constraint:money` | Tách riêng, 2 người review, test theo Appendix C |
| **Dữ liệu cá nhân (APPI)** | I-02-03, I-11-02 | Email người tham gia, ẩn danh hóa khi yêu cầu xóa. Tách riêng để có nhãn, người review và bộ test riêng | `constraint:legal` | Chỉ SYS-ADMIN thấy email; issue làm rõ về sự đồng ý nhận mail (mục 4 #16) |

### 3.2 完納奨励金: epic E09 tách riêng

| Issue | Sub-issue | Nội dung | Trạng thái lúc break |
|---|---|---|---|
| **I-09-00 Làm rõ quy tắc 完納奨励金** (`clarification`) | — | Hỏi khách QA#23, #24: đối tượng, số tiền đủ điều kiện, hạn thanh toán, kỳ tính, bảng tỷ lệ, nguồn ngày thanh toán, thuế | Ready, ưu tiên cao nhất của E09 |
| **I-09-01 Ghi nhận thanh toán** | a) Bảng `payments` + `incentive_periods` · b) SCR-22 nhập tay | Ngày thanh toán thực tế để xét "đúng hạn" | Blocked bởi I-09-00 (nguồn dữ liệu) |
| **I-09-02 Hàm tính 完納奨励金** | a) Hàm tính theo version: × 110/100, làm tròn xuống, quá hạn = 0 · b) Bộ test vector theo Appendix C | Lõi tính tiền | Blocked bởi I-09-00, I-10-01 |
| **I-09-03 Chênh lệch kỳ sau** | — | Delta sau khi khóa → chênh lệch ở kỳ sau (FT-09-02) | Blocked bởi I-09-02 |
| **I-09-04 SCR-21 bản thật + hiển thị version đã áp dụng** | a) Màn hình kết quả · b) Bỏ bảng `mock_incentive_results` và nhãn サンプルデータ | Thay bản mock của prototype | Blocked bởi I-09-02 |

**Vì sao không gộp 完納奨励金 vào epic đối soát (E08) hay báo cáo (E12):**

1. **Bị chặn bởi câu hỏi chưa có đáp án.** Gộp chung thì cả epic đối soát hoặc báo cáo bị `Blocked` theo. Tách riêng thì khóa ngày, CSV kế toán vẫn làm và giao được.
2. **Sai là sai tiền thật.** Kết quả là số tiền chợ trả cho người tham gia. Cần người review hiểu nghiệp vụ tài chính và bộ test vector riêng (Appendix C). Mức review này khác với phần còn lại.
3. **Phụ thuộc hai phần khác:** version quy chế (I-10-01) và dữ liệu thanh toán (I-09-01). Nằm trong epic riêng thì nhìn rõ thứ tự phụ thuộc trên GitHub Project.
4. **Tránh "mock trông như thật".** Prototype đang có số mẫu (P-08). Issue riêng có điều kiện Done rõ ràng: bỏ bảng mock và nhãn サンプルデータ chỉ khi hàm tính đã qua test vector.
5. **Có thể giao ở đợt khác.** Kỳ tính theo tháng nên 完納奨励金 có thể lên production sau go-live của luồng giao dịch, mà không ảnh hưởng vận hành hằng ngày.

## 4. Chỗ hở / mâu thuẫn của spec LAB-4 phát hiện khi break

Cột **Xử lý** ghi một trong bốn loại: **đã sửa thiết kế** (trỏ dòng PREMISE.md) · **giả định** (trỏ dòng PREMISE.md) · **tạo issue làm rõ** (mã issue) · **để mở** (kèm lý do).

| # | Spec | Chỗ hở / mâu thuẫn | Xử lý |
|---|---|---|---|
| 1 | ADR-003 (quyết định 5) ↔ SCR-02, ACC-2/3 | Cấm khóa secret trên server, nhưng quản lý tài khoản cần Auth admin API | đã sửa thiết kế: [PREMISE dòng 17](PREMISE.md#L17) (#1) |
| 2 | PREMISE LAB-4 D-14 ↔ SCR-04 khối D, PAR-8 | 参加上限 vừa "qua version" vừa "sửa trực tiếp từng người" | đã sửa thiết kế: [PREMISE dòng 18](PREMISE.md#L18) (#2), [PREMISE dòng 50](PREMISE.md#L50) (H-5) |
| 3 | SCR-10 B-11, TRD-8 ↔ DATABASE.md | 差戻し có ở màn hình và API nhưng database không có chỗ lưu | đã sửa thiết kế: [PREMISE dòng 19](PREMISE.md#L19) (#3) |
| 4 | SCR-15 ↔ COR-1 | TRADE chỉ thấy yêu cầu sửa của mình, nhưng API không có cách lọc | đã sửa thiết kế: [PREMISE dòng 20](PREMISE.md#L20) (#4) |
| 5 | SCREEN-DESIGN.md ↔ API_List (xlsx) | API xuất CSV kế toán có trong xlsx nhưng không có trong bản markdown | đã sửa thiết kế: [PREMISE dòng 21](PREMISE.md#L21) (#5), [PREMISE dòng 51](PREMISE.md#L51) (H-6) |
| 6 | D-11 ↔ D-04, nguyên tắc HITL | 参加上限 từ chối cả kết quả せり đã được xác nhận tại sàn | đã sửa thiết kế: [PREMISE dòng 24](PREMISE.md#L24) (#8) |
| 7 | D-28 ↔ D-22 | Batch báo cáo "xong trước 11:00" nhưng ngày được khóa lúc 10:00–11:00 | đã sửa thiết kế: [PREMISE dòng 23](PREMISE.md#L23) (#7) |
| 8 | DB-01 | Lịch sử tư cách không có ràng buộc, một ngày có thể khớp hai dòng | đã sửa thiết kế: [PREMISE dòng 25](PREMISE.md#L25) (#9) |
| 9 | SCR-02 Event B-8 | "Thu hồi phiên đang mở" khi khóa tài khoản, nhưng token đăng nhập còn hiệu lực đến lúc hết hạn | đã sửa thiết kế: [PREMISE dòng 26](PREMISE.md#L26) (#10) |
| 10 | D-19 ↔ D-16, trigger `before_lot_insert` | Offline tiếp nhận lô (D-19) nhưng mã lô do database sinh khi ghi; khi mất mạng chưa có mã để dán lên lô, trái với "một mã từ đầu" (D-16) | tạo issue làm rõ: I-15-01a |
| 11 | D-19 ↔ `record_delivery` (lấy ngày hôm nay) | Giao hàng ghi offline, đồng bộ sau khi ngày đã khóa: ngày nghiệp vụ là ngày nào | giả định: [PREMISE dòng 40](PREMISE.md#L40) (G-7) |
| 12 | FT-03-04, D-17 (không có detail design) | SCR-09 điều chỉnh thuộc tính lô sau khi đã có giao dịch: sửa loài hoặc số lượng thì giao dịch đã chốt xử lý thế nào | tạo issue làm rõ: I-03-02c |
| 13 | README LAB-4 §5 | 21 màn hình chưa có detail design | giả định: [PREMISE dòng 39](PREMISE.md#L39) (G-6) |
| 14 | D-28, QA#28 | 12 báo cáo chưa có danh sách cột cụ thể | tạo issue làm rõ: I-12-01c |
| 15 | D-24 | Thuế 8% trong dữ liệu kế toán | tạo issue làm rõ: I-09-00 (gồm QA#24 về thuế). Trong lúc chờ, I-12-03 làm theo D-24 của LAB-4 |
| 16 | D-29, DB-04 | Gửi email cho người tham gia: đã có sự đồng ý nhận mail chưa (APPI) | tạo issue làm rõ: I-02-03c |
| 17 | FT-11-03 | Người nhận và ngưỡng thông báo (SCR-25) chưa có thiết kế | tạo issue làm rõ: I-11-02c |
| 18 | D-25, QA#25 | Chưa có file dữ liệu mẫu để di chuyển dữ liệu | tạo issue làm rõ: I-16-01c |
| 19 | D-23, QA#23 | Công thức và kỳ tính 完納奨励金 | tạo issue làm rõ: I-09-00 |
| 20 | NFR-AVL-01, P-21 | Cam kết khả dụng 99,5% phụ thuộc gói hạ tầng; chưa biết ngân sách của khách cho chi phí định kỳ | để mở. Vì sao: phụ thuộc ngân sách chi phí định kỳ của khách; chờ khách chọn gói, I-00-03 làm sau |
| 21 | D-22 | Ai khóa ngày khi SETTLEMENT vắng mặt | để mở. Vì sao: là quy định vận hành của chợ, không phải việc phát triển; hỏi lúc UAT |
