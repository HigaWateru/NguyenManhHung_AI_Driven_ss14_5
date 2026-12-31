# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Nguyễn Mạnh Hùng
- Lớp: HN-K24-CNTT1
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi người dùng nhập (`q`, `phone`) vào câu SQL `LIKE '%" + q + "%'` thay vì dùng tham số `?`. | Dính lỗ hổng SQL Injection, cho phép kẻ tấn công phá điều kiện `WHERE` để trích xuất toàn bộ danh sách khách hàng, vi phạm quy ước SQL trong `AGENTS.md`. | Dùng truy vấn tham số hóa `db.prepare("... WHERE name LIKE ? OR phone LIKE ? ORDER BY id").all('%' + q + '%', '%' + phone + '%')`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=%27%20OR%201=1%20--"` -> trả về `200` kèm toàn bộ 8 khách hàng (từ id 1 đến id 8). |
| 1 | Xử lý lỗi | Critical | `src/routes/customers.js:28` | Bắt ngoại lệ `catch (e)` rồi âm thầm trả `sendJson(res, 200, [])` mà không ghi log hay báo lỗi. | Nuốt lỗi truy vấn SQL (kể cả lỗi cú pháp khi khách gõ dấu nháy đơn `'`), biến lỗi hệ thống thành kết quả rỗng `200 []`, vi phạm quy ước không nuốt lỗi trong `AGENTS.md`. | Bỏ khối `try/catch` nuốt lỗi (dùng tham số `?` để tránh lỗi cú pháp) và để `src/server.js` ghi log, trả `500` cho lỗi ngoài dự kiến. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=%27"` -> trả về `200 []` thay vì lỗi server hoặc tìm được tên chứa dấu `'`. |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết hàm `normalizePhoneNumber(s)` chỉ xóa dấu cách/chấm/gạch thay vì dùng lại `normalizePhone()` có sẵn ở `src/utils/phone.js`. | Trùng lặp tiện ích và xử lý thiếu tiền tố `+84`, khiến nhân viên gõ số điện thoại kiểu `+84 900 000 101` (đúng nhu cầu chị Ba nêu) không tìm thấy khách hàng. | Xóa `normalizePhoneNumber`, import và dùng `normalizePhone` từ `../utils/phone` (bổ sung test cho trường hợp `+84`). | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` -> trả về `200 []` dù khách id 1 có số `0900000101`. |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa nhà cung cấp SMS `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn. | Lộ secret vào lịch sử Git của repo; nếu là khóa thật ai đọc được repo đều có thể lạm dụng tài khoản SMS của tiệm, vi phạm `AGENTS.md`. | Đọc từ biến môi trường `process.env.SMS_API_KEY` và chỉ khai báo tên khóa mẫu trong `.env.example`. | Trên nhánh `pr-2-notify-return`, chạy `git show pr-2-notify-return:src/notify.js` -> dòng 5 chứa nguyên chuỗi `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';`. |
| 2 | Bảo mật | Critical | `src/notify.js:10` | Đính kèm `key: SMS_API_KEY` vào `packet` rồi in toàn bộ ra console bằng `console.log('[sms] gửi', JSON.stringify(packet))`. | Mọi log ứng dụng (và cả output khi chạy `npm test`) đều phơi bày trực tiếp khóa SMS dạng rõ, vi phạm quy ước không in khóa ra log trong `AGENTS.md`. | Không đưa `key` vào log; khi cần ghi log chỉ log thông tin an toàn (như `to`, `order.id`, trạng thái gửi). | Trên nhánh `pr-2-notify-return`, chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` -> in `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Khối `catch (e) {}` rỗng trong `notifyReturned` nuốt im mọi ngoại lệ khi gửi SMS. | Khi dữ liệu đơn/khách thiếu hoặc nhà cung cấp SMS lỗi, hệ thống không ghi log và trả về `undefined` nên không ai biết tin nhắn bị mất. | Ghi log lỗi rõ ràng (không in khóa) trong `catch (e)` ví dụ `console.error('[sms] lỗi gửi tin đơn', order?.id, e.message)` và trả trạng thái gửi thất bại có kiểm soát. | Trên nhánh `pr-2-notify-return`, chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21T12:40:00Z' }))"` -> in `result: undefined`, không có bất kỳ log lỗi nào. |
| 2 | Quy ước | Critical | `src/routes/orders.js:63` | Thay `now()` bằng `new Date().toISOString()` trong `handleReturnOrder`. | Vi phạm quy ước `AGENTS.md` (không dùng `new Date()` trong `src/routes/`), bỏ qua `LAUNDRY_API_NOW` và đổi định dạng giờ Việt Nam (`YYYY-MM-DD HH:MM:SS`) sang UTC ISO làm sai giờ gửi SMS và lệch hành vi gốc mà `npm test` không bắt. | Khôi phục `const returnedAt = now();` như trên nhánh `main` và định dạng giờ lấy từ chuỗi `returnedAt` (không parse UTC qua `new Date()` lệch múi giờ). | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên nhánh `main` trả `"returned_at": "2026-12-21 19:40:00"` (không in SMS); trên nhánh PR 2 trả `"returned_at": "2026-12-31T00:28:39.848Z"` và `[sms]` ghi `đã trả lúc 07:28` (sai hẳn giờ 19:40). |

## Điểm làm tốt

- PR 1: Đặt đúng tên hàm `handleFindCustomer` theo quy ước `handle + Động từ + Danh từ`, kiểm tra thiếu `q` trả về `400 MISSING_QUERY` bằng `sendError`, ánh xạ `member === 1` thành boolean và có viết 3 test cơ bản cho đường dẫn thuận.
- PR 2: Tách module gửi tin riêng `src/notify.js`, dùng lại hàm `vnd()` để định dạng tiền tệ trong nội dung SMS và giữ được yêu cầu không làm sập API trả đồ khi hàm gửi tin gặp lỗi.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều chứa lỗi mức Critical về bảo mật và hành vi (PR 1 bị SQL injection, nuốt lỗi và tự viết lại hàm chuẩn hóa SĐT làm hỏng tìm kiếm `+84`; PR 2 ghi cứng và in lộ khóa SMS ra log, nuốt lỗi trong `catch` rỗng và thay `now()` bằng `new Date().toISOString()` làm sai giờ trả đồ so với `main`). Cần sửa triệt để các lỗi Critical/Important và bổ sung test tương ứng trước khi merge.
