# Estimate – Product A (LAB-5)

## 1. Báo cáo HTML của skill chấm SWP

**Đường dẫn:** [`swp-report/swp-report-product-a.html`](swp-report/swp-report-product-a.html). Báo cáo do Claude Code chấm theo ma trận Scope × Complexity, từ prompt chấm SWP; không dùng skill riêng của khóa học

Căn cứ: [task-breakdown.md](task-breakdown.md) (17 epic, 44 issue) và [PREMISE.md](PREMISE.md) của LAB-5. Cập nhật 21/12/2026.

## 2. Issue mẫu skill chọn để kiểm

Thang chấm: **SWP = Scope × Complexity**, mỗi trục chấm 1–3.

| Điểm | Scope | Complexity |
|---|---|---|
| 1 | Một tầng hoặc một màn hình, sửa nhỏ | Không có quy tắc nghiệp vụ mới |
| 2 | Đủ DB + API + màn hình cho một hành vi | Có quy tắc hoặc trạng thái mới |
| 3 | Nhiều bảng hoặc màn hình, hoặc có migration dữ liệu có sẵn | Ràng buộc đặc thù (tiền, pháp lý, HITL), chạy đồng thời, hoặc hạ tầng ngoài |

SWP chỉ nhận các giá trị 1, 2, 3, 4, 6, 9. **9 SWP là vượt độ hạt 3 ngày** (task-breakdown §1.2), nên phải tách sub-issue.

**Kết quả đối chiếu:** giữ nguyên cả 8 issue mẫu. Lý do: báo cáo và bảng estimate dùng cùng thang chấm và cùng cách tách sub-issue, nên điểm trùng nhau. Phần cần cân nhắc nằm ở danh sách "Issue cần PL review" của báo cáo (mục 3), chủ yếu là E09 và E16 còn là cận dưới.

| Issue | Skill chấm Scope × Complexity → SWP | Bạn chốt | Lý do |
|---|---|---|---|
| I-04-03 SCR-11: lọc trạng thái giao hàng, dòng tổng | 1 × 1 → 1 | 1 × 1 → **1** | Thêm bộ lọc và một dòng tổng trên màn hình có sẵn; không có quy tắc mới |
| I-05-01 SCR-12: lọc quyền mua せり, giờ không ở tương lai, bảng mới | 2 × 1 → 2 | 2 × 1 → **2** | Chạm DB (đọc `buy_permissions`), API và màn hình; quy tắc đã có sẵn trong `trade_block_reason()` |
| I-04-02 差戻し và sửa nháp | (1×3) + (2×2) → 7 | (1×3) + (2×2) → **7** | Sub a: function `return_trade()` có ràng buộc HITL người trả ≠ người nhập (C3). Sub b: hai API và màn hình (S2 C2). Tổng > 6 nên đã tách 2 sub-issue |
| I-02-01 Lịch sử tư cách | (2×3) + (1×3) + (2×2) → 13 | (2×3) + (1×3) + (2×2) → **13** | Migration dữ liệu có sẵn + ràng buộc pháp lý 許可/承認 + sửa hàm kiểm tra dùng chung cho 相対 và せり. Rủi ro cao nên tách 3 sub-issue |
| I-01-03 SCR-02 quản lý tài khoản | (2×3) + (1×2) + (2×2) → 12 | (2×3) + (1×2) + (2×2) → **12** | Edge Function giữ khóa secret (PREMISE dòng 17) là hạ tầng ngoài và nhạy cảm bảo mật → C3 |
| I-08-02 Batch báo cáo khi khóa ngày + cảnh báo 10:50 | 2 × 3 → 6 | 2 × 3 → **6** | Kích hoạt theo sự kiện khóa ngày, có mốc 11:00 của RFP, dùng Supabase Cron |
| I-09-02 Hàm tính 完納奨励金 | (2×3) + (1×3) → 9 | (2×3) + (1×3) → **9** | Tính tiền thật theo version; test vector Appendix C riêng. Đang Blocked bởi I-09-00 nên đây là điểm cận dưới |
| I-15-01 Offline tiếp nhận lô và giao hàng | (2×3) + (2×3) → 12 | (2×3) + (2×3) → **12** + 4 giờ làm rõ | Sub b ở task-breakdown được chấm 3×3 = 9, vượt độ hạt, nên **tách thành b1** (lưu tạm, hàng đợi) và **b2** (gửi lại, chống trùng). Sub a là việc làm rõ, ước trực tiếp |

## 3. Cách quy ra giờ

**Cách đã chọn:** quy ước đổi SWP ra giờ, không ước giờ trực tiếp từng issue.

**Vì sao:**

- SWP đã được skill chấm và người review chốt. Đổi theo một hệ số cố định thì giờ và SWP luôn khớp nhau.
- Khi có tốc độ thật sau Iteration 1, chỉ cần sửa một hệ số thay vì ước lại 44 issue.
- Dùng đúng tỷ lệ effort của LAB-1 thì so sánh được với LAB-1 (mục 5).

**Quy tắc cụ thể:**

| Quy tắc | Áp dụng cho |
|---|---|
| **1 SWP = 4 giờ dev** (code + unit test + sửa lỗi của người làm) | Mọi issue và sub-issue phát triển |
| **Tổng giờ = giờ dev × 5/3**. Hệ số này cộng thêm Specs, Infra, Management, QA theo đúng tỷ lệ sheet *Effort distribution* của LAB-1 (Coding + UT + Fixbug = 60%; Specs 10, Infra 5, Mgmt 5, QA 20 = 40%) | Mọi số "Tổng giờ" ở mục 4 và 5 |
| ⇒ **1 SWP = 6,67 giờ tổng** | Mục 4, 5 |
| **Việc làm rõ** (`clarification`) **ước trực tiếp 4 giờ BrSE mỗi việc**, không chấm SWP, vì không có code | 7 việc: I-09-00, I-02-03c, I-03-02c, I-11-02c, I-12-01c, I-15-01a, I-16-01c |
| Issue có sub-issue: SWP của issue = tổng SWP các sub-issue | Toàn bộ |
| Không cộng buffer rủi ro vào bảng. LAB-1 cũng cộng buffer 15% riêng ở sheet Cost, nên hai bên so được với nhau | Mục 4, 5 |

**Phạm vi giờ:** chỉ tính **phần việc còn lại** trên nền prototype LAB-2, vì prototype được dùng lại làm nền theo ARCHITECTURE LAB-4. Không tính các hoạt động dự án: UAT, đào tạo, hỗ trợ sau go-live, quản lý dự án (task-breakdown §2.2).

## 4. Tổng theo epic

| Epic | Số issue | Tổng SWP | Tổng giờ | Ghi chú |
|---|---|---|---|---|
| E00 Nền tảng | 3 | 10 | 66,7 | I-00-03 (hạ tầng production) chờ khách chọn gói (task-breakdown §4 #20) |
| E01 Xác thực, phân quyền | 4 | 28 | 186,7 | Gồm audit đăng nhập (thay cho E13). Lớn nhất là SCR-02 qua Edge Function (12 SWP) |
| E02 Người tham gia, tư cách | 5 | 28 | 186,7 | + 4 giờ làm rõ (I-02-03c). Lịch sử tư cách 13 SWP |
| E03 Lô, 目利き | 2 | 8 | 53,3 | + 4 giờ làm rõ (I-03-02c). I-03-02 Blocked |
| E04 相対取引 | 3 | 12 | 80,0 | |
| E05 せり | 2 | 3 | 20,0 | |
| E06 Sửa sau chốt | 3 | 9 | 60,0 | I-06-02 phụ thuộc I-14-01 |
| E07 Giao hàng | 2 | 14 | 93,3 | |
| E08 Đối soát, khóa ngày | 2 | 7 | 46,7 | |
| E09 完納奨励金 | 5 | 24 | 160,0 | + 4 giờ làm rõ (I-09-00). **Cận dưới**: chấm lại khi có đáp án QA#23/24 |
| E10 Version quy chế | 2 | 16 | 106,7 | |
| E11 Thông báo | 2 | 12 | 80,0 | + 4 giờ làm rõ (I-11-02c) |
| E12 Báo cáo, kế toán | 3 | 20 | 133,3 | + 4 giờ làm rõ (I-12-01c) |
| E13 Audit | 0 | 0 | 0 | Gộp vào I-01-04 (E01) |
| E14 Đính kèm, lưu trữ | 2 | 10 | 66,7 | |
| E15 Vận hành | 3 | 18 | 120,0 | + 4 giờ làm rõ (I-15-01a). I-15-01b tách b1/b2 (mục 2) |
| E16 Di chuyển dữ liệu | 1 | 10 | 66,7 | + 4 giờ làm rõ (I-16-01c). 10 SWP vượt độ hạt nên **đã tách** a (nhập, mapping: 6) và b (đối chiếu, rehearsal: 4). **Cận dưới** vì chưa có file dữ liệu mẫu |
| **Cộng phát triển** | **44** | **229** | **1.526,7** | = 916 giờ dev × 5/3 |
| Việc làm rõ | (7) | — | 28,0 | 7 × 4 giờ BrSE |
| **Tổng LAB-5** | | | **1.554,7** | ≈ **9,7 người-tháng** (160 giờ/người-tháng, như LAB-1) |

**Đã cập nhật task-breakdown:** I-15-01b tách thành b1/b2; I-16-01 thêm sub a/b. Lý do: khi chấm SWP, hai phần này vượt 6 SWP, tức vượt độ hạt 3 ngày.

## 5. So sánh với estimate LAB-1

LAB-1: `Lab 1 - Product A/[###(ProjectID)] Product A - Effort Estimation WBS.xlsx`, tổng **6.256,7 giờ (39,1 người-tháng)**, chưa gồm buffer. Giờ LAB-1 dưới đây = Total của WBS + phần QA phân bổ (Coding × 20/30). Như vậy LAB-1 và LAB-5 dùng cùng tỷ lệ, so được với nhau. Giờ LAB-5 của mỗi dòng gồm cả 4 giờ làm rõ của epic đó, nếu có.

**Lý do chung cho hầu hết các dòng:** LAB-1 ước toàn bộ hệ thống từ đầu. LAB-5 chỉ ước phần còn lại sau prototype LAB-2: 17 màn hình đã chạy thật, các function chốt / hủy / せり / giao hàng / khóa ngày, audit đã có.

"PREMISE dòng n" trỏ tới [lab-5/PREMISE.md](PREMISE.md).

| Phần | LAB-1 (giờ) | LAB-5 (giờ) | Chênh | Vì sao |
|---|---|---|---|---|
| F00 / E00 Nền tảng | 240,5 | 66,7 | −173,8 | Khung màn hình và API đã có ở prototype. Còn: hạ tầng job ([PREMISE dòng 22](PREMISE.md#L22), [dòng 46](PREMISE.md#L46)), thanh ngày nghiệp vụ, hạ tầng production (LAB-1 tính ở PRJ-05) |
| F01 / E01 Xác thực, phân quyền | 374,1 | 186,7 | −187,4 | Đăng nhập, 7 role, `require_role()` đã có. **Thêm** Edge Function quản lý tài khoản ([dòng 17](PREMISE.md#L17)), đọc trạng thái MFA ([dòng 38](PREMISE.md#L38)), MFA TOTP ([dòng 49](PREMISE.md#L49)) |
| F02 / E02 Người tham gia | 427,6 | 190,7 | −236,9 | Hồ sơ 4 vai trò và kiểm tra 許可/承認 đã có. **Thêm** ràng buộc kỳ tư cách không chồng nhau ([dòng 25](PREMISE.md#L25)), せり chỉ cảnh báo 参加上限 ([dòng 24](PREMISE.md#L24)), job 失効 ([dòng 36](PREMISE.md#L36)). **Bớt**: hạn mức là một cột, không qua version ([dòng 18](PREMISE.md#L18), [dòng 50](PREMISE.md#L50)) |
| F03 / E03 Lô, 目利き | 467,6 | 57,3 | −410,3 | SCR-06/07/08, quản lý số lượng và chốt đồng thời đã có. Còn SCR-09 và thử tablet |
| F04 / E04 相対取引 | 387,7 | 80,0 | −307,7 | Chốt hai người, từ chối, hủy đã có. **Thêm** 差戻し ([dòng 19](PREMISE.md#L19)) |
| F05 / E05 せり | 233,9 | 20,0 | −213,9 | Ghi kết quả và phiên せり đã có; chỉ còn bổ sung bộ lọc và hiển thị |
| F06 / E06 Sửa sau chốt | 267,4 | 60,0 | −207,4 | Yêu cầu sửa và delta đã có. **Thêm** 補足依頼 / gửi lại ([dòng 37](PREMISE.md#L37)), lọc theo người yêu cầu ([dòng 20](PREMISE.md#L20)) |
| F07 / E07 Giao hàng | 414,6 | 93,3 | −321,3 | SCR-16/17 đã có. Còn ngoại lệ, tranh chấp, liên kết quyết toán |
| F08 / E08 Đối soát, khóa ngày | 434,1 | 46,7 | −387,4 | Tổng hợp, khóa, chặn sửa đã có. Mở khóa ngày đã bỏ từ PREMISE LAB-4 (D-22; LAB-1 tính 48 giờ). **Thêm** batch chạy khi khóa ([dòng 23](PREMISE.md#L23)) |
| F09 / E09 完納奨励金 | 347,1 | 164,0 | −183,1 | Prototype chỉ có số mẫu nên phải làm gần như từ đầu. Thấp hơn LAB-1 vì phạm vi theo D-23 của LAB-4 hẹp hơn (một tỷ lệ cho mỗi vai trò, kỳ tháng, nhập tay ngày thanh toán). **Là cận dưới, rủi ro cao nhất**; chấm lại sau I-09-00 |
| F10 / E10 Version quy chế | 307,4 | 106,7 | −200,7 | Phạm vi version thu hẹp, bỏ 参加上限 ([dòng 18](PREMISE.md#L18)); dùng một hàm `rule_at()` chung |
| F11 / E11 Thông báo | 240,5 | 84,0 | −156,5 | Đã chốt Amazon SES gọi từ Edge Function ([dòng 47](PREMISE.md#L47)), chạy bằng Supabase Cron ([dòng 46](PREMISE.md#L46)); số sự kiện ít (D-29) |
| F12 / E12 Báo cáo, kế toán | 554,1 | 137,3 | −416,8 | Đã có view tổng hợp và 2/12 báo cáo, CSV kế toán bản đầu. Chỉ làm màn hình + CSV (D-28). Đồng bộ API CSV ([dòng 21](PREMISE.md#L21)) |
| F13 / E13 Audit | 186,9 | 0 | −186,9 | Audit bằng trigger, chỉ ghi thêm, có tìm kiếm: đã có. Còn log đăng nhập (I-01-04, 13,3 giờ, đã tính trong E01) |
| F14 / E14 Đính kèm, lưu trữ | 147,1 | 66,7 | −80,4 | Dùng Storage có sẵn của Supabase. **Thêm** chuyển sang Glacier ([dòng 48](PREMISE.md#L48)) |
| F15 / E15 Vận hành | 227,4 | 124,0 | −103,4 | Offline vẫn phải làm nguyên (D-19). Load test LAB-1 tính trong 64 giờ QA trực tiếp, LAB-5 là issue riêng |
| F16 / E16 Di chuyển dữ liệu | 213,6 | 70,7 | −142,9 | Chỉ phần nhập và đối chiếu; rehearsal và cutover LAB-1 tính ở PRJ-06. **Cận dưới** vì chưa có dữ liệu mẫu |
| PRJ + QA trực tiếp | 785,0 | 0 | −785,0 | Workshop, wireframe, UAT, đào tạo, hỗ trợ sau go-live, quản lý dự án không phải issue phát triển (task-breakdown §2.2). Wireframe và thiết kế đã làm ở LAB-4 |
| **Tổng** | **6.256,7** | **1.554,7** | **−4.702,0** | LAB-5 ≈ 25% LAB-1. Muốn có tổng dự án thì cộng lại phần PRJ (785 giờ) và buffer |

**Đọc kết quả:**

- **Chênh lệch chủ yếu đến từ phạm vi**, không phải do LAB-5 ước lạc quan: phần đã có ở prototype không phải làm lại, và phần PRJ không phải issue.
- **Các điểm PREMISE LAB-5 làm tăng việc:** dòng 17, 19, 24, 25, 36, 46–49.
- **Các điểm làm giảm việc:** dòng 18, 50.
- **Hai epic là cận dưới:** E09 và E16. Khi có đáp án QA#23/24 và QA#25, phải chấm lại.
