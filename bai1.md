# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: ...
Lớp: ...

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent sẽ phải đoán lệnh `count` dùng để đếm cái gì (tổng số việc, số việc chưa xong hay đã xong) và phải in ra theo mẫu nào. |
| Bối cảnh | Chưa đạt | Agent sẽ phải đoán tệp mã nguồn chính tên là gì, dữ liệu lưu ở đâu và app hiện đã có sẵn những lệnh nào. |
| Ràng buộc | Chưa đạt | Agent sẽ phải đoán những gì không được đụng tới như không cài gói npm, không đổi cách lưu `todos.json`, giữ nguyên ba lệnh cũ và `count` chỉ được đọc dữ liệu. |
| Tiêu chí hoàn thành | Chưa đạt | Agent sẽ phải đoán cần gõ lệnh cụ thể nào để kiểm tra và đầu ra mong đợi trong từng trường hợp (có việc chưa xong, không có việc nào/đã xong hết, không ghi đè dữ liệu, lệnh cũ giữ nguyên) là gì. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để đếm và in ra số việc chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal qua `node todo.js <lệnh>`. Tệp chính là `todo.js` nằm cùng thư mục với tệp dữ liệu `todos.json`, hiện đang có ba lệnh `add`, `list`, `done`. Khi chạy `list`, mỗi việc chưa xong in dạng `#<số> [ ] <tên việc>` và việc đã xong in dạng `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi cấu trúc lưu trữ của `todos.json`. Lệnh `count` chỉ đọc dữ liệu, không được ghi đè hay tạo mới `todos.json`. Ba lệnh cũ (`add`, `list`, `done`) phải chạy và in ra đúng như trước.

Tiêu chí hoàn thành:
- Khi có 3 việc chưa xong (có thể kèm việc đã xong): chạy `node todo.js count` in đúng một dòng `Còn 3 việc chưa xong.` và thoát mã 0.
- Khi chưa có việc nào (chưa có `todos.json` hoặc danh sách rỗng): chạy `node todo.js count` in đúng một dòng `Còn 0 việc chưa xong.` và thoát mã 0.
- Khi mọi việc đều đã xong: chạy `node todo.js count` in đúng một dòng `Còn 0 việc chưa xong.` và thoát mã 0.
- Sau khi chạy `node todo.js count`, nội dung tệp `todos.json` không bị thay đổi (hoặc không bị tạo mới nếu trước đó chưa có).
- Ba lệnh cũ: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js list`, `node todo.js done 1` vẫn in đúng định dạng và hoạt động y như trước.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
