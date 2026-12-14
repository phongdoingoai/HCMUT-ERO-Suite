# Lịch sử phiên bản HCMUT ERO Suite

## [Version 4.1.3] - 2026-12-14
- Triển khai kiến trúc trích xuất tài liệu 3 tầng cho toàn bộ 5 phân hệ ERO (`Hồ sơ đoàn`, `CSDL ERO`, `Ký kết MoU`, `Tiếp đoàn`, `Văn bản đến/đi`): Tầng 1 Gemini (kèm tùy chọn chế độ tiết kiệm hạn mức 1 lượt `1-pass`), Tầng 2 nguồn AI dự phòng tương thích OpenAI / Local Ollama có kiểm tra chống SSRF, ghim IP qua TLS và lưu khóa bằng Windows DPAPI, cùng Tầng 3 bộ quy tắc tất định ngoại tuyến luôn sẵn sàng.
- Mở khóa vùng kéo-thả tiếp nhận tài liệu ngay cả khi không có khóa API hoặc đang ngoại tuyến, tự động hạ tầng mượt mà về Tầng 3 mà không gián đoạn thao tác nhập liệu.
- Bổ sung biểu ngữ thông báo minh bạch tầng xử lý/hạ tầng trên giao diện rà soát, cấu hình Tầng 2 trong Cài đặt và cơ chế bộ nhớ đệm nhận biết tầng xử lý (`tier-aware cache`) tự động nâng cấp kết quả khi chuyển sang tầng cao hơn.

## [Version 4.1.2] - 2026-12-14
- Bổ sung quy trình AI Intake hai đích cho `CSDL ERO` (`Ký kết MoU` + `Tiếp đoàn`) với giao diện rà soát 2 tab kèm hộp kiểm chọn bản ghi trước khi lưu.
- Bảo đảm thứ tự hiển thị đơn điệu theo bản ghi mới nhất ở đầu danh sách khi thêm hoặc cập nhật dữ liệu trong `CSDL ERO`.
- Khắc phục cảnh báo trùng lặp dương tính giả cho các tiền tố/từ khóa ngắn (`GROUP`, `MAI`) và áp dụng quy tắc chuẩn hóa `quocGiaQuocTe = "Việt Nam"` cho MoU ký kết trong nước.

## [Version 4.1.1] - 2026-12-13
- Tối ưu định tuyến và ngân sách thời gian cho AI Intake hai lượt song song (`P1`/`P2`): nâng tổng ngân sách cấu trúc lên `135s` với sàn dự phòng `45s` khi chuyển model lúc gặp lỗi `504`/quá thời gian, không để lỗi tạm thời làm nhiễm cấu hình chọn model và hiển thị bộ đếm thời gian xử lý trực tiếp theo giây.
- Đồng bộ tức thời huy hiệu tổng số hồ sơ `CSDL ERO` trên thanh tab vỏ Electron khi thêm hoặc sửa bản ghi (từ AI Intake lẫn thao tác thủ công) qua tín hiệu loopback cục bộ có xác thực token phiên mà không cần tải lại giao diện hay đồng bộ Google Sheet.
- Tách bạch trạng thái giao diện rà soát AI với biểu mẫu nhập thủ công, loại bỏ tình trạng hiển thị hai nút Lưu hoạt động song song và bảo vệ phím tắt `Ctrl+S` theo đúng chế độ đang thao tác.

## [Version 4.1.0] - 2026-12-09
- Gia cố AI Gateway, quy trình Intake bất đồng bộ (chống kẹt trạng thái `AI_P1`), bổ sung cổng kiểm tra khả năng đọc OCR trước khi gọi AI, và siết chặt kiểm tra SSRF đa IP khi tải tệp từ liên kết Google Drive.
- Bổ sung kiểm tra `Admin Token` cục bộ cho màn hình Cài đặt (`B-1`) và tách 3 pha khóa ghi SQLite khi đồng bộ dữ liệu đám mây (`B-3`) nhằm tránh giữ khóa kéo dài.
- Cô lập hoàn toàn bước kiểm thử khói nâng cấp vào thư mục tạm (không chạm dữ liệu thật trên máy người dùng) và chuẩn hóa bộ công cụ đóng gói Windows (`dist/bin`, `checksums.txt`, `--version`).

### Giới hạn đã biết
- Cột tùy chỉnh (trường thêm) hiện chỉ lưu và sử dụng cục bộ trên máy cài đặt; bản này chưa hỗ trợ đồng bộ nhiều máy hoặc đồng bộ cột tùy chỉnh lên Google Sheet.
- Quyền Quản trị (`Admin Token`) khi thêm cột hoặc sửa cấu hình cầu nối hiện chỉ kiểm tra cục bộ phía ứng dụng desktop, chưa kiểm tra lại phía Google Apps Script.
- Khóa API Gemini của các công cụ hiện vẫn được lưu tách biệt theo từng vị trí cấu hình cục bộ; việc gộp chung sẽ được thực hiện ở phiên bản sau.
- Chưa chạy thử nghiệm thực địa đối với tài liệu PDF bản scan (ảnh quét) và đường dẫn Google Drive công khai thật (`G-4`/`G-5` chưa chạy; Owner đã chấp nhận rủi ro ngày 2026-12-09).
- Tính năng "Thêm bản ghi bằng AI" chỉ mang tính gợi ý và chỉ lên Google Sheet khi người dùng kiểm tra, lưu và chủ động đồng bộ; công tắc bật/tắt AI trong Cài đặt là phương án dự phòng để vận hành thuần cục bộ khi cần.

## [Version 4.0.9] - 2026-12-07
- Bản nền hợp nhất 7 công cụ Phòng Đối ngoại ĐHBK trên kiến trúc Electron + Python Core Daemon (`127.0.0.1`), SQLite WAL, Windows DPAPI và sao lưu an toàn dữ liệu người dùng.
