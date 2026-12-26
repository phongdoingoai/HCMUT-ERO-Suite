# Lịch sử phiên bản HCMUT ERO Suite

## [Version 4.2.11] - 2026-12-26: Thêm giao diện sáng nền tổ ong cho trang chủ
- Trang chủ có thêm bảng màu "Sáng Tổ Ong": nền trắng ngà với lưới tổ ong ánh vàng, thẻ phân hệ màu trắng, chữ đậm.
- Chọn bằng nút ở góc trên trang chủ hoặc trong Cài đặt. Ứng dụng nhớ lựa chọn cho lần mở sau.
- Thanh trên, chân trang khi mở phân hệ, hộp Cài đặt và thông báo đổi màu theo. Hai bảng màu tối giữ nguyên; giao diện bên trong từng phân hệ vẫn chọn riêng trong Cài đặt.

## [Version 4.2.10] - 2026-12-26: CSDL EAO PRO đọc tệp chương trình, cho chọn nơi nhập dữ liệu
- `CSDL EAO PRO` đọc được tệp Word chương trình tiếp đoàn, lễ ký MoU: đối tác, ngày giờ, địa điểm, đại biểu hai bên và nội dung làm việc.
- Phân tích xong, khung "Chọn nơi nhập dữ liệu" cho chọn Tiếp đoàn, Ký kết MoU hoặc Doanh nghiệp Trong nước, chọn một hay nhiều nơi đều được. Mỗi nơi ghi rõ số ô đã điền và số ô bắt buộc còn thiếu; chỉ nơi được chọn mới lưu.
- Nhập từ Tiếp đoàn hoặc Ký kết MoU mà đối tác là doanh nghiệp trong nước thì có thêm lựa chọn Doanh nghiệp Trong nước. Nội dung hợp tác được điền vào nửa năm diễn ra sự kiện; nửa năm còn lại để trống cho người dùng nhập.
- Ô ghi "Tin cậy thấp" là phần mềm suy ra, cần xem lại trước khi lưu. Tệp PDF vẫn đọc như trước, nên có bản Word thì dùng bản Word.
- Thông báo màu cam không còn chiếm quá nhiều chỗ khi cửa sổ hẹp.

## [Version 4.2.9] - 2026-12-26: GPLDSync tìm lại được hồ sơ thẻ tạm trú để đối chiếu
- `GPLDSync` tìm mọi thư mục có cụm "thẻ tạm trú" trong kho visa, kể cả khi tên thư mục trên NAS thay đổi. Trước đây phần mềm chỉ tìm theo tên cũ nên bỏ sót các hồ sơ này.
- Hồ sơ của vợ, chồng, con không còn bị tính cho chuyên gia. Thư mục thiếu chữ trong tên chỉ được nhận khi tờ khai bên trong ghi đúng số hộ chiếu.
- Đọc được mã hồ sơ viết sau dấu gạch dưới. Hồ sơ nộp gần nhất đứng đầu, email và số điện thoại cũng lấy theo tờ khai đó.
- Không còn nhận nhầm dãy số ở phần hộ chiếu thành số điện thoại.
- Chỉ cần quét lại như bình thường. Ô đã có dữ liệu trên Google Sheet không bị ghi đè.

## [Version 4.2.8] - 2026-12-25: TRCSync nhận cả hồ sơ chưa nộp, không còn lẫn hồ sơ khi thêm thư mục mới
- `TRCSync` nhận hồ sơ theo người, không theo mã TT, vì mã này chỉ là số thứ tự. Trước đây thêm thư mục mới có thể làm một hồ sơ bị ghi đè lên dòng của người khác và biến mất khỏi danh sách. Kho đã bị lẫn sẽ tự tách lại ở lần quét đầu tiên.
- Hồ sơ đủ giấy tờ nhưng chưa nộp vẫn vào danh sách và Google Sheet, ghi "Chưa nộp" với 0 lượt nộp. Khi có mã DVC, thêm mã vào tên thư mục rồi quét và đồng bộ lại, phần mềm cập nhật đúng dòng cũ.
- Mã TT trong ứng dụng khớp với cột B trên Google Sheet.
- Ảnh chân dung và tệp đính kèm chỉ có ảnh không còn bị báo "Không đọc được tài liệu". Khi phải dùng Local (Fallback), thông báo ghi rõ lý do.
- Sau khi cập nhật, hãy quét lại một lần trước khi đồng bộ; lần đầu lâu hơn vì phải đọc lại hồ sơ. Ô đã có dữ liệu trên Google Sheet không bị ghi đè, nên giá trị cũ bị sai cần sửa tay.

## [Version 4.2.7] - 2026-12-25: TRCSync đọc hồ sơ chính xác hơn, chỉ cảnh báo khi có việc phải làm
- Nhóm "Lỗi OCR / Thiếu tin" của `TRCSync` đổi thành "Cần kiểm tra". Mỗi hồ sơ trong nhóm ghi rõ lý do, ví dụ thiếu hạn GPLĐ hoặc thẻ đề nghị vượt hạn hộ chiếu, kèm ngày xa nhất có thể đề nghị.
- Hạn hộ chiếu được so với thẻ đã cấp; chưa có thẻ thì so với ngày đề nghị, chưa đề nghị thì so với hạn GPLĐ. Hồ sơ đã được cấp thẻ đúng hạn và hồ sơ sinh viên không còn bị báo nhầm.
- Đọc được thời hạn trên bản quét GPLĐ mà trước đây bị bỏ sót. Hồ sơ có cả giấy cũ và giấy gia hạn thì lấy giấy còn hạn lâu nhất.
- Số hộ chiếu không còn bị cắt cụt hoặc lấy nhầm của người thân. Số trên ảnh hộ chiếu khác tờ khai thì phần mềm báo để đối chiếu, không tự thay.
- Nhận ra hồ sơ vợ, chồng, con đi theo chuyên gia (diện TT), ô đánh dấu trong tờ khai Word và công văn NA6 mới nhất.
- Thư mục hồ sơ 2026 mặc định trỏ đúng tên hiện có trên NAS.
- Sau khi cập nhật, hãy quét lại một lần; lần đầu lâu hơn vì phải đọc lại hồ sơ. Ô đã có dữ liệu trên Google Sheet không bị ghi đè, nên giá trị cũ bị sai cần sửa tay.

## [Version 4.2.6] - 2026-12-25: Tự cài bản mới, không cần thoát ứng dụng
- Bản mới tải xong sẽ tự cài khi cửa sổ đã thu xuống khay 2 phút, hoặc khi cửa sổ đang mở mà cả máy không ai dùng 30 phút. Cài xong ứng dụng tự mở lại, ở khay thì vẫn ở khay. Trước đây phải thoát hẳn mới cài, trong khi nút X mặc định chỉ thu ứng dụng xuống khay.
- Đang quét, đồng bộ hoặc còn mở biểu mẫu thì ứng dụng chờ xong mới cài. Nút "Cập nhật ngay" trong Cài đặt vẫn dùng được như trước.
- Riêng lần lên 4.2.6 vẫn theo cách cũ: chọn "Thoát hoàn toàn" ở biểu tượng dưới khay, bấm "Cập nhật ngay", hoặc khởi động lại máy rồi mở ứng dụng.

## [Version 4.2.5] - 2026-12-25: Máy cài mới tải dữ liệu từ Google Sheet
- Máy cài mới mở `CSDL EAO PRO` lên sẽ tự tải bản ghi từ Google Sheet; máy đang dùng giữ nguyên dữ liệu.
- `CSDL EAO PRO` không cho thêm bản ghi hay nhập Excel khi máy chưa tải Google Sheet lần nào, để tránh sai số thứ tự. Thanh trạng thái ghi "Chưa đồng bộ" cho tới lần tải đầu tiên.
- Máy cài mới cần nhập địa chỉ cầu nối Google Apps Script cùng với Token trong Cài đặt của `CSDL EAO PRO` để ghi ngược lên Sheet.
- `TRCSync` lấy các hồ sơ đã đối chiếu tay từ tệp `trc_verified_records.json` đặt cạnh thư mục hồ sơ trên NAS, hoặc từ dữ liệu sẵn có trên máy. Chưa có tệp thì các thư mục đó được quét như hồ sơ thường.

## [Version 4.2.4] - 2026-12-25: Hỏi đồng ý trước khi gửi dữ liệu hồ sơ tới Gemini
- `VisaSync`, `VisaExtendSync`, `GPLDSync` và `TRCSync` hỏi một lần trước lần quét đầu tiên có thể dùng Gemini, ghi rõ những gì được gửi. Chưa đồng ý thì phần mềm chỉ đọc trên máy; trường còn thiếu cần nhập tay.
- Mỗi tài khoản Windows trả lời một lần, dùng chung cho cả bốn phân hệ. Máy đang dùng AI cũng được hỏi sau khi cập nhật, và chỉ đọc trên máy cho tới khi có người đồng ý.
- Cài đặt ở trang chủ có mục mới để xem và đổi lựa chọn. Bấm "Ngừng gửi" thì lượt quét đang chạy cũng thôi gửi.
- Khi đồng ý sau này, `GPLDSync` và `TRCSync` đọc lại các hồ sơ trước đó chỉ đọc trên máy ở lần quét tới. `CSDL EAO PRO` giữ câu hỏi riêng như trước.

## [Version 4.2.3] - 2026-12-25: Giữ nguyên ô nhập tay, gửi ít dữ liệu hơn tới Gemini
- `GPLDSync` không còn làm mất ghi chú tay ở cột BC và `VisaExtendSync` không còn đổi tỉnh/thành ở cột V trong lần đồng bộ đầu tiên.
- Bốn phân hệ đồng bộ đọc hồ sơ trên máy trước, rồi chỉ gửi Gemini vùng ảnh quanh các trường còn thiếu và tối đa 600 ký tự ngữ cảnh, không gửi cả trang tài liệu. Bản scan quá mờ, máy không đọc được nhãn nào, thì cần nhập tay.
- `VisaSync` có thêm công tắc trong Cài đặt để tắt hỏi Gemini khi quét sâu.
- Phần mềm nhớ các ô đơn vị, học vị mà chuyên viên sửa tay và áp dụng lại cho đúng người đó. Họ tên, số hộ chiếu, ngày sinh và mã hồ sơ không bao giờ bị tự thay.
- Cảnh báo khi các mốc ngày không hợp lý, ví dụ giấy phép lao động dài hơn hạn hộ chiếu. Tệp scan đã đọc không phải nhận dạng lại, kể cả khi đổi tên hoặc chuyển thư mục.
- Mục "Cập nhật ứng dụng" trong Cài đặt cho biết tình trạng bản mới, có nút "Kiểm tra bản mới" và "Cập nhật ngay".
- `CSDL EAO PRO` giữ nội dung đang gõ khi dữ liệu nền được tải lại, và dừng kéo dữ liệu khi Google Sheet mất quyền xem thay vì ghi nhầm trang đăng nhập thành bản ghi.
- Khi đồng bộ hoặc thao tác không thành công, ứng dụng báo rõ phân hệ nào lỗi và vì sao.

## [Version 4.2.2] - 2026-12-24: Sửa TRCSync quét chậm, trông như bị treo
- `TRCSync` không còn đứng lâu ở 25% khi quét. Bảng đối chiếu GPLĐ chỉ dựng một lần mỗi lượt quét và chỉ đọc lại hồ sơ có thay đổi trên NAS, nên từ lần quét thứ hai nhanh hơn nhiều.
- Thanh tiến độ chạy theo từng tệp GPLĐ và từng hồ sơ, không lùi lại giữa chừng.
- Lần quét đầu tiên sau khi cập nhật vẫn mất vài phút vì phải đọc toàn bộ hồ sơ một lượt; các lần sau dùng lại kết quả đã đọc.

## [Version 4.2.1] - 2026-12-24: Tự cập nhật ngầm
- Ứng dụng tự tải bản mới từ GitHub Releases trong lúc làm việc và cài khi người dùng thoát hẳn; lần mở sau là bản mới. Nếu Windows tắt khi ứng dụng còn ở khay, bản mới được cài ở lần mở kế tiếp.
- Chỉ cài bản có chữ ký đúng và mới hơn bản đang dùng. Đổi bản bị lỗi thì tự trả lại bản cũ. Dữ liệu người dùng tại `%APPDATA%` giữ nguyên.
- Máy đang dùng 4.2.0 trở về trước cần cài tay bản này một lần. Bản portable không tự cập nhật; muốn tắt tính năng, đặt biến môi trường `SUITE_AUTO_UPDATE=0`.

## [Version 4.2.0] - 2026-12-24: Tái cấu trúc lõi đọc hồ sơ, kiểm chứng dữ liệu và đồng bộ Google Sheet
- Bổ sung lõi đọc tài liệu dùng chung `backend/core_ingestion/` cho PDF, PDF ký số, DOCX, DOC 97–2003 và ảnh; `CSDL EAO PRO` nay đọc được cả tệp `.doc`. Lượt nộp được phân biệt "chủ động hủy/rút" với "bị từ chối" theo nội dung văn bản, không suy từ việc có số công văn.
- Bổ sung lớp kiểm chứng `backend/validators/` chạy trên máy, không tốn lượt gọi AI: loại trích dẫn căn cứ pháp quy khỏi yêu cầu bổ sung, chặn văn xuôi và ký tự thừa lọt vào ô dữ liệu, chuẩn hóa tên Khoa/đơn vị. Chế độ `local` không gọi mạng. *(Đính chính 24/12/2026: đến hết 4.2.2, các chế độ có AI vẫn gửi cả trang hồ sơ tới Gemini, chưa giới hạn ở trường còn thiếu.)*
- Thay cơ chế ghi Sheet bằng `backend/sync_engine/` (đọc, so sánh, hợp nhất, ghi theo lô): đồng bộ lặp lại không sinh dòng trùng, không ghi đè ô chuyên viên đã nhập hay ô công thức, và tự dọn giá trị sai do bản cũ ghi. Số cột và số tab của các workbook giữ nguyên. *(Đính chính 24/12/2026: đến hết 4.2.2 còn hai ngoại lệ ở lần đồng bộ đầu tiên: ghi chú tay ở cột BC của `GPLDSync` và tỉnh/thành ở cột V của `VisaExtendSync` có thể bị thay.)*
- Liên thông một người có nhiều hộ chiếu trong cơ sở dữ liệu nội bộ; số hộ chiếu bên `TRCSync` không ghi ngược sang `GPLDSync`.
- `VisaExtendSync`: việc đồng bộ và nút "Sắp xếp theo ngày" không còn đảo thứ tự dòng trên Sheet, chỉ cập nhật lại mã `GH-xxx`.
- `CSDL EAO PRO`: khi mất phản hồi lúc thêm dòng, phần mềm kiểm tra lại Sheet trước khi gửi lại; bản ghi có thể chờ tối đa khoảng 6 phút.
- Sửa lỗi `Kiểm tra NA2` hiểu quốc tịch "Nga" thành Nigeria. `Kiểm tra NA2` và `Đối chiếu NA2` nhận thêm tên gọi các nước từ từ điển chung `countries_ports.json`, nên hai cách viết của cùng một nước không còn bị báo sai lệch.
- Quy trình đóng gói dừng lại khi thiếu gói lõi, thiếu từ điển hoặc hai bản từ điển khác nhau. Giao diện và dữ liệu người dùng tại `%APPDATA%` giữ nguyên vị trí.

## [Version 4.1.15] - 2026-12-23: Nâng cấp Đồng bộ Hệ sinh thái VisaSync, GPLDSync, TRCSync và Giao diện 3 tầng Strict CSP
- Nâng cấp hạ tầng dùng chung `suite_core`: bổ sung hồ sơ bảo mật `strict_child` (`style-src 'self'`) riêng cho các phân hệ đã chuẩn hóa mà vẫn bảo toàn `core` cho `ERO`, `VisaSync` và `VisaExtendSync`; tách CSS thanh công cụ nhanh ra tệp ngoài `/_suite_quickbar.css`, tắt thanh nổi `#suite-floating-quickbar` trên `trcsync`/`gpldsync` đồng bộ với `visasync`/`visaextend`, khử trùng lặp thông báo toast góc trên phải (`4A`, tối đa `1` toast), đồng thời chuẩn hóa cổng trích xuất **Dual-Engine** (`online_ai | local | hybrid`) tái sử dụng khóa Gemini DPAPI với cơ chế hạ tầng mượt mà `Local (Fallback)`.
- Gia cố chống ảo giác và dọn dẹp 2 pha cho `VisaSync`: bổ sung cổng kiểm soát vai trò tài liệu (Document-Role Provenance Gate) và bộ lọc loại trừ trích dẫn văn bản quy phạm pháp luật trước khi nhận diện yêu cầu bổ sung/từ chối; chuẩn hóa thứ tự ưu tiên trạng thái `CANCELLED < SUBMITTED < APPROVED`; đồng thời bổ sung công cụ dọn dẹp 2 pha cho `Cột P` (`#cleanup-modal`) với bản xem trước dry-run, sao lưu bắt buộc đồng thời `SQLite WAL` (`PRAGMA quick_check=ok`) + bản sao Sheet/XLSX trước khi chạy và dọn nguyên tử trên 3 bảng SQLite mà vẫn giữ nguyên ghi chú thủ công và công văn thực từ cơ quan quản lý.
- Nâng cấp toàn diện `GPLDSync`: giới hạn chặt vùng bóc tách `Mẫu 03` theo Mục I (ngăn tràn văn bản Mục II vào các trường mã hóa), quét `100%` toàn văn bản bao gồm khối `Nơi nhận:` cuối trang, chuẩn hóa danh sách 8 trình độ hợp lệ và cảnh báo `Lỗi OCR / Thiếu tin`, sửa thứ tự ưu tiên `_OUTCOME_RANK` (`CANCELLED < SUBMITTED < SUPPLEMENT/REJECTED < APPROVED < HANDED_OVER`), tách `STAGE_CANCELLED`, bổ sung cảnh báo hạn hộ chiếu `< 0` và `< 30` ngày, áp dụng vị từ tự sửa lỗi tất định (Deterministic Repair Predicate), tích hợp Dual-Engine (`online_ai | local | hybrid`, `Quét nhanh` / `Quét sâu` / quét sâu từng dòng) và tái thiết kế giao diện toàn chiều rộng 3 tầng không sidebar đạt chuẩn `style-src 'self'` (`0` hộp thoại `alert()`, `0` inline `style=`, `3` tab tác nghiệp, `⚙️` góc phải trên, `7` thẻ lọc trạng thái, cột tóm tắt 5 thẻ lượt nộp).
- Nâng cấp toàn diện `TRCSync`: quét đệ quy có kiểm soát giới hạn độ sâu/tệp và chống thoát thư mục UNC/cục bộ, tự phóng đại và chia dải ảnh hẹp bằng Pillow cho RapidOCR, chặn nhận nhầm số công văn `/QLXNC`/`/PA08`/`/A08` vào số hộ chiếu; tích hợp liên thông chỉ đọc (`?mode=ro`) sang `GPLDSync` SQLite và thư mục NAS đối chiếu; bảo toàn tuyệt đối các hồ sơ chuẩn `TT-001..TT-007` cùng thứ tự ưu tiên `CANCELLED < PENDING < ADVERSE < APPROVED`, cảnh báo hạn hộ chiếu `< 0` / `< 30` ngày và vị từ sửa lỗi tất định trên SQLite & `.xlsx`; tích hợp Dual-Engine (`online_ai | local | hybrid`, `Quét nhanh` / `Quét sâu` / quét sâu từng hồ sơ / tải lại `.xlsx`) và tái thiết kế giao diện toàn chiều rộng 3 tầng không sidebar đạt chuẩn `style-src 'self'` (`2` tab tác nghiệp, `⚙️` góc phải trên, `7` thẻ lọc trạng thái, giữ nguyên `#person-modal` xem ảnh 2 cánh và `remediation_action`).
- Bảo toàn tuyệt đối `100%` phân hệ `VisaExtendSync` (`0` thay đổi mã nguồn và giao diện) cùng toàn bộ dữ liệu người dùng tại `%APPDATA%`.

## [Version 4.1.14] - 2026-12-22: Khắc phục lỗi khởi động net::ERR_CONNECTION_RESET và gia cố Core Daemon HTTP Loopback
- Tách toàn bộ RPC loopback nội bộ `127.0.0.1` ra khỏi `NetworkService` của Chromium bằng tầng vận chuyển trực tiếp `node:http` + giải mã `gzip`/`deflate` (`fetchViaNodeHttp()` với `agent: false`, `Content-Length` tường minh và timeout mặc định `20000ms` trong `src/main/daemon-manager.js`, bật `preferNodeHttp: true` từ `src/main/index.js` và giữ mặc định `false` để tương thích bộ kiểm thử mock), áp dụng thống nhất cho cả `coreFetchJson()` lẫn `stopDaemon()`.
- Bổ sung cơ chế retry/backoff có giới hạn `[60, 150, 300]` ms (`isTransientLoopbackError()`) cho các lỗi kết nối loopback nhất thời (`net::ERR_CONNECTION_RESET`, `ECONNRESET`, `ECONNREFUSED`, `ERR_EMPTY_RESPONSE`) trên yêu cầu idempotent `GET`/`HEAD` hoặc `allowTransientRetry: true` (tôn trọng `retry: false`, không retry lỗi HTTP `4xx`/`5xx` hoặc yêu cầu ghi `POST`/`PUT`/`DELETE`, kèm 1 lượt dự phòng cross-transport loopback khi `preferNodeHttp: true`).
- Triển khai hạ cấp không gây lỗi nghiêm trọng (non-fatal startup degradation) trong `bootstrapSnapshots()` và `bootstrapMain()`: dự phòng nạp từng phân hệ qua `refreshModuleSnapshot()`, giữ giao diện chính vận hành bình thường kèm thông báo toast cảnh báo và `1` lượt thử lại nền sau `1500ms` (dọn sạch ở `before-quit`) khi tiến trình `core_daemon` vẫn sống; chỉ kích hoạt hộp thoại lỗi và thoát (`showErrorBox` + `app.exit(1)`) kèm bộ đệm vòng `coreStderrTail` (`<= 20` dòng / `<= 4000` ký tự, che giấu token/PII qua `sanitizeDiagnosticText()`) khi `core_daemon` dừng bất thường hoặc trong chế độ `--smoke-test`.
- Gia cố máy chủ HTTP phía backend trong `backend/core_daemon.py`: nâng `_CoreHTTPServer` (`request_queue_size = 64`, giữ `allow_reuse_address = False`, `daemon_threads = True`, bật `SO_EXCLUSIVEADDRUSE` trên Windows và ghi nhận lỗi socket sạch sẽ qua `_LOG` trong `handle_error()`), đồng thời bọc các handler `OPTIONS`/`GET`/`POST`/`PUT`/`DELETE` bằng `CoreDaemonHttpHandler._run_guarded()` + theo dõi `_response_headers_sent` sau `_authorize()` để xử lý ngắt kết nối socket và trả JSON `HTTP 500` chuẩn tắc (`{"ok": false, "error": "Core daemon internal error: <ExcClass>"}`, `Connection: close`) + `_LOG.exception(...)`, bảo toàn nguyên vẹn xác thực `X-Suite-Token` / `/t/<token>/`, Strict CSP (`0` vi phạm) và không thay đổi logic nghiệp vụ các phân hệ.

## [Version 4.1.13] - 2026-12-19
- Triển khai cơ chế **Khử trùng lặp 1 tệp – 1 bản ghi từ chối (1-File-1-Record Rejection Dedup)** trong `VisaExtendSync`: hợp nhất theo khóa tệp chuẩn tắc để chấm dứt tình trạng một tệp từ chối bị tách thành nhiều lượt nộp/từ chối ảo và chống nhân bản do tiền tố `90` ký tự bị cắt ngắn tại cột `AT` Google Sheet; đồng thời bổ sung bộ lọc chặn ảnh chân dung 4x6 (`ROLE_PHOTO_4X6`, `0` OCR/AI kể cả khi quét sâu), bình luận ngoài tài liệu của AI, chứng nhận bổ trợ ngoài DVC và khóa biên regex `(?<![A-Z0-9])` ngăn nhận nhầm từ chối giả và mảnh rác `"08/A08"`.
- Bổ sung bộ khóa chống rò rỉ thời hạn gia hạn (`R0/D1..D5/V1`) trong `cross_verifier.py`: ngăn tuyệt đối tệp gộp `ROLE_BUNDLE`, trang nhân thân hộ chiếu `P<`, ngày sinh (`DOB`), ngày hết hạn hộ chiếu hoặc số hộ chiếu lọt vào thời hạn thị thực gia hạn mới.
- Siết chặt **Quy tắc bàn giao theo hộ chiếu dán visa mới (Strict New-Visa-Passport Handover Rule)**: chỉ tự động hoàn tất xanh `"Đã bàn giao hộ chiếu và visa dán mới cấp"` (cột `AQ = "Đã trả hộ chiếu"`) khi thư mục hồ sơ `>= 2026` có tệp hộ chiếu/visa dán mới được xác thực (`H1`/`H2`), trong khi các tệp chứng từ thanh toán PDF vẫn giữ nguyên chi phí `0` OCR/AI và xem trực tiếp qua File Inspector/Lightbox nhưng không còn tự kích hoạt hoàn tất bàn giao.
- Bổ sung nút **Check tay bàn giao (Manual Handover Check Toggle)** tại Cột 8 (`.row-actions`) và hộp thoại chi tiết `#person-modal` kèm di trú SQLite cộng thêm bất biến lặp (`handover_manual`), bền vững qua quét nhanh/quét sâu và khởi động lại, bật/tắt xanh tức thì khôi phục nguyên vẹn trạng thái gốc, tự nâng cấp sang bàn giao theo tệp khi bổ sung ảnh hộ chiếu dán visa mới, ẩn/khóa tuyệt đối trên hồ sơ cũ `< 2026` và hồ sơ đã có minh chứng tệp thật, đồng bộ 2 chiều Google Sheet 46 cột (`AQ`/`AT`), tự chữa lành cache/Sheet cũ `v4.1.11/v4.1.12`, đạt chuẩn Strict CSP (`0` vi phạm) và giữ nguyên tuyệt đối phân hệ `VisaSync` (`0` dòng thay đổi).

## [Version 4.1.12] - 2026-12-18
- Bổ sung tính năng tự động hoàn tất bàn giao theo chứng từ thanh toán (**Payment/Receipt Handover Auto-Completion**) trong `VisaExtendSync`: khi quét hồ sơ năm `>= 2026` có tệp `.pdf` khớp mẫu `"Hóa đơn thanh toán lệ phí"` hoặc `"TRƯỜNG ĐẠI HỌC BÁCH KHOA TP.HCM Mail - Payment Confirmation..."` (chuẩn hóa Unicode NFC/NFD, bỏ dấu và dấu câu, khóa chặt phần mở rộng `.pdf`), hệ thống tự động đánh dấu hoàn tất xanh mức ưu tiên Priority-0 (`"Đã bàn giao hộ chiếu và visa dán mới cấp"`), không tốn lượt OCR/AI (`should_extract_file() == False`) và hỗ trợ xem trước trực tiếp không cần AI qua File Inspector & Lightbox.
- Bảo toàn 100% dữ liệu trích xuất từ NA5, Hộ chiếu, thời hạn gia hạn (`RENEWAL_DOC` / `NA5_DEFAULT`), `conflict_fields`, `failed_files` và toàn bộ lịch sử lượt từ chối trước đó, đồng thời giữ nguyên nhánh tắt xanh `< 2026` (`INV-2`) không thay đổi.
- Bổ sung di trú SQLite cộng thêm bất biến lặp (`handover_completed`, `handover_evidence_path`) trong `archive_manager.py`, đồng bộ chuẩn tắc lên Google Sheet với cột `AQ` khớp Data Validation `"Đã trả hộ chiếu"` và tiền tố cột `AT` không lặp ghi chú.
- Nâng cấp giao diện Light/Dark Liquid Glass thuần CSS đạt chuẩn Strict CSP (`0` vi phạm) gồm dòng xanh `.tr-handover-completed`, huy hiệu `.st-handover` (`"Đã bàn giao hộ chiếu và visa dán mới cấp"`), thẻ tệp `.file-link-chip.is-handover` và bộ lọc `#filter-evidence="handover"`, bảo toàn tuyệt đối phân hệ `VisaSync` (`0` dòng thay đổi).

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
