# HCMUT ERO Suite — Bộ Công Cụ Hợp Nhất Phòng Đối Ngoại ĐHBK

> Phiên bản hiện hành: <!-- hcmut-ero-suite:version:start -->`4.2.11`<!-- hcmut-ero-suite:version:end -->
> Gói cài đặt Windows (`amd64`): <!-- hcmut-ero-suite:package:start -->`HCMUT-ERO-Suite-4.2.11-windows-amd64.exe`<!-- hcmut-ero-suite:package:end -->

Ứng dụng Desktop Windows (`10`/`11`, `amd64`) hợp nhất **7 công cụ nghiệp vụ Phòng Đối ngoại — Trường Đại học Bách khoa (ĐHQG-HCM)** trong một cửa sổ Electron duy nhất, vận hành ưu tiên ngoại tuyến (local-first) trên Core Daemon Python nhúng (`127.0.0.1`), SQLite WAL và kho khóa mã hóa Windows DPAPI, kèm **Executive Control Tower** (Trung tâm Tổng quan vòng đời chuyên gia & Radar cảnh báo) và **Bảng lệnh nhanh** (`Ctrl+K`).

---

## Kiến trúc Tổng quan (Localhost Multi-Module)

- **Vỏ Desktop Electron & Node Bridges (`127.0.0.1`):** Quản lý vòng đời cửa sổ, phím tắt toàn cục (`Ctrl+K`, `Alt+1..7`, `Alt+Home`), tách RPC loopback `127.0.0.1` trực tiếp qua `node:http` kèm retry/backoff lỗi kết nối nhất thời và hạ cấp khởi động non-fatal khi `core_daemon` vẫn sống, nạp lười phân hệ, vận hành **Kiểm tra NA2** và bridge cục bộ **Đối chiếu NA2** (`18781–18795`) với xác thực token phiên (`X-Suite-Token`).
- **Core Daemon Python Nhúng (`127.0.0.1`, cổng `18765–18779`):** Đóng gói sẵn Python 3.13 độc lập cùng máy chủ HTTP gia cố hàng đợi (`SO_EXCLUSIVEADDRUSE`, phản hồi `500` JSON có kiểm soát), 5 phân hệ nghiệp vụ (`ero`, `visasync`, `visaextend`, `trcsync`, `gpldsync`), động cơ liên thông vòng đời nhân sự (`/_workflow/*`) và chỉ số tổng hợp cho Control Tower (`/_suite/*`).
- **OCR Worker Tách biệt:** Khởi tạo theo nhu cầu khi quét PDF ảnh và tự giải phóng sau 180 giây không hoạt động.
- **Lưu trữ & Bảo toàn Dữ liệu Người dùng (`%APPDATA%`):** Dữ liệu SQLite WAL, cấu hình và kho khóa DPAPI được lưu tại `%APPDATA%\HCMUT ERO Suite`, `%APPDATA%\HCMUT-ERO-Suite`, `%APPDATA%\VisaSync`, `%APPDATA%\VisaExtendSync`, `%APPDATA%\TRCSync`, `%APPDATA%\GPLDSync`; hỗ trợ sao lưu trực tuyến an toàn SQLite WAL và kiểm chứng tính toàn vẹn qua `--verify`.

---

## 7 Phân hệ Tích hợp

### 01 · Kiểm định & Đối chiếu Hồ sơ NA2
1. **Kiểm tra NA2 (OCR Hồ sơ)** (`Alt+1`) — Đọc PDF/DOCX và nhận dạng OCR MRZ + VIZ ngoại tuyến, phát hiện sai lệch họ tên, hộ chiếu, ngày sinh, quốc tịch và bản sao trùng lặp.
2. **Đối chiếu NA2 ↔ Tờ khai Thị thực** (`Alt+2`) — Trích xuất kẻ bảng Vector PDF theo từng dòng nhân sự và hỗ trợ kiểm chứng độc lập bằng Google Gemini AI (tùy chọn dự phòng đa model).

### 02 · Hệ sinh thái Đồng bộ Google Sheet (4 phân hệ)
3. **VisaSync** (`Alt+3`) — Xin cấp Visa mới (sheet 16 cột `A–P`), tra cứu ngoại tuyến, quét thư mục chống ảo giác theo vai trò tài liệu/lọc trích dẫn pháp lý, dọn dẹp 2 pha `Cột P` có sao lưu kép `SQLite WAL` + Sheet/XLSX và chống trùng hộ chiếu/tên đảo thứ tự.
4. **VisaExtendSync** (`Alt+4`) — Gia hạn Thị thực NA5 (Direct-NAS SSOT, sheet 46 cột `A–AT`), tối ưu nhánh tắt `< 2026` (`0` OCR/AI), quy trình 5 bước cho hồ sơ `>= 2026` (NA5 DOCX/PDF, hộ chiếu MRZ, tem gia hạn Mẫu #1 với bộ khóa chống rò rỉ `R0/D1..D5/V1`, khử trùng lặp từ chối 1 tệp–1 bản ghi & chống bình luận AI/ảnh chân dung), bàn giao xanh chuẩn tắc theo tệp hộ chiếu dán visa mới (`H1`/`H2`) kèm nút **Check tay bàn giao** lưu bền vững SQLite & đồng bộ 2 chiều Google Sheet `AQ`/`AT` (chứng từ thanh toán PDF `0` OCR/AI chỉ xem nhanh không tự bàn giao), tự chữa lành cache cũ, chuyển nhanh chế độ AI trực tuyến / Local cục bộ và sắp xếp tách bạch UI (DESC) / Sheet (ASC).
5. **TRCSync** (`Alt+5`) — Thẻ tạm trú sau GPLĐ NA6/NA8 (sheet `.xlsx` 66 cột), giao diện toàn chiều rộng 3 tầng `style-src 'self'`, quét đệ quy + phóng đại ảnh hẹp, liên thông chỉ đọc sang `GPLDSync`, cảnh báo hạn hộ chiếu `< 0`/`< 30` ngày, chế độ Dual-Engine (`AI trực tuyến`/`Local`/`Hybrid`) và xem ảnh 2 cánh.
6. **GPLDSync** (`Alt+6`) — Giấy phép lao động Mẫu 03 theo NĐ 219 (sheet 73 cột `A–BU` + Tab 41 Nhật ký nộp), giao diện toàn chiều rộng 3 tầng `style-src 'self'` (`0` `alert()`), bóc tách giới hạn Mục I & quét `100%` khối `Nơi nhận:`, cảnh báo hạn hộ chiếu `< 0`/`< 30` ngày, sửa lỗi tất định, chế độ Dual-Engine (`AI trực tuyến`/`Local`/`Hybrid`) và theo dõi đa lượt nộp.

### 03 · Quản trị Cơ sở Dữ liệu Tổng thể
7. **Quản trị CSDL ERO Pro** (`Alt+7`) — Lưu trữ tập trung 5 mảng công việc Đối ngoại (Đoàn vào, Hợp đồng, Ký kết MoU, Đoàn ra, Hội nghị quốc tế) trên SQLite WAL với lịch sử kiểm toán, thùng rác khôi phục, nhập tài liệu AI, xuất/nhập Excel đa tầng và đồng bộ 2 chiều qua Google Apps Script Bridge.

---

## Cài đặt, Kiểm chứng Phiên bản & SHA-256

### 1. Cài đặt trên Windows 10/11 (`amd64`)
1. Tải gói cài đặt NSIS Unicode từ mục GitHub Releases: tên tệp theo chuẩn `HCMUT-ERO-Suite-<Version>-windows-amd64.exe` cùng tệp `checksums.txt` và `change.md`.
2. Khuyến nghị kiểm tra mã băm SHA-256 trước khi chạy bộ cài:
   ```powershell
   Get-FileHash .\HCMUT-ERO-Suite-<Version>-windows-amd64.exe -Algorithm SHA256
   Get-Content .\checksums.txt
   ```
3. Chạy tệp cài đặt (mặc định cài vào `%LOCALAPPDATA%\Programs\HCMUT-ERO-Suite` không cần quyền Administrator; toàn bộ dữ liệu hiện có trong `%APPDATA%` được sao lưu trước khi nâng cấp và giữ nguyên khi gỡ cài đặt).

### 2. Tự cập nhật ngầm
Từ phiên bản đầu tiên có tính năng này, ứng dụng tự tải bản mới từ GitHub Releases trong lúc làm việc. Khi cửa sổ đã thu xuống khay khoảng 2 phút, hoặc máy không ai dùng 30 phút, ứng dụng tự cài bản mới rồi mở lại. Nếu phân hệ đang quét, đồng bộ hoặc còn biểu mẫu đang mở thì ứng dụng chờ xong mới cài. Bản 4.2.5 trở về trước chỉ cài khi thoát hẳn. Chỉ bản có chữ ký đúng mới được cài. Dữ liệu trong `%APPDATA%` giữ nguyên.

Muốn tắt, đặt biến môi trường `SUITE_AUTO_UPDATE=0` rồi mở lại ứng dụng. Bản portable không tự cập nhật.

### 3. Kiểm tra nhanh phiên bản qua dòng lệnh (`--version`)
Ứng dụng hỗ trợ xuất nhanh tên và phiên bản ra stdout mà không khởi tạo cửa sổ Chromium hay khóa single-instance:

```powershell
& "$env:LOCALAPPDATA\Programs\HCMUT-ERO-Suite\HCMUT-ERO-Suite.exe" --version | Out-String
```

Kết quả mong đợi có dạng `HCMUT-ERO-Suite <Version>` với exit code `0`.

---

## Bản quyền

Phát hành theo giấy phép MIT — xem chi tiết tại tệp [LICENSE](LICENSE). Ghi chú thay đổi từng phiên bản được lưu tại [change.md](change.md).
