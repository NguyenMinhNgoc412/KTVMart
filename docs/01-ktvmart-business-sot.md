# KTVMart SOT 01 — Nghiệp vụ tổng thể

**Trạng thái:** Tài liệu nghiệp vụ chính  
**Dự án:** KTVMart  
**Ngày cập nhật:** 2026-08-13  
**Phạm vi:** MVP và định hướng mở rộng sau MVP  
**Ngôn ngữ:** Tiếng Việt

> File này mô tả KTVMart cần làm gì. Các chi tiết về code, database và triển khai nằm ở những tài liệu kỹ thuật riêng.

## 1. Tầm nhìn

KTVMart là website quản lý và giới thiệu sản phẩm cho cửa hàng mini mart.

Khách hàng có thể:

- xem các sản phẩm cửa hàng đang bán;
- tìm kiếm theo tên hoặc danh mục;
- xem giá và trạng thái còn/hết hàng;
- tạo danh sách cần mua;
- gửi danh sách cho cửa hàng qua Zalo hoặc gọi điện.

Chủ cửa hàng và nhân viên có thể quản lý sản phẩm, giá, tồn kho và nội dung cửa hàng từ một nơi.

## 2. Người dùng

### Khách hàng

- Xem sản phẩm, giá và thông tin cửa hàng.
- Tìm kiếm, lọc theo danh mục.
- Thêm sản phẩm vào danh sách cần mua.
- Liên hệ cửa hàng để xác nhận mua hàng.

### Chủ cửa hàng / Quản lý

- Quản lý sản phẩm, danh mục và giá bán.
- Cập nhật số lượng hoặc trạng thái tồn kho.
- Quản lý hình ảnh, banner và thông tin cửa hàng.
- Quản lý nhân viên và quyền sử dụng hệ thống.
- Xem các hoạt động quan trọng trong hệ thống.

### Nhân viên kho

- Cập nhật nhập, xuất, điều chỉnh và kiểm kê hàng hóa.

### Nhân viên nội dung

- Cập nhật hình ảnh, mô tả, banner và nội dung hiển thị cho khách.

## 3. Phạm vi MVP

### Có trong MVP

- Trang chủ và thông tin cửa hàng.
- Danh mục sản phẩm.
- Tìm kiếm sản phẩm.
- Trang chi tiết sản phẩm.
- Giá bán và trạng thái còn/hết hàng.
- Danh sách cần mua giống giỏ hàng đơn giản.
- Gửi danh sách qua Zalo hoặc gọi điện.
- Quản lý sản phẩm, danh mục, giá và tồn kho.
- Quản lý hình ảnh, banner và nội dung cửa hàng.
- Đăng nhập, phân quyền cơ bản cho nhân viên.
- Nhập/xuất dữ liệu sản phẩm cơ bản.

### Chưa làm trong MVP

- Đặt hàng chính thức trên website.
- Giữ hoặc trừ tồn kho theo đơn online.
- Thanh toán online, hoàn tiền và đối soát.
- POS đầy đủ tại quầy.
- Tích điểm thành viên.
- Quản lý nhà cung cấp.
- Giao hàng tự động và tối ưu tuyến đường.
- Nhiều chi nhánh với giá và kho riêng.

## 4. Nguyên tắc nghiệp vụ chính

1. Giá và trạng thái hàng trên website phải lấy từ dữ liệu quản lý của cửa hàng.
2. Trạng thái “còn hàng” trong MVP chỉ mang tính tham khảo; cửa hàng vẫn cần xác nhận lại khi khách liên hệ.
3. Danh sách cần mua chưa phải đơn hàng và không làm giữ hoặc trừ tồn kho.
4. Website MVP không thu tiền online.
5. Chỉ người có quyền mới được sửa giá, tồn kho, sản phẩm và nội dung đã công khai.
6. Sản phẩm chỉ hiển thị công khai khi có đủ tên, danh mục, giá và thông tin cơ bản.
7. Không xóa vĩnh viễn dữ liệu sản phẩm đã từng được sử dụng; nên ẩn hoặc ngừng bán.
8. Thông tin khách hàng chỉ được thu thập khi cần thiết và không đưa dữ liệu nhạy cảm vào thống kê.
9. Nội dung hiển thị cho khách phải rõ ràng, bằng tiếng Việt và có thông tin cập nhật.

## 5. Khái niệm chính

| Khái niệm | Giải thích |
| --- | --- |
| Danh mục | Nhóm sản phẩm, ví dụ Đồ uống, Đồ ăn, Hóa mỹ phẩm |
| Sản phẩm | Mặt hàng được giới thiệu trên website |
| SKU | Phiên bản bán cụ thể của sản phẩm, ví dụ Sữa tươi 1 lít |
| Giá bán | Giá hiện tại của SKU |
| Tồn kho | Số lượng hàng cửa hàng đang có hoặc trạng thái còn/hết hàng |
| Danh sách cần mua | Các sản phẩm khách dự định mua; chưa phải đơn hàng |
| Nội dung cửa hàng | Banner, hình ảnh, mô tả, giờ mở cửa, địa chỉ và thông tin liên hệ |
| Nhân viên | Người được cấp quyền sử dụng khu vực quản trị |

## 6. Luồng sử dụng chính

### Khách xem và tìm sản phẩm

1. Khách mở website.
2. Khách xem danh mục hoặc nhập từ khóa tìm kiếm.
3. Website hiển thị sản phẩm, giá và trạng thái hàng.
4. Khách mở trang chi tiết để xem thêm hình ảnh và mô tả.

### Khách gửi danh sách cần mua

1. Khách thêm sản phẩm vào danh sách cần mua.
2. Khách kiểm tra lại sản phẩm và số lượng.
3. Khách chọn liên hệ qua Zalo hoặc điện thoại.
4. Cửa hàng xác nhận lại sản phẩm, giá, số lượng và cách nhận hàng.

### Nhân viên quản lý sản phẩm

1. Nhân viên đăng nhập khu vực quản trị.
2. Nhân viên tạo hoặc cập nhật sản phẩm.
3. Nhân viên nhập danh mục, giá, hình ảnh và trạng thái hàng.
4. Người có quyền kiểm tra và cho hiển thị sản phẩm.
5. Sản phẩm được cập nhật trên website.

### Nhân viên cập nhật tồn kho

1. Nhân viên kho mở danh sách tồn kho.
2. Nhân viên chọn sản phẩm cần cập nhật.
3. Nhân viên nhập số lượng hoặc chọn còn/hết hàng.
4. Hệ thống lưu thời điểm và người cập nhật.
5. Website hiển thị trạng thái mới sau khi dữ liệu được cập nhật.

## 7. Sản phẩm và trạng thái

Một sản phẩm nên có các thông tin:

- tên sản phẩm;
- danh mục;
- mã SKU hoặc mã vạch nếu có;
- đơn vị tính;
- giá bán;
- hình ảnh;
- mô tả ngắn;
- trạng thái đang bán hoặc ngừng bán;
- trạng thái còn hàng hoặc hết hàng.

Trạng thái sản phẩm:

- **Bản nháp:** chưa hiển thị cho khách.
- **Đang bán:** được hiển thị trên website.
- **Tạm ẩn:** chưa muốn hiển thị nhưng vẫn giữ dữ liệu.
- **Ngừng bán:** không còn kinh doanh.

## 8. Định hướng sau MVP

Chỉ triển khai khi MVP vận hành ổn định và chủ cửa hàng có nhu cầu rõ ràng:

1. Đặt hàng và quản lý trạng thái đơn.
2. Giữ/trừ tồn kho theo đơn.
3. Thanh toán COD, chuyển khoản hoặc cổng thanh toán.
4. Hủy, đổi trả và hoàn tiền.
5. Tích điểm hoặc tài khoản khách hàng.
6. Quản lý giao hàng, nhà cung cấp và nhiều chi nhánh.

## 9. Tiêu chí MVP đạt

MVP được xem là đạt khi:

- khách tìm được sản phẩm và xem đúng giá;
- khách biết sản phẩm đang còn hay hết theo dữ liệu cửa hàng;
- khách tạo và gửi được danh sách cần mua;
- nhân viên tạo, sửa và ẩn sản phẩm được;
- nhân viên cập nhật giá và tồn kho được;
- người không có quyền không sửa được dữ liệu quản trị;
- website nói rõ danh sách cần mua chưa phải đơn hàng và chưa thanh toán online;
- chủ cửa hàng có thể tự vận hành các thao tác cơ bản mà không cần can thiệp kỹ thuật thường xuyên.

## 10. Quyết định cần chốt

- Tên chính thức, địa chỉ, giờ mở cửa và số điện thoại cửa hàng.
- Tài khoản Zalo dùng để nhận danh sách mua.
- Có hiển thị số lượng chính xác hay chỉ hiển thị còn/hết hàng.
- Có hỗ trợ sản phẩm bán theo cân trong MVP hay không.
- Có giao hàng trong MVP hay chỉ nhận tại cửa hàng/liên hệ thủ công.
