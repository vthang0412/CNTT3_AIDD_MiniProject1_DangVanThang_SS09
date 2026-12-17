Người duyệt: Admin · Trạng thái: đã duyệt

## User story
Là chị Ngọc phụ trách thư viện câu lạc bộ, mình muốn tìm sách theo từ khóa trong tên hoặc tên tác giả và xem số bản còn để trả lời bạn đọc nhanh.

## Tiêu chí chấp nhận
1. `node scripts/try.js books` → `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` và các dòng sách còn lại theo thứ tự `books.json` → mã thoát `0`.
2. `node scripts/try.js borrow S03 BD05` → `Đã tạo phiếu PM010: S03 cho BD05, hạn trả 01/01/2027` → mã thoát `0`.
3. `node scripts/try.js return PM004` → `Đã trả phiếu PM004: S03 của BD03` → mã thoát `0`.
4. `node scripts/try.js return PM003` → `Đã trả phiếu PM003: S04 của BD04 (trễ 8 ngày)` → mã thoát `0`.
5. `node scripts/try.js overdue` → `PM003 | S04 | BD04 | hạn 10/12/2026 | trễ 8 ngày` rồi `PM009 | S07 | BD02 | hạn 15/12/2026 | trễ 3 ngày` → mã thoát `0`.
6. `node scripts/try.js borrow S99 BD01` → `Không có sách S99` → mã thoát `1`.
7. `node scripts/try.js borrow S01 BD09` → `Không có bạn đọc BD09` → mã thoát `1`.
8. `node scripts/try.js borrow S05 BD04` → `BD04 có sách quá hạn, cần trả trước khi mượn` → mã thoát `1`.
9. `node scripts/try.js return PM999` → `Không có phiếu PM999` → mã thoát `1`.
10. `node scripts/try.js search mang` → `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 2/3` → mã thoát `0`.
11. `node scripts/try.js search HUNG` → `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` → mã thoát `0`.
12. `node scripts/try.js search co so` → `S04 | Cơ sở dữ liệu | Phạm Thị Lan | còn 1/2` → mã thoát `0`.
13. `node scripts/try.js search xyz` → `Không tìm thấy sách khớp từ khóa: xyz` → mã thoát `1`.
14. `node scripts/try.js search` → `Cách dùng: node src/app.js search <từ khóa>` → mã thoát `1`.
15. `node scripts/try.js search s03` → `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 2/3` → mã thoát `0`.
16. `node scripts/try.js delete-all` → dòng đầu `Cách dùng:` và đầy đủ khối cách dùng có dòng `search <từ khóa>` → mã thoát `1`.

## Ngoài phạm vi
- Không thêm lệnh thêm hoặc sửa sách; chị Ngọc tự sửa `data/books.json`.
- Không phân trang, không sắp xếp riêng và không thêm giao diện.
- Không tìm trong mã phiếu, tên bạn đọc hoặc nội dung chưa có trong dữ liệu sách.
