# AIDD-k24 — Session 05 — Bài 01

**Màn hình:** Lịch của tôi (dự án `app`, bài `ex01`)
**Nhiệm vụ:** Đối chiếu sản phẩm với 5 quyết định trong `app/docs/design-decisions.md`, giao agent sửa đúng chỗ lệch, bấm thử lại từng quyết định và chụp ảnh bằng chứng.

## Kết quả

- Đã đối chiếu đủ **5/5 quyết định**.
- Đã sửa cả 5 chỗ lệch trong `app/src/MyBookings.jsx` và `app/src/styles.css`.
- Kiểm tra tự động sau khi sửa: **17/17 PASS** (`evidence/ket-qua-kiem-tra.json`).
- Ảnh trước/sau khi sửa nằm trong `evidence/`.

## Cấu trúc thư mục

```text
AIDD-k24_AIDD_Session05_Ex01/
├─ app/                         # sản phẩm (React + Vite + API SQLite)
│  ├─ docs/design-decisions.md  # 5 quyết định thiết kế của nhóm
│  ├─ src/MyBookings.jsx        # màn Lịch của tôi đã sửa
│  ├─ src/styles.css
│  └─ ...
├─ docs/doi-chieu-5-quyet-dinh.md  # bảng đối chiếu + cách bấm thử
├─ evidence/                    # ảnh trước/sau + kết quả kiểm tra
├─ ai-log.md                    # nhật ký giao việc theo mẫu
└─ README.md
```

## Chạy dự án

Cần Node.js 22.13 trở lên. Mở thư mục `app` và chạy 2 terminal:

```bash
npm install
npm run server   # API tại http://localhost:5191
npm run dev      # web tại http://localhost:5190
```

Dữ liệu mẫu được tự tạo khi chạy lần đầu. Muốn dữ liệu về ban đầu: tắt server, xóa `app/server/data.db`, chạy lại `npm run server`.

## Bảng đối chiếu

Xem đầy đủ tại [`docs/doi-chieu-5-quyet-dinh.md`](docs/doi-chieu-5-quyet-dinh.md). Tóm tắt:

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng 5 cột | Thẻ | `evidence/before-01-danh-sach.png` → `evidence/after-01-danh-sach-the.png` |
| 2 | Định dạng ngày & giờ | `2026-12-14`, `09:00 - 10:00` | `Thứ Hai, 14/12`, `09:00–10:00` | `evidence/before-01-danh-sach.png` → `evidence/after-01-danh-sach-the.png` |
| 3 | Màu chính & bo góc | Nút hủy xanh `#1d4ed8`, bo `2px` | `#b3121b`, bo `8px` | `evidence/before-01-danh-sach.png` → `evidence/after-01-danh-sach-the.png` |
| 4 | Hủy lịch | Bấm "Hủy" là mất lịch ngay, không xác nhận | Xác nhận tại chỗ bằng "Chắc chắn hủy", không dùng `confirm()` | `evidence/before-02-huy-khong-xac-nhan.png` → `evidence/after-02-xac-nhan-tai-cho.png` |
| 5 | Không còn lịch | Chỉ ghi "Không có dữ liệu." | Lời nhắn + nút "Đặt phòng" | `evidence/before-03-trang-thai-trong.png` → `evidence/after-04-trang-thai-trong.png` |
