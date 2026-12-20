# Nhật ký rà soát và sửa lỗi P3

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `package.json` dòng 3 (`"test": "node --test test/report.test.js"`) | Loại bỏ | Ngoài phạm vi (đề chỉ cho sửa `src/report.js`) và làm `npm test` bỏ sót `filters.test.js`, `giang_vien.test.js` (chỉ chạy 3/7 test). | `git diff HEAD~1` thấy sửa `package.json`; chạy `npm test` chỉ báo `tests 3, pass 3`, còn `node --test` báo `tests 7, pass 5, fail 2`. Sau khi khôi phục `"node --test"`, `npm test` chạy đủ 7/7. |
| `src/report.js` dòng 21–22 (`dm` đổi sang `DD/MM/YYYY`) | Loại bỏ | Ngoài phạm vi yêu cầu và làm hỏng định dạng ngày `DD/MM` của các dòng cũ lẫn phần `Việc chưa giao:`. | `git diff HEAD~1` thấy sửa `dm`; `node src/app.js 2026-12-11` in `14/12/2026` và `10/12/2026`; `node --test` trượt test `báo cáo tuần: phần Việc chưa giao ở cuối`. Sau khi trả về `DD/MM`, `node src/app.js 2026-12-11` in `14/12`, `10/12` và test qua. |
| `src/report.js` dòng 27 (`const free = tasks.filter(t => !t.owner)...`) | Sửa | Thiếu điều kiện `!t.done` nên in cả việc chưa có người nhưng đã hoàn thành. Sửa thành `tasks.filter(t => !t.done && !t.owner)`. | `node --test` trượt test `Việc chưa giao: không ghi việc đã xong` (in thừa `- Viết tài liệu · 12/12/2026`). Sau khi thêm `!t.done`, `npm test` qua 7/7. |
| `src/report.js` dòng 36–37 (`'Việc chưa giao:', ...free`) | Giữ | Đặt đúng tiêu đề và vị trí ở cuối báo cáo chung theo yêu cầu (a). | `node src/app.js 2026-12-11` in cuối báo cáo `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; `npm test` qua test `báo cáo tuần: phần Việc chưa giao ở cuối`. |
| `src/report.js` dòng 45–46 (`soon` và `none = ['- Không có việc nào']`) | Giữ | Tính đúng danh sách việc sắp đến hạn của từng người và chuẩn bị dòng thông báo khi trống theo yêu cầu (b). | `node src/app.js 2026-12-11 Nam` phần `Sắp đến hạn (thứ Bảy – thứ Hai):` in `- Không có việc nào`; `npm test` qua test `báo cáo riêng của Nam: phần Sắp đến hạn trống ghi Không có việc nào`. |
| `src/report.js` dòng 50 & 52 (`...(g.late.length ? ... : none)` và `...(soon.length ? ... : none)`) | Giữ | Áp dụng nhất quán `- Không có việc nào` cho cả mục `Quá hạn` và `Sắp đến hạn` khi trống trong báo cáo riêng. | `node src/app.js 2026-12-11 Nam` giữ nguyên 2 việc quá hạn, phần sắp đến hạn trống hiện `- Không có việc nào`; `npm test` đạt `pass 7, fail 0`. |

Số lượt gửi cho agent: 1/3 lượt.
