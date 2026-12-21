# Product A – LAB-5: Break task, estimate, theo dõi tiến độ

| | |
|---|---|
| Dự án | Product A: hệ thống hỗ trợ vận hành chợ bán buôn thủy sản 桜水産市場 (khách hàng hư cấu) |
| Mã học viên | B123709 |
| Đề | **Product A** |

Product A **không phải sàn đấu giá**: 相対取引 chiếm khoảng 90%, せり chỉ được ghi kết quả cuối.

## 1. Tổng quan

| Hạng mục | Nội dung |
|---|---|
| Backlog break từ | Bộ spec LAB-4 của Product A, **nộp ngày 20/12/2026** |
| PREMISE.md | **Có thay đổi** so với LAB-4: 10 điểm thêm/sửa spec, 7 giả định bổ sung, 6 hướng đã chốt |
| Số epic | **17 epic** (E00–E16), 44 issue, 7 việc làm rõ. Riêng 完納奨励金 là epic E09 tách riêng |
| Estimate | 229 SWP ≈ 1.554,7 giờ (1 SWP = 4 giờ dev = 6,67 giờ tổng) |
| Sprint giả lập đã chạy | **Iteration 1 – Nền tảng và sửa thiết kế LAB-5**, 04/01–15/01/2027. Cam kết 42 SWP; đến ngày 8 xong 19 SWP |

## 2. Link

| Nội dung | Link |
|---|---|
| Repo | https://github.com/trampm-3709/product-a-lab5 |
| GitHub Project | https://github.com/users/trampm-3709/projects/1 |
| Báo cáo HTML chấm SWP | Trong repo: [`swp-report/swp-report-product-a.html`](swp-report/swp-report-product-a.html) · Xem dạng trang web (GitHub Pages): https://trampm-3709.github.io/product-a-lab5/swp-report/swp-report-product-a.html |

**Đã mở thử cả ba link khi không đăng nhập GitHub (như cửa sổ ẩn danh) ngày 21/12/2026:** repo, Project và báo cáo HTML đều mở được.

## 3. Cấu trúc repo

| File / thư mục | Nội dung |
|---|---|
| `README.md` | File này: thông tin bài, tổng quan, link, cấu trúc repo, Spec → epic |
| `PREMISE.md` | Backlog khác bản LAB-4 ở đâu: spec thêm/bỏ/sửa, giả định bổ sung, hướng đã chốt |
| `task-breakdown.md` | Nguyên tắc chia task, Spec → issue, ràng buộc đặc thù (完納奨励金), chỗ hở của spec LAB-4 |
| `estimate.md` | Đường dẫn báo cáo HTML, issue mẫu skill chấm, cách quy ra giờ, tổng theo epic, so với LAB-1 |
| `progress-report.md` | Iteration 1: trạng thái, burndown, rủi ro trễ |
| `AI-report.md` | Skill và prompt, cách dùng Agent ghi SWP lên Project, quy trình review, lỗi AI, hiệu quả và hạn chế |
| `swp-report/` | Báo cáo HTML chấm SWP |
| `.nojekyll` | File trống, để GitHub Pages hiển thị báo cáo HTML nguyên bản (tắt Jekyll) |

Không có thư mục `skills/`: bài này không tự viết hay chỉnh skill nào.

## 4. Spec → epic

Số `#n` là số issue của epic trên GitHub Project.

| Spec (mã / file LAB-4, hoặc dòng PREMISE) | Epic trên Project | Ghi chú (ràng buộc đặc thù) |
|---|---|---|
| ARCHITECTURE §2 (job); SCREEN-DESIGN common spec; P-21, P-22; [PREMISE dòng 22](PREMISE.md#L22) | [#1](https://github.com/trampm-3709/product-a-lab5/issues/1) — E00 Nền tảng | — |
| ADR-003; SCR-02; P-15, P-17, P-19; [PREMISE dòng 17](PREMISE.md#L17), [dòng 26](PREMISE.md#L26) | [#5](https://github.com/trampm-3709/product-a-lab5/issues/5) — E01 Xác thực, phân quyền | Khóa secret chỉ nằm trong Edge Function |
| ADR-001; SCR-03 / 04; DB-01..04, DB-24; D-11; [PREMISE dòng 18](PREMISE.md#L18), [24](PREMISE.md#L24), [25](PREMISE.md#L25) | [#15](https://github.com/trampm-3709/product-a-lab5/issues/15) — E02 Người tham gia, tư cách | **2 cấp pháp lý 許可 / 承認** (`constraint:legal`) |
| SCR-06..09; FT-03-04; DB-12 | [#28](https://github.com/trampm-3709/product-a-lab5/issues/28) — E03 Lô, 目利き | 目利き do người đánh giá (HITL) |
| SCR-10 / 11; D-09; [PREMISE dòng 19](PREMISE.md#L19) | [#32](https://github.com/trampm-3709/product-a-lab5/issues/32) — E04 相対取引 | Luồng chính; nhập ≠ chốt (HITL) |
| SCR-12 / 13; D-04 | [#38](https://github.com/trampm-3709/product-a-lab5/issues/38) — E05 せり | Chỉ ghi kết quả do せり人 xác nhận (HITL) |
| SCR-14 / 15; DB-09; [PREMISE dòng 20](PREMISE.md#L20) | [#41](https://github.com/trampm-3709/product-a-lab5/issues/41) — E06 Sửa sau chốt | Không sửa đè, chỉ delta |
| SCR-16..18, SCR-20; DB-11 | [#47](https://github.com/trampm-3709/product-a-lab5/issues/47) — E07 Giao hàng | — |
| SCR-19; D-22, D-28; [PREMISE dòng 23](PREMISE.md#L23) | [#53](https://github.com/trampm-3709/product-a-lab5/issues/53) — E08 Đối soát, khóa ngày | Khóa ngày, không mở lại |
| D-23; P-08; SCR-21 / 22; FT-09-01..03 | [#56](https://github.com/trampm-3709/product-a-lab5/issues/56) — E09 完納奨励金 | **Ràng buộc đặc thù của đề** (`constraint:money`); tách epic riêng, chờ QA#23/24 |
| ADR-002; DB-05; SCR-23; D-14 | [#68](https://github.com/trampm-3709/product-a-lab5/issues/68) — E10 Version quy chế | 業務規程 riêng của chợ, tối đa 4 lần/năm |
| D-29; DB-17; SCR-24 / 25 | [#73](https://github.com/trampm-3709/product-a-lab5/issues/73) — E11 Thông báo | Email người tham gia (APPI) |
| D-21, D-24, D-28; DB-14 / 15; SCR-26 / 27; [PREMISE dòng 21](PREMISE.md#L21) | [#77](https://github.com/trampm-3709/product-a-lab5/issues/77) — E12 Báo cáo, kế toán | — |
| FT-13-01..02 | [#85](https://github.com/trampm-3709/product-a-lab5/issues/85) — E13 Audit | Không có issue riêng, gộp vào E01 |
| DB-16; P-13; [PREMISE dòng 48](PREMISE.md#L48) | [#86](https://github.com/trampm-3709/product-a-lab5/issues/86) — E14 Đính kèm, lưu trữ | — |
| D-19; P-23, P-24, P-26; SCR-29 / 30; [PREMISE dòng 40](PREMISE.md#L40) | [#89](https://github.com/trampm-3709/product-a-lab5/issues/89) — E15 Vận hành | — |
| D-25; DB-23; SCR-31 | [#96](https://github.com/trampm-3709/product-a-lab5/issues/96) — E16 Di chuyển dữ liệu | Chờ dữ liệu mẫu |

Phần spec chưa thành issue và lý do: [task-breakdown.md](task-breakdown.md) mục 2.
