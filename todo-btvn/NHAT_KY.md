# Nhật ký Bài 3: lệnh `undone`

- Họ tên: Tạ Xuân Chiến
- Lớp: CNTT3
- Chế độ ghi trong nhật ký ban đầu: `compilot`
- Ngày kiểm chứng: 2026-12-10
- Thư mục: `bai3/todo-btvn`

## 1. Lệnh đã chạy và kết quả

| Lệnh / thao tác | Kết quả thực tế |
|---|---|
| `git rev-parse --show-toplevel` | Xác nhận repository là `bai3/todo-btvn`. |
| `git status --short` (trước thao tác) | Không có đầu ra; worktree sạch. |
| `git log --oneline -5` (trước thao tác) | `4094519 Điểm xuất phát`. |
| `git remote -v` | Không có remote được cấu hình. |
| So sánh `bai2/YEU_CAU.md` với `bai3/todo-btvn/YEU_CAU.md` bằng `git diff --no-index` | Mã thoát 0, không có khác biệt; đã sao chép đúng nội dung khung Bài 2. |
| `git add YEU_CAU.md` và `git commit -m "Yêu cầu: lệnh undone"` | Tạo commit `a7c8289 Yêu cầu: lệnh undone`. |
| Kiểm tra `todos.json`, `../ban_luu.txt`, `../ban_sau.txt` trước khi tạo | Cả ba chưa tồn tại; không ghi đè dữ liệu trước đó. |
| `node todo.js add "Đặt phòng họp"` | `Đã thêm #1: Đặt phòng họp`. |
| `node todo.js add "Gửi lịch demo"` | `Đã thêm #2: Gửi lịch demo`. |
| `node todo.js done 1` | `Đã xong #1: Đặt phòng họp`. |
| `node todo.js list > ../ban_luu.txt` | Lưu được `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| `node kiem_tra.js` | **8/8 tình huống đạt**, mã thoát 0. |
| `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp`, mã thoát 0. |
| `node todo.js list` sau `undone 1` | `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| `node todo.js undone 999` | `Không có việc #999.`, mã thoát 1. |
| `node todo.js list` sau ID không tồn tại | Danh sách không đổi: cả #1 và #2 vẫn `[ ]`. |
| `node todo.js done 1` | `Đã xong #1: Đặt phòng họp`; đưa dữ liệu về trạng thái ban đầu. |
| `node todo.js list > ../ban_sau.txt` | Lưu lại `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không có khác biệt; mã thoát 0. |

## 2. Kết quả bộ kiểm tra

| Tình huống | Kết quả |
|---|---|
| 1. `add` / `list` / `done` cũ | ĐẠT |
| 2. `undone` mở lại việc đã xong và in đúng thông báo | ĐẠT |
| 3. `list` hiển thị `[ ]` sau khi mở lại | ĐẠT |
| 4. Chỉ đổi trạng thái việc được chỉ định | ĐẠT |
| 5. ID không có trong danh sách: lỗi một dòng, mã 1, dữ liệu giữ nguyên | ĐẠT |
| 6. ID không phải số: lỗi một dòng, mã 1, dữ liệu giữ nguyên | ĐẠT |
| 7. Thiếu ID: lỗi một dòng, mã 1, dữ liệu giữ nguyên | ĐẠT |
| 8. Việc chưa xong: lỗi một dòng, mã 1, dữ liệu giữ nguyên | ĐẠT |

## 3. Git diff và phạm vi

Sau khi triển khai, trước khi cập nhật nhật ký:

- `git status --short`: chỉ có `M todo.js`.
- `git diff --stat`: `todo.js | 16 ++++++++++++++--` (14 dòng thêm, 2 dòng bỏ).
- Diff chỉ thêm xử lý `undone`, đăng ký lệnh và cập nhật dòng hướng dẫn sử dụng; không sửa phần xử lý `add`, `list`, `done`.
- Các file dữ liệu kiểm chứng nằm ngoài repository hoặc bị loại khỏi theo dõi; không đưa vào commit.

## 4. Đối chiếu trạng thái Todo

Nội dung cả `../ban_luu.txt` và `../ban_sau.txt`:

```text
#1 [x] Đặt phòng họp
#2 [ ] Gửi lịch demo
```

Lệnh `git diff --no-index` trả mã 0 và không in diff. Dữ liệu `todos.json` sau khi kiểm chứng có #1 hoàn thành, #2 chưa hoàn thành như trước bước `undone`.

## 5. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `YEU_CAU.md` được sao chép nguyên văn từ khung Bài 2 | Giữ | Đã đối chiếu trực tiếp, không có khác biệt. |
| Xử lý `undone` và thông báo sử dụng | Giữ | Đáp ứng 8/8 tình huống; thao tác lỗi giữ nguyên dữ liệu. |
| Các lệnh cũ `add`, `list`, `done` | Giữ | Tình huống kiểm tra lệnh cũ đạt; thân các hàm này không đổi. |
| `todos.json`, `../ban_luu.txt`, `../ban_sau.txt` | Giữ | Dùng để kiểm chứng theo đề; không đưa dữ liệu kiểm thử vào commit. |

## 6. Kết luận và nộp bài

- Lệnh `undone` mở lại đúng công việc đã hoàn thành; việc khác không đổi.
- Bộ kiểm tra: **8/8**. Đối chiếu hai bản lưu: không khác biệt.
- Commit yêu cầu: `a7c8289 Yêu cầu: lệnh undone`.
- Remote GitHub chưa được cấu hình nên không push; không tự tạo repository hoặc đoán URL.

C:\Users\Admin\Documents\ADV-K24\SS4\S04_BTVN_tai_nguyen\S04_BTVN\bai3\todo-btvn>git log --oneline
d372de1 (HEAD -> master) Thêm lệnh undone
a7c8289 Yêu cầu: lệnh undone
4094519 Điểm xuất phát