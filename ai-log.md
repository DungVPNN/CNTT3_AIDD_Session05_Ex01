# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc `docs/design-decisions.md` của dự án `ex01/app`. Đối chiếu màn 'Lịch của tôi' với đủ 5 quyết định, lập bảng: điều cần kiểm / đang thấy / phải là / bằng chứng. Sau đó sửa `src/MyBookings.jsx` và `src/styles.css` cho đúng tài liệu, không sửa quyết định nào khác." | Agent chỉ ra 5 chỗ lệch: dùng bảng, ngày/giờ thô, nút hủy xanh bo 2px, hủy không xác nhận, trạng thái trống thiếu nút "Đặt phòng". Agent chuyển sang danh sách thẻ, thêm `formatDate`, đổi giờ sang dấu `–`, thêm xác nhận tại chỗ và trạng thái trống. | Chạy `npm run server` + `npm run dev`, mở "Lịch của tôi", so từng dòng với `docs/design-decisions.md`; đo màu/bo góc bằng DevTools; bấm thử hủy lịch và trạng thái trống. |
| 2 | "Sửa lại trạng thái trống: phải có lời nhắn và nút 'Đặt phòng' hoạt động được, dùng prop `onBookRoom` mà `main.jsx` đã truyền." | Agent thêm khối `.empty-state` với lời nhắn "Bạn chưa có lịch đặt phòng nào." và nút "Đặt phòng"; nối `onBookRoom` vào nút. | Hủy hết lịch, thấy đúng lời nhắn + nút; bấm nút mở màn "Đặt phòng họp". Chụp `after-04`, `after-05`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Agent dựng xong màn hình nhưng trạng thái trống chỉ ghi "Không có dữ liệu.", thiếu lời nhắn và nút "Đặt phòng". `MyBookings` cũng chưa nhận prop `onBookRoom` dù `main.jsx` đã truyền vào, nên không thể đi tiếp sang màn đặt phòng.
- **Phát hiện bằng cách nào:** Đối chiếu quyết định số 5 trong `docs/design-decisions.md`; hủy hết lịch của Nam rồi mở lại "Lịch của tôi" thì chỉ thấy dòng "Không có dữ liệu." (ảnh `evidence/before-03-trang-thai-trong.png`).
- **Đã xử lý và kiểm lại ra sao:** Giao agent sửa theo đúng câu chữ của quyết định 5, thêm khối trạng thái trống và nối `onBookRoom`. Kiểm lại bằng cách hủy nốt lịch cuối cùng: hiện "Bạn chưa có lịch đặt phòng nào." + nút "Đặt phòng"; bấm nút mở đúng màn "Đặt phòng họp" (`evidence/after-04-trang-thai-trong.png`, `evidence/after-05-tu-trang-trong-dat-phong.png`). Kiểm tra tự động 17/17 PASS.

## 3. Bằng chứng kiểm tra

- Bảng đối chiếu đầy đủ: `docs/doi-chieu-5-quyet-dinh.md`
- Kết quả kiểm tra tự động: `evidence/ket-qua-kiem-tra.json`
- Ảnh trước/sau khi sửa: thư mục `evidence/`
