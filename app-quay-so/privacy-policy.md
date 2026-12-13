# Chính sách quyền riêng tư của Quay Số

Cập nhật lần cuối ngày 13/12/2026

Chính sách này áp dụng cho Quay Số trên Android (com.vibecode.quayso) do Hoàng Thiện phát triển.

## 1. Dữ liệu sự kiện trên thiết bị

Bạn có thể dùng Quay Số mà không cần tạo tài khoản. Để bạn tiếp tục sự kiện khi mở lại ứng dụng, Quay Số lưu các thông tin sau trong vùng lưu trữ riêng trên thiết bị.

- **Danh sách dự thưởng** gồm mã số và tên người tham gia nếu bạn nhập tên. Bạn có thể tự nhập, tạo mã ngẫu nhiên hoặc chọn tệp Excel để nhập danh sách.
- **Thông tin sự kiện** gồm tên, mã sự kiện, dải số, các số loại trừ và tùy chọn quay. Với mỗi giải thưởng, bạn có thể lưu tên giải, phần thưởng, số lượng, giá trị, ghi chú và bản sao ảnh đã chọn.
- **Lịch sử quay** ghi lại mã trúng, tên người trúng nếu có, thời gian, chế độ quay, giải thưởng và trạng thái trao giải. Ứng dụng dùng lịch sử để thống kê và tránh chọn lại mã đã trúng khi bạn bật tùy chọn này.

Quay Số xử lý các dữ liệu trên ngay trên thiết bị. Ứng dụng không tự tải dữ liệu sự kiện lên máy chủ của nhà phát triển và không đưa những nội dung này vào yêu cầu quảng cáo.

## 2. Khi công bố kết quả

Người xem màn hình có thể thấy mã trúng và tên người trúng. Nếu tổ chức sự kiện cho người khác, hãy thông báo trước cho người tham gia về cách sử dụng dữ liệu của họ. Nên dùng mã dự thưởng riêng để tránh công khai số điện thoại.

Tắt **Hiển thị thông tin người trúng** để ẩn tên khi công bố. Mã trúng vẫn hiện và tên có thể vẫn nằm trong lịch sử, tệp Excel hoặc bản sao lưu. Khi bạn chọn sao chép kết quả, ứng dụng đặt mã trúng vào bộ nhớ tạm của thiết bị.

## 3. Tệp Excel, ảnh và bản sao lưu

Bạn chọn tệp cần đọc và nơi lưu tệp qua hộp thoại của hệ thống. Nếu bạn chọn dịch vụ đám mây, nhà cung cấp dịch vụ đó xử lý tệp theo chính sách riêng.

- **Xuất Excel** tạo một bản sao danh sách dự thưởng hoặc lịch sử quay, có thể bao gồm tên và mã số.
- **Sao lưu cấu hình** tạo tệp JSON chứa cả danh sách dự thưởng, lịch sử, thông tin sự kiện, giải thưởng, ảnh đính kèm và cài đặt. Khi bạn xác nhận khôi phục, nội dung tệp sẽ thay thế dữ liệu hiện tại trong ứng dụng.

**Ứng dụng không mã hóa hay đặt mật khẩu cho tệp Excel và JSON xuất ra.** Hãy lưu tệp ở nơi có kiểm soát truy cập, chỉ chia sẻ với người được phép và chỉ khôi phục từ nguồn bạn tin cậy.

Tùy vào thiết bị và cài đặt của bạn, Android cũng có thể [tự động sao lưu hoặc khôi phục dữ liệu ứng dụng](https://developer.android.com/identity/data/autobackup?hl=vi) khi cài đặt lại hoặc chuyển sang thiết bị khác.

## 4. Quảng cáo và Google AdMob

Quay Số sử dụng Google AdMob để hiển thị quảng cáo biểu ngữ. Qua kết nối Internet, Google Mobile Ads SDK có thể tự động thu thập và chia sẻ các loại dữ liệu dưới đây với Google và các đối tác quảng cáo. Dữ liệu này phục vụ việc phân phối và đo lường quảng cáo, phân tích hiệu suất và ngăn chặn gian lận.

- Địa chỉ IP, từ đó có thể ước tính khu vực địa lý của thiết bị. Quay Số không yêu cầu quyền truy cập vị trí GPS.
- Thông tin tương tác như lượt mở ứng dụng, lượt nhấn và lượt xem quảng cáo.
- Dữ liệu chẩn đoán như nhật ký sự cố, thời gian khởi động và tình trạng ứng dụng không phản hồi.
- Mã nhận dạng thiết bị hoặc tài khoản khi có, gồm mã quảng cáo Android và mã nhóm ứng dụng (App Set ID).

Google sử dụng giao thức TLS để mã hóa dữ liệu do SDK gửi đi. Dữ liệu được xử lý có thể thay đổi tùy theo thiết bị và lựa chọn về quảng cáo của bạn. Bạn có thể quản lý mã quảng cáo trong cài đặt Android và điều chỉnh tùy chọn tại [Trung tâm quảng cáo của tôi](https://myadcenter.google.com/).

Xem [thông tin Google công bố về SDK quảng cáo](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=vi) và [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy?hl=vi) để biết cách Google sử dụng, lưu giữ và xóa dữ liệu.

## 5. Thời gian lưu giữ và cách xóa dữ liệu

Ứng dụng không tự xóa dữ liệu sự kiện theo thời hạn cố định. Dữ liệu được giữ trên thiết bị cho đến khi bạn xóa, thay thế hoặc xóa bộ nhớ ứng dụng.

- Trong **Danh sách số dự thưởng**, bạn có thể xóa từng người hoặc chọn **Xóa tất cả**. Thao tác này không xóa các kết quả đã ghi vào lịch sử.
- Trong **Thống kê**, bạn có thể xóa từng kết quả. Để xóa cả lịch sử, vào **Cài đặt → Dữ liệu & sao lưu → Xóa toàn bộ lịch sử các vòng**.
- Để xóa toàn bộ dữ liệu cục bộ, kể cả bản sao ảnh hoặc dữ liệu cũ còn lưu, hãy xóa bộ nhớ của Quay Số trong cài đặt ứng dụng của Android hoặc gỡ cài đặt ứng dụng.
- Ảnh gốc, tệp đã xuất và bản sao lưu bên ngoài ứng dụng cần được xóa riêng ở nơi đã lưu. Hãy kiểm tra cả cài đặt sao lưu của thiết bị nếu bạn không muốn dữ liệu được khôi phục.

Nếu bạn là người tham gia, hãy liên hệ ban tổ chức để sửa hoặc xóa thông tin trong danh sách, kết quả và các bản sao họ quản lý. Nhà phát triển không thể truy cập hoặc xóa từ xa dữ liệu sự kiện trên thiết bị của ban tổ chức.

## 6. Liên hệ và cập nhật chính sách

Để hỏi về quyền riêng tư hoặc yêu cầu xóa thông tin đã gửi qua email, hãy liên hệ nhà phát triển **Hoàng Thiện** qua [nhthien21@gmail.com](mailto:nhthien21@gmail.com). Vui lòng ghi rõ tên ứng dụng Quay Số và tránh gửi danh sách người tham gia hoặc tệp sao lưu.

Khi bạn gửi email, nhà phát triển sử dụng địa chỉ email và nội dung bạn cung cấp để giải quyết yêu cầu và lưu thư trong thời gian cần thiết cho việc hỗ trợ.

Khi chính sách thay đổi, nhà phát triển sẽ đăng phiên bản mới và ngày cập nhật trên trang này.
