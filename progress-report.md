# Progress report – Product A (LAB-5)

| | |
|---|---|
| Iteration trên Project | **Iteration 1 – Nền tảng và sửa thiết kế LAB-5** |
| Thời gian giả lập | **04/01/2027 – 15/01/2027** (10 ngày làm việc) |
| Nguồn | Backlog trên GitHub Project, lập theo [task-breakdown.md](task-breakdown.md) (44 issue) và [estimate.md](estimate.md) (229 SWP; 1 SWP = 4 giờ dev) |
| Tính chất | **Số liệu giả lập** cho bài tập: Iteration, assignee và tiến độ đều là giả định |
| Thời điểm báo cáo | Cuối ngày làm việc thứ 8 của Iteration 1 (13/01/2027) |

**Đội hình giả định:**

| Mã | Vai trò |
|---|---|
| Dev A | BE / DB |
| Dev B | FE |
| Dev C | Fullstack |
| BrSE | Phụ trách việc làm rõ với khách |
| QA | Kiểm thử |
| PL | Review, ưu tiên |

## 1. Iteration và khoảng thời gian giả lập

| | |
|---|---|
| Tên | **Iteration 1 – Nền tảng và sửa thiết kế LAB-5** |
| Thời gian | **04/01/2027 (thứ Hai) – 15/01/2027 (thứ Sáu)**: 2 tuần, 10 ngày làm việc |
| Mục tiêu | Làm xong phần nền mà các epic khác phụ thuộc (job, RLS, lịch sử tư cách), và các điểm "đã sửa thiết kế" ở PREMISE LAB-5 |
| Năng lực | 3 dev × 10 ngày × 6 giờ làm việc thực = 180 giờ dev ≈ 45 SWP. Cam kết **42 SWP** |

**Issue đưa vào Iteration 1:**

| Issue | SWP | Assignee |
|---|---|---|
| I-00-01 Hạ tầng job (Supabase Cron) | 4 | Dev A |
| I-00-02 Thanh ngày nghiệp vụ, common spec | 2 | Dev B |
| I-01-01 RLS giới hạn đọc theo role | 6 | Dev A |
| I-02-01 Lịch sử tư cách (a 6, b 3, c 4) | 13 | Dev A (a, b), Dev C (c) |
| I-04-02 差戻し và sửa nháp (a 3, b 4) | 7 | Dev C (a), Dev B (b) |
| I-04-03 SCR-11 lọc, dòng tổng | 1 | Dev B |
| I-05-01 SCR-12 lọc quyền mua せり | 2 | Dev B |
| I-06-03 COR-1 lọc theo người yêu cầu | 1 | Dev C |
| I-08-02 Batch báo cáo khi khóa ngày | 6 | Dev C |
| I-09-00 Làm rõ quy tắc 完納奨励金 (việc làm rõ) | 0 | BrSE |
| **Cộng: 10 issue** | **42** | |

BrSE làm 4 việc làm rõ (không tính SWP): I-09-00 (完納奨励金, là issue), I-12-01c (mẫu báo cáo), I-16-01c (dữ liệu mẫu), I-15-01a (mã lô khi offline).

## 2. Trạng thái

Số liệu cuối ngày 13/01/2027.

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Done | 5 | 10 | I-00-01, I-00-02, I-04-03, I-05-01, I-06-03 |
| Review | 1 | 6 | I-01-01 RLS: nhãn `constraint:legal` nên cần 2 người review; mới có 1 người |
| In progress | 2 | 20 | I-02-01: sub a xong (6), b đang làm (3), c chưa làm (4). I-04-02: sub a xong (3), b đang làm (4). **9 SWP sub-issue đã Done** |
| Ready (chưa bắt đầu) | 1 | 6 | I-08-02: Dev C phải chuyển sang hỗ trợ migration của I-02-01 |
| Blocked | 1 | 0 | I-09-00 làm rõ 完納奨励金 (QA#23/24): chờ khách trả lời; việc làm rõ, không chấm SWP |
| **Cộng Iteration 1** | **10** | **42** | Đã xong 19 SWP (10 từ issue + 9 từ sub-issue), **còn 23 SWP** |
| Backlog (Iteration sau) | 34 | 187 | Trong đó E09 (24 SWP) chờ I-09-00 |
| **Toàn project** | **44** | **229** | Đã xong 19 / 229 SWP = 8,3% |
| Việc làm rõ | 4 việc | — | I-15-01a đã có buổi họp, chưa chốt. I-09-00, I-12-01c, I-16-01c đang chờ khách trả lời |

## 3. Burndown

SWP còn lại tính theo sub-issue (hoặc issue không có sub-issue) đã chuyển sang Done. Issue ở trạng thái Review **chưa được trừ**.

| Ngày | Ngày tháng | Kế hoạch (còn lại) | Thực tế (còn lại) | Xong trong ngày |
|---|---|---|---|---|
| 0 | 04/01 sáng | 42,0 | 42 | — |
| 1 | 04/01 | 37,8 | 42 | Dựng staging và GitHub Project, chưa đóng issue |
| 2 | 05/01 | 33,6 | 40 | I-00-02 (2) |
| 3 | 06/01 | 29,4 | 38 | I-04-03 (1), I-06-03 (1) |
| 4 | 07/01 | 25,2 | 36 | I-05-01 (2) |
| 5 | 08/01 | 21,0 | 32 | I-00-01 (4) |
| 6 | 11/01 | 16,8 | 29 | I-04-02a (3) |
| 7 | 12/01 | 12,6 | 29 | — (làm lại migration I-02-01a) |
| 8 | 13/01 | 8,4 | **23** | I-02-01a (6) |
| 9 | 14/01 | 4,2 | (dự báo 17) | Dự kiến: I-01-01 (6) sau khi đủ review |
| 10 | 15/01 | 0,0 | (dự báo 13) | Dự kiến: I-04-02b (4) |

```mermaid
xychart-beta
  title "Iteration 1 – SWP còn lại"
  x-axis [D0, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10]
  y-axis "SWP" 0 --> 45
  line [42, 37.8, 33.6, 29.4, 25.2, 21, 16.8, 12.6, 8.4, 4.2, 0]
  line [42, 42, 40, 38, 36, 32, 29, 29, 23, 17, 13]
```

Đường trên là thực tế và dự báo, đường dưới là kế hoạch.

**Giải thích điểm lệch:**

- **Ngày 1 không giảm:** dành cho dựng staging và cấu hình GitHub Project (field, view, nhãn). Việc này không có issue nên không thấy trên burndown. Lần sau nên tạo issue cho nó.
- **Ngày 6–7 đứng yên:** khi chạy migration lịch sử tư cách (I-02-01a), ràng buộc mới "kỳ hiệu lực không chồng nhau" (PREMISE LAB-5 #9) **phát hiện dữ liệu seed có tư cách chồng kỳ**. Phải viết script làm sạch và chạy lại, mất khoảng 1,5 ngày; Dev C được kéo sang hỗ trợ.
- **Review chưa được tính:** I-01-01 (6 SWP) đã code xong nhưng còn chờ người review thứ hai theo DoD.
- **Tốc độ thực tế 19 SWP / 8 ngày ≈ 2,4 SWP/ngày**, so với kế hoạch 4,2. Dự báo hết Iteration còn **13 SWP chuyển sang Iteration 2**: I-02-01b, c (7) và I-08-02 (6).

## 4. Rủi ro trễ

Mốc giả lập:

| Mốc | Thời điểm | Nội dung |
|---|---|---|
| M-I1 | 15/01/2027 | Kết thúc Iteration 1 |
| M-I2 | 29/01/2027 | Luồng giao dịch đủ để demo nội bộ: 相対, せり, 参加上限, 差戻し |
| M-STG | 12/02/2027 | Staging gần giống production để thử tablet tại bến |
| M-INC | Sau go-live | Phát hành 完納奨励金 (epic E09 tách riêng) |

| Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Migration lịch sử tư cách trễ do dữ liệu chồng kỳ; I-02-04 (参加上限) phụ thuộc vào nó | I-02-01, I-02-04 | M-I1 (mang sang 7 SWP), M-I2 | Chuyển I-02-01b/c lên đầu Iteration 2. Lưu script làm sạch thành sub-issue riêng để dùng lại cho di chuyển dữ liệu thật (E16) | Dev A, 14/01/2027 |
| Thiếu người review thứ hai cho issue `constraint:legal` | I-01-01, sau này I-02-01, I-10-01 | M-I1 | PL nhận review thứ hai. Từ Iteration 2, xếp lịch review khi lập kế hoạch | PL, 14/01/2027 |
| Tốc độ thực tế thấp hơn kế hoạch (2,4 so với 4,2 SWP/ngày) | Toàn bộ backlog (187 SWP) | M-I2, M-STG | Iteration 2 chỉ cam kết khoảng 30 SWP. Tạo issue cho việc hạ tầng / setup. Xem lại hệ số 4 giờ dev / SWP sau Iteration 2 | PL, buổi lập kế hoạch Iteration 2 (18/01/2027) |
| Khách chưa trả lời QA#23/24, công thức 完納奨励金 | I-09-00 → I-09-01..04 | M-INC | Gửi nhắc kèm hạn trả lời; đề xuất phương án mặc định theo D-23 để khách chỉ cần xác nhận | BrSE, 15/01/2027 |
| Chưa chốt cách cấp mã lô khi offline | I-15-01a → I-15-01b | M-STG (thử tablet) | Họp khách, đưa 2 phương án: mã tạm trên máy / phiếu giấy | PL + BrSE, 20/01/2027 |
| Chưa có file dữ liệu mẫu để di chuyển dữ liệu | I-16-01c → I-16-01 | Rehearsal di chuyển dữ liệu (trước UAT) | Xin dữ liệu đã che thông tin cá nhân; trong lúc chờ, dùng dữ liệu seed đã làm sạch ở I-02-01 | BrSE, 18/01/2027 |
| Chưa chọn gói hạ tầng production | I-00-03 | M-STG, cam kết khả dụng 99,5% | Gửi khách báo giá chi phí định kỳ theo 2 gói để khách chọn | PM, 22/01/2027 |
