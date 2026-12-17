# V-Key — Bộ gõ tiếng Việt thông minh

> **© 2026 V-Key v1.8.4 — Bản quyền thuộc về tác giả Nguyễn Hoàng Vương**  
> *Ủy viên Ủy ban Kiểm tra Đảng ủy xã Hàm Thạnh, tỉnh Lâm Đồng*

**V-Key** là bộ gõ tiếng Việt gọn nhẹ (chỉ 1 tệp `V-Key.exe` duy nhất cho Windows 10/11 64-bit), tích hợp tự sửa lỗi gõ sai theo ngữ cảnh, **Chế độ Công vụ**, **Hồ sơ đồng bộ trọn gói nhúng trực tiếp trong EXE** (Thư viện + Gõ tắt + Tự học + Chặn theo ngữ cảnh), bảng gõ tắt tương thích UniKey/EVKey, lịch sử Clipboard RAM an toàn và cơ chế tự động cập nhật tải nền có đối chiếu chữ ký số **ECDSA P-256 + SHA-256**.

---

## Tải bản mới nhất (`v1.8.4`)

- **Tải trực tiếp:** [`V-Key.exe` (Windows 64-bit — 2.1 MB)](https://raw.githubusercontent.com/vuonghoang512/v-key/main/releases/V-Key.exe)
- **Manifest chữ ký số:** [`releases/V-Key-manifest.json`](https://raw.githubusercontent.com/vuonghoang512/v-key/main/releases/V-Key-manifest.json)
- **Khóa công khai kiểm chứng (ECDSA P-256):** [`releases/vkey_release_public.pem`](https://raw.githubusercontent.com/vuonghoang512/v-key/main/releases/vkey_release_public.pem)
- **SHA-256 (`V-Key.exe` v1.8.4):** `f9910e7339c58a8023753b99783c154da2ebfc01643d10af1604178a835814c0`

---

## Tính năng nổi bật

- **Hồ sơ đồng bộ trọn gói trong `V-Key.exe`**: nhúng sẵn thư viện từ điển mở rộng, bảng gõ tắt, dữ liệu tự học và quy tắc chặn theo ngữ cảnh ngay trong 1 tệp `V-Key.exe` duy nhất; hỗ trợ **Xuất hồ sơ (`V-Key-HoSo.txt`)**, **Nhập hồ sơ** (Đồng bộ 100% hoặc Gộp thêm) và **Đồng bộ dữ liệu chuẩn từ V-Key.exe** để mọi máy giống hệt nhau chỉ bằng 1 lần nhấn Cập nhật.
- **Telex & VNI song song**, bỏ dấu tự do, kiểu dấu mới/cũ; giữ chuẩn toàn bộ nguyên âm đơn & từ ngắn tiếng Việt (`as` → `á`, `is` → `í`, `if` → `ì`, `of` → `ò`, `or` → `ỏ`, `us` → `ú`, `aa` → `â`, `aw` → `ă`, `has` → `há`, `this` → `thí`, `now` → `nơ`, `tree` → `trê`…), dấu câu (`này?`, `'tiếng Việt'`), chữ viết tắt (`đ/c`, `Đ/c`, `12/QĐ-UBND`, `TP.HCM`) và gõ dấu mượt từ từ đầu trên trình duyệt.
- **Chế độ Công vụ**: tắt hoàn toàn lịch sử Clipboard (xóa sạch RAM ngay khi bật) và tính năng tự học từ sai của V-Key; vẫn giữ đầy đủ gõ dấu, bảng gõ tắt và sao chép/dán (`Ctrl+C`/`Ctrl+V`) của Windows.
- **3 chế độ tự sửa lỗi rõ rệt**: `Không sửa` | `Vừa (Khuyên dùng)` | `Mạnh (Sửa sâu)` kết hợp bộ từ điển Viet74K (7.579 âm tiết, >70.000 từ ghép hành chính & đời sống) và >41.000 từ tiếng Anh (giữ mượt câu tiếng Anh nhờ khôi phục ngược đầu câu).
- **Bảng gõ tắt (Nhập / Xuất)**: hỗ trợ cả định dạng V-Key và tệp gõ tắt xuất từ UniKey / EVKey (UTF-8 & UTF-16).
- **Lịch sử Clipboard (`Alt + Shift + V`)**: lưu tạm tối đa 10 mục trên RAM, tự bỏ qua trình quản lý mật khẩu, xóa sạch RAM khi thoát.
- **Cập nhật tự động tải nền bảo mật 5 lớp** (tắt mặc định, người dùng chủ động bật):
  1. Không liên kết tĩnh DLL mạng (`winhttp.dll` & `bcrypt.dll` chỉ nạp tạm từ `System32` khi kiểm tra/tải cập nhật).
  2. Chỉ cho phép kết nối **HTTPS** tới danh sách tên miền tin cậy; tải bản mới ở chế độ nền không treo giao diện.
  3. Chống hạ cấp phiên bản (**SemVer** `remote > current`).
  4. Xác thực chữ ký số tác giả **ECDSA P-256** (Windows CNG) trên tệp manifest.
  5. Kiểm tra toàn vẹn **SHA-256** (so sánh constant-time) + kiểm tra định dạng **PE64 Windows GUI** trước khi tự thay thế và khởi động lại.

---

## Giấy phép từ điển nguồn mở

V-Key nhúng bộ từ điển tiếng Việt nguồn mở Viet74K (Hồ Ngọc Đức, giấy phép GNU GPLv2 — xem [LICENSE-Viet74K-GPLv2.txt](LICENSE-Viet74K-GPLv2.txt)).
