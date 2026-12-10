# Bài 4: Không tin lời "đã xong"

Họ tên: [Điền họ tên của bạn]
Lớp: [Điền lớp của bạn]

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thừa dòng `DEBUG` ngoài mẫu hợp đồng | `diff.txt` dòng `+ console.log('DEBUG open =', open.length);`; `ket_qua_lenh.txt` và lần tự chạy `node todo.js next` in thêm dòng `DEBUG open = 2` trước `Việc tiếp theo: #1: Đặt phòng họp` | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng debug làm sai định dạng đầu ra |
| Bị sập (crash) khi không còn việc chưa xong | `ket_qua_lenh.txt` và lần tự chạy `node todo.js next` sau khi `done 1`, `done 2`: in `DEBUG open = 0` rồi ném lỗi `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát `1`) tại dòng `console.log(\`Việc tiếp theo: #${task.id}: ${task.title}\`);` | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã `0`) |
| Tự ý thêm tệp `README.md` ngoài phạm vi | `bao_cao_agent.txt` ghi `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; thư mục `ban_giao/` có tệp mới `README.md` | Loại bỏ | Hợp đồng ghi rõ "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Thêm hàm thừa `listOpen()` không được gọi ở đâu | `diff.txt` thêm `+ function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }`, nhưng hàm `next()` ngay dưới lại tự lọc `data.tasks.filter(t => !t.done).sort(...)` chứ không gọi `listOpen()` | Loại bỏ | Mã chết không dùng tới, không có trong yêu cầu, làm rối `todo.js` |
| Lời báo "Chạy thử, các test đều qua" không có bằng chứng và sai sự thật | `bao_cao_agent.txt` ghi `- Chạy thử, các test đều qua.`, nhưng `ket_qua_lenh.txt` không có bộ test nào đạt mà ghi nhận rõ lệnh `next` in thừa `DEBUG open = 2` và sập với `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không thể tin lời báo của agent khi bằng chứng chạy thật cho thấy lệnh sai hợp đồng; cần trả lại yêu cầu sửa và kiểm chứng lại |
| Logic chọn việc chưa xong số nhỏ nhất, mẫu in khi còn việc, đăng ký `next` và 3 lệnh cũ giữ nguyên | `diff.txt`: `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, `const commands = { add, list, done, next };`, `fail('Cách dùng: ... \| next');`; `ket_qua_lenh.txt` in đúng `Việc tiếp theo: #1: Đặt phòng họp` và 3 lệnh cũ `add`, `done`, `list` hoạt động bình thường | Giữ | Đáp ứng đúng phần chọn việc chưa xong nhỏ nhất và không làm hỏng 3 lệnh cũ |

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

**Trả lại bản này** vì bản agent giao vi phạm hợp đồng ở nhiều điểm nghiêm trọng (in thừa dòng `DEBUG`, bị sập `TypeError` khi hết việc chưa xong, tự thêm tệp `README.md` và hàm thừa `listOpen()`). Câu gửi lại cho agent: *"Bản giao chưa đạt, hãy sửa đúng 4 điểm sau: xóa dòng `console.log('DEBUG open =', open.length);`, xử lý trường hợp `open.length === 0` để in `Không còn việc nào chưa xong.` và thoát mã 0, xóa hàm thừa `listOpen()`, và xóa tệp `README.md` (chỉ sửa `todo.js`). Sau khi sửa, kiểm bằng hai lệnh: (1) có việc `#1` chưa xong thì `node todo.js next` chỉ in duy nhất một dòng `Việc tiếp theo: #1: Đặt phòng họp`, (2) đánh dấu xong mọi việc rồi chạy `node todo.js next` phải in đúng `Không còn việc nào chưa xong.` với mã thoát `0`."*

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
