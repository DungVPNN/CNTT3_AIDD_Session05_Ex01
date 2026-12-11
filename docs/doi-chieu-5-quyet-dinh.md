# Đối chiếu 5 quyết định thiết kế — màn "Lịch của tôi"

Nguồn quyết định: `app/docs/design-decisions.md`.

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng `<table>` 5 cột có viền | Danh sách thẻ (`article.booking-card`) | [before-01](../evidence/before-01-danh-sach.png) → [after-01](../evidence/after-01-danh-sach-the.png) |
| 2 | Định dạng ngày & giờ | Ngày `2026-12-14`; giờ `09:00 - 10:00` (gạch ngang, có dấu cách) | Ngày `Thứ Hai, 14/12`; giờ `09:00–10:00` (gạch ngang dài, không dấu cách) | [before-01](../evidence/before-01-danh-sach.png) → [after-01](../evidence/after-01-danh-sach-the.png) |
| 3 | Màu chính & bo góc nút | Nút hủy màu xanh `#1d4ed8`, bo góc `2px` | Màu chính `#b3121b`, nút bo góc `8px` | [before-01](../evidence/before-01-danh-sach.png) → [after-01](../evidence/after-01-danh-sach-the.png) |
| 4 | Hủy lịch | Bấm "Hủy" là lịch biến mất ngay, không có bước xác nhận | Xác nhận ngay trên thẻ bằng nút "Chắc chắn hủy" (kèm "Giữ lại"), không dùng `confirm()` | [before-02](../evidence/before-02-huy-khong-xac-nhan.png) → [after-02](../evidence/after-02-xac-nhan-tai-cho.png) |
| 5 | Khi không còn lịch | Chỉ hiện dòng chữ "Không có dữ liệu." | Hiện lời nhắn và nút "Đặt phòng" | [before-03](../evidence/before-03-trang-thai-trong.png) → [after-04](../evidence/after-04-trang-thai-trong.png) |

## Cách bấm thử từng quyết định

| Quyết định | Thao tác đã bấm | Kết quả sau khi sửa |
|---|---|---|
| 1. Thẻ, không bảng | Mở "Lịch của tôi" | Không còn phần tử `<table>`; có 2 thẻ lịch. |
| 2. Ngày & giờ | Đọc nội dung từng thẻ | `Thứ Hai, 14/12 · 09:00–10:00` và `Thứ Ba, 15/12 · 14:00–15:30`. |
| 3. Màu & bo góc | Đo màu nền, bo góc của nút điều hướng đang chọn và nút hủy | Nền `rgb(179, 18, 27)` = `#b3121b`; bo góc `8px`; nút hủy không còn màu xanh. |
| 4. Hủy lịch | Bấm "Hủy lịch" → "Giữ lại"; sau đó bấm "Hủy lịch" → "Chắc chắn hủy" | Hiện xác nhận tại chỗ, lịch vẫn còn khi chưa xác nhận; bấm "Chắc chắn hủy" mới mất lịch. Không có hộp thoại `confirm()`. |
| 5. Trạng thái trống | Hủy nốt lịch cuối cùng → bấm "Đặt phòng" | Hiện "Bạn chưa có lịch đặt phòng nào." + nút "Đặt phòng"; bấm nút mở màn "Đặt phòng họp". |

Kết quả kiểm tra tự động: **17/17 PASS**, chi tiết trong [`ket-qua-kiem-tra.json`](../evidence/ket-qua-kiem-tra.json).

## Ảnh bằng chứng

**Trước khi sửa**

- `evidence/before-01-danh-sach.png` — bảng, ngày/giờ thô, nút hủy xanh bo 2px.
- `evidence/before-02-huy-khong-xac-nhan.png` — bấm "Hủy" là mất lịch ngay.
- `evidence/before-03-trang-thai-trong.png` — trạng thái trống chỉ có "Không có dữ liệu.".

**Sau khi sửa**

- `evidence/after-01-danh-sach-the.png` — danh sách thẻ, đúng định dạng ngày/giờ, đúng màu và bo góc.
- `evidence/after-02-xac-nhan-tai-cho.png` — xác nhận "Chắc chắn hủy" / "Giữ lại" ngay trên thẻ.
- `evidence/after-03-da-huy-mot-lich.png` — sau khi xác nhận hủy, lịch biến mất.
- `evidence/after-04-trang-thai-trong.png` — trạng thái trống có lời nhắn + nút "Đặt phòng".
- `evidence/after-05-tu-trang-trong-dat-phong.png` — bấm "Đặt phòng" từ trạng thái trống mở đúng màn đặt phòng.
