# Lịch sử phiên bản HCMUT ERO Suite

## [Version 4.1.11] - 2026-12-18
- Tối ưu hóa và chuẩn hóa quy trình quét hồ sơ `VisaExtendSync` theo chuẩn Mode 1B: áp dụng nhánh tắt xanh cho toàn bộ hồ sơ năm `< 2026` (`Đã hoàn thiện (<2026)` / `0` OCR / `0` gọi AI) và chuẩn hóa luồng xử lý 5 bước cho hồ sơ `>= 2026` gồm bóc tách NA5 DOCX/PDF (cả header/footer cùng đủ 4 bố cục ô chọn checkbox tiếng Việt), đối chiếu hộ chiếu MRZ, nhận diện tem/hộ chiếu gia hạn Mẫu #1 (ICAO MRV-A `V<VNM`, vô hiệu hóa lọc dấu đỏ trên tem/bảng DVC, khóa bảo vệ 2 lớp chống nhận nhầm tờ khai NA5 và kiểm tra **Old-vs-New Guard** `valid_until > stay_until`), phân cụm 5 cột theo tọa độ X cho ảnh bảng từ chối DVC Mẫu #2 kèm khử trùng lặp 2 tầng (SHA-256/dHash và ngữ nghĩa/ngày nộp) và Bước 5 tái kiểm duyệt gia hạn bảo toàn 100% lịch sử các lượt bị từ chối/nộp lại trước đó.
- Bổ sung nhánh mặc định **Đã được giải quyết theo NA5 (`NA5_DEFAULT`)** có khóa an toàn `len(failed_files) == 0` (chống xanh giả khi có tệp lỗi đọc/OCR, tự chuyển sang `Cần hậu kiểm` khi thiếu dữ liệu và cho phép nâng cấp trạng thái linh hoạt khi xuất hiện chứng từ mới).
- Thống nhất lược đồ kết quả giữa chế độ **AI trực tuyến** và **Local cục bộ** kèm nút chuyển chế độ nhanh trên thanh điều khiển, huy hiệu nguồn trích xuất (`AI` / `Local`) và tách bạch thứ tự sắp xếp chuẩn tắc: giao diện hiển thị mới nhất trước (DESC, gom nhóm hồ sơ `< 2026` xanh xuống cuối bảng) trong khi ghi Google Sheet giữ chặt thứ tự tăng dần (ASC) và bảo toàn Data Validation trên đủ `46` cột `A→AT`.
- Tự động đặt lại vị trí cuộn đầu hộp thoại (`scrollTop = 0`) khi mở các modal chi tiết trong `VisaExtendSync` theo chuẩn Strict CSP (`0` inline `style=`), đồng thời bảo toàn tuyệt đối phân hệ `VisaSync` (`0` dòng thay đổi).

## [Version 4.1.10] - 2026-12-17
- Nâng cấp `VisaExtendSync` lên kiến trúc **Direct-NAS SSOT**: loại bỏ hoàn toàn cơ chế sao chép kho lưu trữ cục bộ (`metadata.json`, `dossier_override.json`, `_upload_archive_to_drive` và mọi nhánh fallback `"Kho lưu trữ"`), đọc/xem trước tệp hồ sơ trực tiếp từ NAS/thư mục gốc kèm hỗ trợ đường dẫn dài Windows và cơ chế cảnh báo tức thì **Fail-Loud** (`SourceAccessError` phân loại `permission_denied`/`disconnected`/`not_found`/`invalid_path`).
- Triển khai động cơ **Quét đệ quy sâu (Deep Recursive Scan)** với hai chế độ tách bạch **Quét nhanh (Fast Scan)** theo chữ ký tệp và **Quét lại sâu (Deep Re-scan)** xử lý tiền kỳ CLAHE, xoay 4 hướng `0/90/180/270°` cùng dự phòng Gemini Vision OCR khi văn bản gốc mờ/nghiêng.
- Chuẩn hóa hệ thống **Lượt nộp hợp nhất không thất thoát (Unified Zero-Loss Submission Attempts)** với `4` chỉ số (`nộp`, `từ chối/trả`, `bổ sung`, `duyệt`), bảo toàn định dạng mã DVC `4` đoạn `.000` (`canonical_dvc_key` / `prefer_richer_dvc_code`), nhận diện đầy đủ kết quả `"Đã duyệt & trả kết quả gia hạn"` có bộ lọc phủ định, giữ nguyên `Cột S` (số lần gia hạn tích lũy) khi ngoại tuyến và bảo toàn tương thích `46` cột `A→AT` trên Google Sheet.
- Kế thừa giao diện **Zero-Sidebar Full-Width Liquid Glass** chuẩn `VisaSync` (`>EX<`, đạt chuẩn Strict CSP `0` inline `style=` / `0` CDN ngoài), hiển thị trường trích xuất dạng chuỗi sạch trong `#pm-file-inspector`, hỗ trợ phím `Esc` 3 tầng (`#media-lightbox` → `#pm-file-inspector` → `#person-modal`) và ẩn thanh nổi `#suite-floating-quickbar` đồng bộ với `VisaSync`.

## [Version 4.1.9] - 2026-12-17
- Hợp nhất và khử trùng lặp lượt nộp cùng mã `G01` trong `VisaSync` qua nguồn chuẩn duy nhất `merge_attempt_lists` (`sheet_writer.py`), gom nhóm theo danh tính `("G01", g01_code)` thay cho cặp `(g01_code, dvc_status)` và tiến hóa trạng thái đơn điệu (`DRAFT_UNSUBMITTED` -> `DVC_SUBMITTED` -> `DVC_REJECTED`/`DVC_SUPPLEMENT`/`DVC_RESUBMIT`/`CANCELLED` -> `QLXNC_APPROVED`): một hồ sơ nộp 1 mã `G01` xuyên qua nhiều thư mục (`toKhaiKySo` + công văn `QLXNC`) nay hiển thị đúng `1` lượt nộp, giữ trọn `evidence_files` và mốc thời gian `updated_at`, đồng thời bảo toàn nguyên vẹn toàn bộ các hồ sơ nộp lại nhiều mã `G01` thật (`>= 2` lượt).
- Loại bỏ bản ghi nháp `DRAFT_UNSUBMITTED` rỗng mã `G01` khỏi `attempts[]` khi đã có lượt nộp thật hoặc khi còn ở trạng thái chưa nộp (`attempt_count = 0`), sửa cả 3 điểm hợp nhất trong `sync.py` (`_collect_existing_row_update`, `run_sync`, `commit_people`) và `_parse_dossier` để không làm rơi tín hiệu nâng cấp cột `P` trên Google Sheet (`L1 -> L2`, `needs_sheet_status_sync=True`) hay chứng từ `dvc_evidence`.
- Bổ sung cơ chế tự chữa lành khi đọc (`self-heal on read`, `0` thay đổi DDL SQLite trong `archive_store.py`) cho `Memory` (`memory.py`) và `sheet_cache_snapshots` qua `_hydrate_sheet_rows_codes` / `_enrich_sheet_rows_from_memory` (`app.py`, kế thừa tự động sang `pywebview_adapter.py`), kết hợp phòng vệ độc lập trong `formatAttemptSummaryBadge(item)`, `openPersonModal` và `renderYearlyHistoryBox` (`ui/app.js`).

## [Version 4.1.8] - 2026-12-17
- Thiết kế lại giao diện `VisaSync` theo bố cục **Demo 2 Full-Width** thuần CSS đạt chuẩn Strict CSP (`0` inline style, `0` Tailwind CDN), vô hiệu hóa `#suite-floating-quickbar` riêng cho `visasync` trong `pywebview_adapter.py`, bổ sung phân trang `10/20/50/Tất cả`, dải kiểm tra nhanh `#quick-inspect-strip`, xem/mở tệp hồ sơ tại chỗ (`#pm-file-inspector`), lịch sử nhiều lượt nộp và lịch sử bảo lãnh theo năm (phân biệt người trùng tên) trong `#person-modal`.
- Nâng cấp toàn diện động cơ quét/OCR & đồng bộ Google Sheet của `VisaSync`: quét đệ quy thư mục lồng nhau trên máy/NAS và Google Drive không bỏ sót hồ sơ hay tệp ảnh hộ chiếu/chưa nhận diện (`attach_subs`/`branch_subs`, chữ ký nội dung `file_signature`), gỡ trần OCR 4 trang khi quét sâu (`deep_rescan_rows`, tối đa `16` trang, xoay `0/90/180/270°` kết hợp RapidOCR/MRZ ngoại tuyến và Gemini tùy chọn), mở khóa chuyển trạng thái DVC `L1 -> L2` (`Đang giải quyết` -> `Đã duyệt QLXNC` với `needs_sheet_status_sync`), và áp dụng quy tắc **Cách 1** bù ô trống `C..O` không ghi đè dữ liệu sẵn có trên Sheet/XLSX.
- Chuẩn hóa vỏ thanh điều hướng con `#child-view-chrome` với bộ Monogram nhận diện 7 phân hệ (`KT`, `ĐC`, `V`, `EX`, `TRC`, `GPLĐ`, `EAO`), ẩn nhãn phiên bản dư thừa trong các công cụ con (chỉ giữ `APP_VERSION` tại Trang chủ Launcher), và đồng bộ thanh chân trang dùng chung `#child-view-footer` (`28px`) trên toàn bộ 7 phân hệ.

## [Version 4.1.7] - 2026-12-16
- Tái thiết kế giao diện Màn hình 0 (Trang chủ Launcher) theo chuẩn **Hero Stage Glass (`4 + 3`)** đồng bộ thẩm mỹ với hệ sinh thái Phòng Đối ngoại (`EAO-Nameplate-Studio`): bố cục tinh giản gồm 2 hàng cân giữa (`4` thẻ trên + `3` thẻ dưới), tiêu đề `CHỌN KHÔNG GIAN LÀM VIỆC`, chân trang cố định `Vu Duc The - IAG Partnership Coordinator - EAO - HCMUT`, và các pill nổi gọn trên topbar.
- Thiết kế và raster hóa bộ **7 icon 3D isometric nền trong suốt (`1A`, `256×256` RGBA, `corner alpha === 0`)** cho toàn bộ 7 thẻ phân hệ (`kiemtrana2`, `doichieuna2`, `visasync`, `visaextend`, `trcsync`, `gpldsync`, `eao`) qua Chromium offscreen trong `scripts/generate_eao_icons.py`, giữ nguyên hoàn toàn bộ icon cửa sổ/Taskbar/Desktop của `v4.1.6`.
- Bổ sung 2 bảng màu sân khấu **Xanh Công Nghệ EAO** (`tech-blue`) & **Trầm Ấm Hội Trường** (`warm-auditorium`) thông qua thuộc tính `launcherPalette` tách bạch hoàn toàn với `theme` của 7 công cụ con bên trong, đồng bộ thanh Chrome `46px` (`A1`) và Modal Cài đặt mà vẫn bảo toàn 100% **Strict View Isolation** (`moduleViews.size <= 1`), `C1 Layered Esc`, `Busy/Dirty Guard`, Strict CSP (`0` inline `style=`) và dữ liệu `%APPDATA%\HCMUT ERO Suite`.

## [Version 4.1.6] - 2026-12-16
- Chuẩn hóa nhận diện thương hiệu D1 (`HCMUT EAO Suite`, `Phòng Đối ngoại • HCMUT`) qua nguồn chân lý `src/shared/module-registry.json`, bổ sung bộ biểu tượng EAO 7 độ phân giải (`16..256px` ICO/PNG) cùng vá tài nguyên PE (`RT_ICON`/`RT_GROUP_ICON`) cho `.exe`, xoay `SUITE_AUMID` sang `vn.edu.hcmut.eaosuite` kèm làm mới bộ đệm biểu tượng Windows Shell (`SHChangeNotify`, `ie4uinit.exe -show`), đồng thời bảo toàn nguyên vẹn `%APPDATA%\HCMUT ERO Suite`, tệp thực thi `HCMUT-ERO-Suite.exe` và các bất biến D1.
- Triển khai vỏ Electron tối giản theo mô hình `M0-B` / `A1`: trang chủ Launcher Hub tinh gọn `7` phân hệ cùng thanh chrome `46px` với nút `← Trang chủ EAO Suite` một mũi tên rõ nét ở độ rộng `>=1080px`, thực thi cô lập nghiêm ngặt tối đa `1` phân hệ con (`Strict Single-View Isolation <= 1`), phím `Esc` đa tầng (`C1`) và cổng bảo vệ đóng khi đang bận/dữ liệu chưa lưu (`Busy/Dirty Close Guard`).
- Áp dụng chuẩn hóa D1 và giao thức vòng đời `SuiteChildLifecycle` (`__suiteHandleEscape`, `__suiteGetCloseGuard`, ẩn nút vỏ trùng lặp) đồng bộ trên cả `7` phân hệ con (`kiemtrana2`, `doichieuna2`, `visasync`, `visaextend`, `trcsync`, `gpldsync`, `ero`), đồng thời khắc phục lỗi tương phản trạng thái `:hover` trên các nút chức năng của `kiemtrana2` và `ero`.

## [Version 4.1.5] - 2026-12-15
- Tách bạch `cloud_version_hash` khỏi `version_hash` cục bộ trong `CSDL ERO` và truyền chính xác `expectedVersion` khi đẩy cập nhật/xóa (`update`/`delete`) qua Google Apps Script Bridge, đồng bộ đối soát `versionHash` sau khi đẩy và tự động bù dữ liệu nền cho cơ sở dữ liệu cũ (`_resolve_legacy_cloud_version_hash`, `ensure_sync_schema`) theo cơ chế bất biến lặp.
- Khắc phục xung đột giả và khử trùng lặp bản ghi `sync_conflicts` ở trạng thái `PENDING` trong quá trình kéo đồng bộ (`sync_pull_from_cloud`), đồng thời cập nhật vị trí `row_number` khi dòng trên Google Sheet dịch chuyển mà vẫn giữ nguyên hàng đợi thay đổi cục bộ (`pending_update`/`pending_delete`).
- Sửa lỗi phân tầng tiêu đề dính nhiều dòng `.sticky-actions-col` (`z-index`, bảng màu mờ đục thống nhất Sáng/Tối trên cả 5 mảng `CSDL ERO`), mở rộng vùng bấm trực tiếp ổn định (`>= 36x36px`, không dịch chuyển khi rê chuột) cho các nút thao tác và tự động đóng ngăn biểu mẫu nếu xóa đúng bản ghi đang mở sửa.

## [Version 4.1.4] - 2026-12-14
- Nâng cấp khả năng chẩn đoán lỗi kết nối Google Apps Script Bridge trong phân hệ `CSDL ERO`: chuyển đổi các phản hồi lỗi HTTP (`401`/`403`/`404`/`5xx`), trang HTML và chuyển hướng đăng nhập Google khi kiểm tra cầu nối hoặc đồng bộ thành thông báo tiếng Việt dễ hiểu kèm hướng dẫn khắc phục (`Execute as: Me`, `Who has access: Anyone`, `Cài đặt`) và tự động che giấu token/khóa bí mật.
- Hiển thị chi tiết nguyên nhân lỗi đã khử trùng lặp trên thông báo toast màu đỏ (`9s`, tự động xuống dòng gọn gàng) khi thao tác `Đẩy thay đổi` gặp sự cố, đồng thời ghi nhận đầy đủ lịch sử `CLOUD_PUSH` vào `audit_logs` cho cả các lượt đẩy thất bại hoàn toàn hoặc thất bại một phần.
- Triển khai ghi nhật ký xoay vòng giới hạn dung lượng cho `core_daemon.log` (`5 MiB` × tối đa `5` tệp, trần `25 MiB`) theo chuẩn thời gian UTC ISO-8601, tự động che giấu thông tin nhạy cảm và giải phóng file handle sạch sẽ khi tắt ứng dụng.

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
