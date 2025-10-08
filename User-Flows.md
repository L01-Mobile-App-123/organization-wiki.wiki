# 👥 User Flows

![MVP1](https://drive.google.com/file/d/1kV2KcxCtiya-rl20oPJB2h5Zi4HoQiab/view?usp=sharing)

## MVP 1: Đăng tin nhanh

**Mục tiêu:** Người dùng mới đăng bài nhanh chống.

### 1. Bắt đầu
Người dùng khởi tạo luồng đăng tin (nhấn nút “Đăng” hoặc vào màn hình chức năng đăng bài).
### 2. Trang chủ
Người dùng đang ở Trang chủ của ứng dụng. Từ đây họ chọn vào chức năng Đăng bài.
### 3. Chọn đăng bài
### Người dùng có 2 lựa chọn chính:
* Tạo bài mới (tiếp tục luồng chuẩn).
* Đăng lại từ bài cũ — nếu chọn, sẽ chuyển sang bước chọn một bài đã đăng trước đó.
### 4. Chọn đăng lại từ bài cũ (nếu có)
* Người dùng xem danh sách các bài mình đã đăng trước đó.
* Chọn một bài để tái sử dụng làm mẫu.
* Sau khi chọn, người dùng có thể thay đổi thông tin cần thiết (ví dụ: cập nhật giá, mô tả, trạng thái món đồ).
* Sau chỉnh sửa, luồng quay về bước chọn hành động tiếp theo.
### 5. Chọn hành động: cho/đổi/bán
Người dùng chọn loại giao dịch muốn thực hiện với món đồ: cho, đổi, hoặc bán. Đây là một thông tin bắt buộc vì ảnh hưởng tới trường dữ liệu (ví dụ: giá chỉ cần với “bán”).
### 6. Chụp hoặc tải ảnh món đồ
Người dùng chụp ảnh trực tiếp hoặc tải lên từ thư viện. Ứng dụng nên hiển thị preview, cho phép sắp xếp/xóa/chỉnh sửa ảnh cơ bản.
### 7. Chọn danh mục: sách/đồ dùng/…
Người dùng chọn danh mục phù hợp cho món đồ (ví dụ sách, đồ dùng, thời trang...). Danh mục giúp lọc, tìm kiếm và hiển thị đúng thông tin cần.
### 8. Quyết định: Có thông tin thêm?
Hệ thống hỏi/kiểm tra xem người dùng có muốn nhập thông tin bổ sung (chi tiết hơn) hay không.
* Nếu Đúng (có): chuyển sang bước nhập tên món đồ và mô tả ngắn (và có thể các trường thêm như: tình trạng, thương hiệu, kích thước, vị trí, giá, phương thức giao nhận).
* Nếu Sai (không): bỏ qua bước nhập mô tả chi tiết, tiếp tục luồng.
Ghi chú: “Có thông tin thêm” ở đây = người dùng muốn cung cấp title/description/chi tiết; nếu họ chọn không, vẫn cần đảm bảo các trường bắt buộc khác được điền.
### 9. Nhập tên món đồ và mô tả ngắn (khi có)
Người dùng nhập tiêu đề ngắn, mô tả tóm tắt. Đây thường là dữ liệu quan trọng để hiển thị trong list/search.
### 10. Nhấn “Đăng bài”
Người dùng bấm nút Đăng bài để bắt đầu quy trình gửi bài lên server.
### 11. Kiểm tra: Đủ trường thông tin cần?
Hệ thống thực hiện validate các trường bắt buộc (ví dụ: có ảnh, có danh mục, có hành động, tiêu đề nếu là bắt buộc, giá nếu hành động = bán, v.v.).
* Nếu Sai (thiếu thông tin):
Hiển thị thông báo lỗi rõ ràng (highlight trường thiếu).
Yêu cầu người dùng nhập đủ thông tin và đưa họ quay lại form để sửa.
* Nếu Đúng (đủ):
Chuyển sang bước xem trước / xác nhận.
### 12. Xem lại bài đăng và xác nhận
Người dùng được đưa đến màn hình Xem trước (preview) để kiểm tra ảnh, tiêu đề, mô tả, giá, phương thức giao nhận.
Họ có thể chỉnh lại trước khi chốt.
### 13. Kiểm tra: Đăng bài thành công?
Hệ thống gửi request đến server để đăng bài. Kết quả có hai nhánh:
* Nếu Đúng (thành công):
Hiển thị thông báo đăng thành công.
Kết thúc luồng (về trang bài đăng, hoặc chuyển về danh sách, hoặc hiển thị modal thành công).
* Nếu Sai (thất bại):
Hiển thị thông báo lỗi (ví dụ: lỗi mạng, lỗi server, vi phạm chính sách, file ảnh quá lớn).
Hệ thống lưu bản nháp (auto-save) để người dùng không mất dữ liệu.
Có thể gợi ý hành động: thử lại, chỉnh sửa, hoặc lưu làm bản nháp thủ công.
### 14. Lưu bản nháp (nếu lỗi hoặc người hủy)
Khi có lỗi hoặc người dùng tắt/ngắt giữa chừng, hệ thống nên lưu trạng thái hiện tại của bài làm bản nháp để dễ tiếp tục sau.
Bản nháp sẽ xuất hiện trong mục “Bản nháp” để người dùng mở lại và hoàn thiện.
### 15. Kết thúc
* Nếu đăng thành công: luồng kết thúc, người dùng có thể xem bài vừa đăng.
* Nếu lưu bản nháp: luồng tạm kết thúc — người dùng có thể tiếp tục hoàn thiện sau.

![MVP 2](https://drive.google.com/file/d/1pmcskLPtwIiazDB5VP11sAH8V6TcZ2kP/view?usp=sharing)

## MVP 2: Tìm kiếm
### 1. Bắt đầu
Người dùng bắt đầu quy trình tìm kiếm — thường từ:
Trang chủ (Home screen)
Hoặc thanh tìm kiếm (Search bar) hiển thị sẵn trên giao diện chính.
### 2. Trang chủ → Chọn thanh tìm kiếm
Người dùng chạm vào thanh tìm kiếm trên trang chủ để bắt đầu thao tác.
Ứng dụng điều hướng đến màn hình tìm kiếm với trường nhập liệu và gợi ý tìm kiếm gần đây.
### 3. Nhập từ khóa
Người dùng nhập từ khóa (ví dụ: “sách giáo khoa”, “bình nước”, “áo thể thao”…).
Hệ thống có thể hiển thị gợi ý tự động (autocomplete) hoặc lịch sử tìm kiếm.
### 4. Tùy chọn nâng cao?
Chọn “Tùy chọn nâng cao” để lọc chi tiết hơn (ví dụ: loại bài đăng, danh mục, khoảng thời gian) hoặc bỏ qua nếu chỉ muốn tìm nhanh.
* Nếu chọn Không (Sai) → Chuyển thẳng đến bước Nhấn “Tìm kiếm”.
* Nếu chọn Có (Đúng) → Đi đến các bước thiết lập lọc chi tiết bên dưới.
### 5. Chọn hành động: cho / trao đổi / bán
Người dùng chọn loại hành động mong muốn:
* “Cho đi” → tìm món đồ miễn phí.
* “Trao đổi” → tìm món có thể đổi.
* “Bán” → tìm sản phẩm có giá.
### 6. Chọn danh mục
Người dùng chọn nhóm sản phẩm phù hợp, ví dụ:
* Sách
* Đồ gia dụng
* Quần áo
* Thiết bị điện tử…
* …
### 7. Chọn thời gian
Người dùng có thể chọn:
* Thời gian đăng bài (mới nhất / trong 7 ngày qua / trong tháng)
* Hoặc sắp xếp theo “mới nhất / cũ nhất”.
### 8. Nhấn “Tìm kiếm”
Sau khi hoàn tất các lựa chọn, người dùng bấm nút Tìm kiếm. Hệ thống bắt đầu truy vấn dữ liệu và hiển thị danh sách kết quả (nếu có).
### 9. Có kết quả?
Sau khi hệ thống xử lý, có hai khả năng:
* Đúng (Có kết quả): → Chuyển sang hiển thị danh sách món đồ phù hợp.
* Sai (Không có kết quả): → Hiển thị thông báo “Không tìm thấy kết quả”.
### 10. Hiện danh sách món đồ phù hợp
Hệ thống trả về danh sách bài đăng phù hợp với từ khóa và bộ lọc đã chọn.
Mỗi bài có thông tin cơ bản: ảnh, tiêu đề, loại hành động (cho/đổi/bán), vị trí, thời gian, giá (nếu có).
### 11. Tìm thấy món phù hợp?
Người dùng duyệt qua danh sách và có thể:
* Tìm thấy món phù hợp → chọn xem chi tiết.
* Không tìm thấy món phù hợp → có thể quay lại điều chỉnh bộ lọc hoặc từ khóa.
### 12. Chọn để xem chi tiết
Khi người dùng nhấn vào một kết quả:
Ứng dụng mở trang chi tiết bài đăng (hiển thị toàn bộ mô tả, ảnh, thông tin người đăng, tùy chọn liên hệ…).
### 13. Hiện không có kết quả (nếu sai ở bước 9)
Nếu không có kết quả, hệ thống:
Hiển thị thông báo rõ ràng (“Không tìm thấy bài đăng phù hợp với tiêu chí của bạn”).
Gợi ý người dùng thay đổi từ khóa hoặc bộ lọc.
### 14. Cho phép bật thông báo khi có món phù hợp
Sau khi không tìm thấy kết quả, ứng dụng có thể gợi ý:
* “Bật thông báo khi có món phù hợp.”
* Nếu người dùng đồng ý, hệ thống lưu lại từ khóa + bộ lọc để gửi push notification khi có bài mới khớp tiêu chí.
### 15. Kết thúc
Luồng tìm kiếm kết thúc khi:
* Người dùng xem chi tiết bài đăng.
* Hoặc bật thông báo để chờ kết quả phù hợp trong tương lai.

![MVP 3](https://drive.google.com/file/d/1LoyJT0GpAy9eQezJV9xmmEtrYwiuVedA/view?usp=sharing)

## MVP 3: Chat và sau giao dịch
### 1. Bắt đầu
Người dùng khởi động ứng dụng và bắt đầu hành trình giao tiếp liên quan đến bài đăng (sản phẩm cần mua/bán).
### 2. Truy cập Trang lịch sử tin nhắn
Người dùng có thể xem lại các cuộc trò chuyện trước đó với người đăng bài (nếu đã từng nhắn tin).
### 3. Chọn người đăng bài cần nhắn
Người dùng chọn đối tượng cần nhắn tin trong danh sách những người đã từng tương tác.
### 4. Trang chi tiết bài đăng
Người dùng có thể truy cập chi tiết bài đăng nếu muốn bắt đầu cuộc trò chuyện từ đầu (chưa từng nhắn tin trước đó).
### 5. Chọn Chat
Người dùng nhấn vào nút "Chat" để bắt đầu trò chuyện với người đăng bài.
### 6. Khung chat giữa người đăng và người dùng
Hiển thị giao diện nhắn tin. Tại đây, hai bên có thể bắt đầu trao đổi.
### 7. Hai bên trao đổi bằng tin nhắn văn bản, hình ảnh,…
Quá trình thương lượng, hỏi đáp về món đồ diễn ra qua hình ảnh, tin nhắn văn bản...
### 8. Chặn nếu không muốn nhắn tin nữa
Nếu một trong hai bên không muốn tiếp tục trò chuyện, họ có thể chặn người còn lại.
### 9. Người dùng hỏi thông tin về món đồ
Người dùng đặt câu hỏi cụ thể liên quan đến món đồ cần giao dịch.
### 10. Người đăng bài trả lời
Người đăng cung cấp thêm thông tin hoặc giải đáp thắc mắc.
### 11. Thỏa thuận, hẹn giao dịch trực tiếp
Hai bên đồng ý về điều kiện và hẹn thời gian, địa điểm để gặp mặt giao dịch.
### 12. Giao dịch thành công?
Đây là điểm quyết định:
* Nếu giao dịch thành công → tiếp tục đến bước đánh giá.
* Nếu không thành công → kết thúc quá trình, người dùng quay lại bước bắt đầu.
### 13. Đánh giá uy tín lẫn nhau
Cả hai bên có thể đánh giá nhau về mức độ tin cậy, chất lượng sản phẩm, thái độ, v.v.
### 14. Đoạn chat được lưu lại
Cuộc trò chuyện được lưu trong hệ thống để tiện theo dõi hoặc làm bằng chứng.
### 15. Kết thúc
Quy trình giao tiếp và giao dịch kết thúc.

![MVP 4](https://drive.google.com/file/d/1LlPmpER2LCFuJ1mB-lzHU5NVLAyBRWOW/view?usp=sharing)

## MVP 4: Thông báo danh mục quan trọng
### 1. Bắt đầu
Người dùng mở ứng dụng và bắt đầu hành trình cài đặt thông báo cho danh mục quan trọng.
### 2. Trang cài đặt/hồ sơ người dùng
Người dùng vào trang cài đặt hoặc hồ sơ cá nhân để thiết lập các thông báo và cài đặt liên quan.
### 3. Chọn danh mục quan tâm
Người dùng chọn các danh mục họ quan tâm, chẳng hạn như sản phẩm, dịch vụ, hoặc các nhóm mặt hàng.
### 4. Chọn sách/nội thất
Nếu người dùng quan tâm đến một nhóm sản phẩm cụ thể (như sách hoặc nội thất), họ sẽ chọn mục đó.
### 5. Điền keyword (nếu có)
Người dùng có thể điền thêm từ khóa để tìm kiếm các bài đăng liên quan một cách chính xác hơn.
### 6. Nhấn lưu
Sau khi hoàn tất cài đặt và lựa chọn, người dùng nhấn nút lưu để xác nhận các lựa chọn của mình.
### 7. App sẽ theo dõi các bài đăng
Ứng dụng bắt đầu theo dõi các bài đăng trong các danh mục người dùng đã chọn và chuẩn bị thông báo cho họ khi có bài đăng mới phù hợp.
### 8. Đẩy thông báo cho người dùng khi có bài đăng phù hợp
Khi có bài đăng mới trong danh mục người dùng quan tâm, ứng dụng sẽ gửi thông báo đến người dùng.
### 9. Nhấn vào thông báo
Người dùng nhấn vào thông báo để xem chi tiết bài đăng.
### 10. Xem bài đăng
Người dùng xem chi tiết bài đăng mà họ quan tâm, bao gồm thông tin về sản phẩm hoặc dịch vụ.
### 11. Kết thúc
Quá trình thông báo kết thúc sau khi người dùng đã xem bài đăng.

