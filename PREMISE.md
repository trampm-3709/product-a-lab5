# PREMISE – Product A (LAB-5)

| | |
|---|---|
| So với | Bộ spec LAB-4 của Product A, nộp ngày **20/12/2026** |
| Cách đối chiếu | Rà spec LAB-4 theo từng đơn vị sẽ thành issue khi break task (màn hình, API, bảng DB, job). Ghi lại chỗ mâu thuẫn, chỗ thiếu, chỗ còn để nhiều phương án |
| Cập nhật | 21/12/2026 |

Product A là hệ thống hỗ trợ vận hành chợ, **không phải sàn đấu giá**: 相対取引 chiếm khoảng 90%, せり chỉ được ghi kết quả cuối.

Mã spec (SCR, API, DB-xx, D-xx, P-xx, ADR) là mã trong bộ spec LAB-4. Mã issue (I-xx-xx) là mã tạm ở đầu tiêu đề issue trên GitHub Project; số `#n` tương ứng tra trong [task-breakdown.md](task-breakdown.md).

## 1. Spec thêm / bỏ / sửa so với LAB-4

| # | Spec | Thêm/Bỏ/Sửa | Trước → sau | Vì sao [nguồn cụ thể] | Issue bị ảnh hưởng |
|---|---|---|---|---|---|
| 1 | ADR-003 quyết định 5; SCR-02, ACC-1..3 | **Sửa** | Trước: "khóa secret của Supabase không đưa lên server". → Sau: ngoại lệ duy nhất là **một Edge Function `admin-accounts` chạy trong Supabase**, giữ khóa secret và tự kiểm tra người gọi là SYS-ADMIN. Vercel vẫn không giữ khóa | Chỗ hở phát hiện khi break: ACC-2 / ACC-3 (SCREEN-DESIGN §0.4) phải gọi Auth admin API, mà API này cần khóa secret. Theo đúng ADR-003 thì không làm được | I-01-03 (a, b, c) |
| 2 | D-14; ADR-002; SCR-04 khối D, PAR-8 | **Sửa** | Trước: 参加上限 là tham số có version. → Sau: **hạn mức riêng của từng 売買参加者 là dữ liệu master**, SYS-ADMIN sửa và có audit, không qua lập/duyệt version. Version chỉ còn tỷ lệ 完納奨励金 và số ngày cảnh báo hết hạn | Mâu thuẫn trong LAB-4: D-14 nói qua version, nhưng SCR-04 và PAR-8 lại sửa trực tiếp từng người | I-02-04a, I-10-01 |
| 3 | SCR-10 B-11, TRD-8; DATABASE §4 | **Thêm** (database) | Trước: có ở màn hình và API, nhưng **database không có chỗ lưu**. → Sau: thêm DB-25: cột `returned_by`, `return_reason` trên `trades`; function `return_trade()` kiểm tra người gọi ≠ người nhập | DATABASE.md không có cột hay function nào cho 差戻し; RLS hiện tại chỉ cho người nhập sửa nháp của mình | I-04-02 (a, b) |
| 4 | SCR-15; COR-1 | **Sửa** | Trước: COR-1 chỉ lọc `status`, `type`. → Sau: với TRADE, server tự lọc `requested_by = người gọi` | SCR-15 quy định "TRADE chỉ thấy yêu cầu của mình" (SCREEN-DESIGN §0.6), nhưng COR-1 không có cách lọc này | I-06-03 |
| 5 | SCREEN-DESIGN SCR-19 B-8; API_List (xlsx) | **Sửa** (đồng bộ tài liệu) | Trước: bản markdown có 32 API, nút 会計CSV không có API. → Sau: thêm **ACT-1** `GET /api/accounting/{date}`, khớp bản xlsx (33 API) | Bản markdown và bản xlsx lệch nhau | I-12-03 |
| 6 | ARCHITECTURE §2 (Job định kỳ) | **Sửa** | Trước: "Job định kỳ (đích)" đặt trong khối Vercel, chưa chọn công nghệ. → Sau: **Supabase Cron (pg_cron)** chạy mọi job; job gửi email gọi Edge Function | Job 失効 (DB-24) và job tổng hợp báo cáo chạy trên database. Lý do chọn ở mục 3, H-1 | I-00-01; phụ thuộc: I-02-05, I-08-02, I-11-01, I-14-02 |
| 7 | D-22, D-28 | **Sửa** | Trước: "batch xong trước 11:00" và "khóa ngày trong 10:00–11:00" đứng riêng. → Sau: **batch chạy ngay khi khóa ngày**; đến 10:50 chưa khóa thì cảnh báo SETTLEMENT | Chạy theo giờ cố định trước khi khóa thì báo cáo thiếu số; chạy sau 11:00 thì trễ mốc của RFP (FIG-LOAD-01) | I-08-02 |
| 8 | D-11; D-04; ARCHITECTURE §5 | **Sửa** | Trước: "vượt hạn mức thì từ chối chốt", không phân biệt phương thức. → Sau: **相対: chặn**. **せり: không chặn**; ghi kết quả, hiện cảnh báo, ghi audit `limit_warning` | Kết quả せり đã được せり人 xác nhận tại sàn. Từ chối ghi thì hệ thống lệch với thực tế (nguyên tắc HITL) | I-02-04b, I-05-01 |
| 9 | DB-01 | **Sửa** (chi tiết hóa) | Trước: "bỏ UNIQUE, thêm lịch sử". → Sau: thêm ràng buộc **các kỳ hiệu lực của cùng một người không chồng nhau**; hàm kiểm tra lấy dòng có `business_date` nằm trong kỳ | Không có ràng buộc thì một ngày có thể khớp hai dòng tư cách với hai trạng thái khác nhau | I-02-01 (a, b) |
| 10 | SCR-02 Event B-8 | **Sửa** | Trước: "khóa tài khoản thì thu hồi phiên đang mở". → Sau: **không dựa vào thu hồi token**. `my_role()` đã kiểm tra `is_active`, nên mọi API và RLS từ chối ngay khi tài khoản bị khóa | Chỗ hở phát hiện khi break: token đăng nhập vẫn còn hiệu lực đến khi hết hạn, không thu hồi tức thì được | I-01-03c |

## 2. Giả định bổ sung

Chỉ lấp những chỗ spec LAB-4 và RFP để ngỏ, không ghi đè điều RFP đã nêu rõ.

| # | Giả định | Chỗ spec / RFP để ngỏ | Ảnh hưởng tới issue / estimate |
|---|---|---|---|
| G-1 | **Không cho cấp tư cách mới** khi người tham gia đang 一時停止 hoặc 再審査; phải gỡ trạng thái trước | SCR-04 tách "đổi trạng thái" và "cấp mới" nhưng không nói hai việc ảnh hưởng nhau thế nào | I-02-01c, I-02-03: thêm một kiểm tra; không đổi SWP |
| G-2 | Gia hạn: dòng mới **bắt đầu từ ngày sau ngày hết hạn** của dòng cũ; không rút ngắn dòng cũ | SCR-04 C-2 chỉ có giá trị mặc định, không có quy tắc | I-02-03: không đổi SWP |
| G-3 | Job chuyển 失効 chạy **00:10 JST hằng ngày** | DB-24 không ghi giờ chạy | I-02-05: 2 SWP |
| G-4 | Gửi lại sau 補足依頼: **sửa ngay trên yêu cầu cũ**, nội dung trước/sau nằm trong audit | ST-04 chỉ có chiều chuyển trạng thái | I-06-01b: không cần bảng lịch sử riêng, giữ 6 SWP |
| G-5 | Danh sách và trạng thái MFA đọc từ `auth.users` qua function SQL chỉ SYS-ADMIN gọi được | SCR-02 B-4, B-6 cần dữ liệu của Supabase Auth | Thêm I-01-03b: 2 SWP |
| G-6 | 21 màn hình chưa có detail design: lấy **Function specifications LAB-1 và prototype LAB-2 làm spec**; màn hình đổi hành vi thì viết detail design trước | README LAB-4 §5: detail design có 10/31 màn hình | I-03-02, I-07-01, I-09-04, I-10-02, I-11-02, I-12-01, I-12-02, I-15-02: SWP chấm theo spec LAB-1, độ tin cậy thấp hơn |
| G-7 | Giao hàng ghi offline rồi đồng bộ sau khi ngày đã khóa: ghi theo **ngày thực hiện** nếu ngày đó còn mở; nếu đã khóa thì ghi vào **ngày đang mở gần nhất** và đánh dấu "đồng bộ trễ" | D-19 cho ghi giao hàng offline, nhưng `record_delivery` luôn lấy ngày hôm nay | I-15-01b: phần đồng bộ, đã tính trong 12 SWP |

## 3. Hướng đã chốt

| # | Vấn đề | Các phương án ở LAB-4 | Phương án chốt | Vì sao |
|---|---|---|---|---|
| H-1 | Công nghệ chạy job | Chưa chọn: sơ đồ đặt job trong khối Vercel (tức Vercel Cron) nhưng ghi "(đích)"; phương án khác là chạy trong database (Supabase Cron) | **Supabase Cron (pg_cron)**; gọi Edge Function qua pg_net khi cần gọi ra ngoài | Job chủ yếu đọc và ghi database; chạy bằng function SQL theo đúng ADR-003, không cần khóa secret trên Vercel |
| H-2 | Dịch vụ gửi email | Chỉ ghi "dịch vụ email cloud" (I-2). Phương án cân nhắc: Amazon SES, dịch vụ email SaaS khác, mail server của khách | **Amazon SES, vùng Tokyo**, gọi từ Edge Function | Dữ liệu ở lại Nhật như app và database; có kết quả gửi để ghi log và thử lại 3 lần (D-29) |
| H-3 | Lưu trữ lạnh ảnh, chứng từ sau 3 năm | "Storage + job chuyển lớp" (ARCHITECTURE §6), không nói chuyển sang đâu: giữ ở Supabase Storage hoặc chuyển sang kho lưu trữ lạnh bên ngoài | **3 năm đầu ở Supabase Storage** (bucket riêng tư), **sau đó chuyển sang Amazon S3 Glacier Flexible Retrieval (Tokyo)** bằng job hằng tháng | Supabase Storage không có lớp lưu trữ lạnh. Glacier khôi phục trong vài giờ, đủ mốc 2 ngày làm việc (D-31) |
| H-4 | Kiểu MFA | "MFA cho quản trị và người duyệt" (P-17), chưa chọn: TOTP, SMS, khóa bảo mật (WebAuthn) | **TOTP của Supabase Auth**, bắt buộc với SETTLEMENT, RULE-ADMIN, SYS-ADMIN; API của các role này đòi phiên `aal2` | Có sẵn trong Supabase Auth; không cần SMS (RFP loại SMS khỏi phạm vi) |
| H-5 | Nơi lưu hạn mức 参加上限 | DB-03: "thêm bảng hoặc cột" | **Cột `daily_limit_jpy` trên `participants`**; để trống = không giới hạn | Mỗi người một giá trị, không cần lịch sử theo version (mục 1, #2); có audit qua trigger sẵn có |
| H-6 | Bản chính của detail design | Hai bản song song (SCREEN-DESIGN.md và file xlsx), không nói bản nào là chính | **File xlsx là bản chính**; bản markdown cập nhật theo | File xlsx theo spec-standard của công ty (README LAB-4 §2) |
