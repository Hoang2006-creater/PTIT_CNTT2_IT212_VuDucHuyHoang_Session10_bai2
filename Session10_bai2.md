Prompt tối ưu
Vai trò:
Act as a Senior Business Analyst và System Analyst có kinh nghiệm viết tài liệu SRS theo chuẩn IEEE 830.

Mục tiêu:
Hãy tạo tài liệu Functional Requirements cho module Authentication của dự án Shop AI, đảm bảo đầy đủ yêu cầu chức năng, luồng xử lý nghiệp vụ và các trường hợp ngoại lệ.

Ngữ cảnh:
Shop AI là hệ thống thương mại điện tử sử dụng JWT (JSON Web Token) để xác thực người dùng và RBAC (Role-Based Access Control) để phân quyền. Người dùng đăng nhập bằng email hoặc tên đăng nhập và mật khẩu. Sau khi xác thực thành công, hệ thống cấp JWT để truy cập các API được phân quyền theo vai trò (Admin, Staff, Customer). Hệ thống cần đảm bảo tính bảo mật và xử lý đúng các trường hợp bất thường.

Ràng buộc:
- Viết theo góc nhìn nghiệp vụ, không sinh mã nguồn.
- Mỗi Functional Requirement phải có: ID, Tên chức năng, Mô tả, Actor, Preconditions, Main Flow, Postconditions và Exceptions.
- Đặc tả rõ các quy tắc xác thực JWT và RBAC.
- Bắt buộc mô tả chi tiết cách hệ thống xử lý các trường hợp sau:
  1. Người dùng nhập sai mật khẩu quá 5 lần.
  2. Token JWT hết hạn trong khi phiên làm việc đang diễn ra.
  3. Tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.
- Nếu cần, bổ sung các yêu cầu kiểm tra dữ liệu đầu vào và thông báo lỗi phù hợp.
- Nội dung phải rõ ràng, đầy đủ và có thể sử dụng trực tiếp trong tài liệu SRS.

Định dạng:
Xuất kết quả dưới dạng bảng Functional Requirements với các cột:
ID | Requirement | Description | Actor | Preconditions | Main Flow | Postconditions | Exceptions

Functional Requirements do AI sinh ra
Functional Requirements – Authentication Module (Shop AI)

FR-01: Đăng nhập hệ thống
- Description: Hệ thống cho phép người dùng đăng nhập bằng email hoặc tên đăng nhập và mật khẩu.
- Actor: Customer, Staff, Admin.
- Preconditions:
  + Người dùng đã có tài khoản.
  + Tài khoản tồn tại trong hệ thống.
- Main Flow:
  1. Người dùng nhập thông tin đăng nhập.
  2. Hệ thống kiểm tra dữ liệu đầu vào.
  3. Xác thực tài khoản và mật khẩu.
  4. Nếu hợp lệ, tạo JWT.
  5. Trả JWT và thông tin người dùng.
- Postconditions:
  + Người dùng đăng nhập thành công.
  + JWT được cấp cho phiên làm việc.
- Exceptions:
  + Thiếu email hoặc mật khẩu.
  + Sai thông tin đăng nhập.

FR-02: Xác thực JWT
- Description: Hệ thống xác thực JWT trước khi cho phép truy cập các API.
- Actor: Hệ thống.
- Preconditions:
  + Người dùng đã đăng nhập.
  + JWT được gửi trong Authorization Header.
- Main Flow:
  1. Kiểm tra định dạng Bearer Token.
  2. Kiểm tra chữ ký số.
  3. Kiểm tra thời hạn token.
  4. Nếu hợp lệ, cho phép truy cập.
- Postconditions:
  + Người dùng được xác thực.
- Exceptions:
  + Token không hợp lệ.
  + Token bị sửa đổi.
  + Token hết hạn.

FR-03: Phân quyền RBAC
- Description: Hệ thống kiểm tra quyền truy cập theo vai trò.
- Actor: Admin, Staff, Customer.
- Preconditions:
  + JWT hợp lệ.
- Main Flow:
  1. Xác định Role từ JWT.
  2. So sánh với quyền của API.
  3. Nếu đủ quyền thì cho phép truy cập.
- Postconditions:
  + Người dùng chỉ được sử dụng chức năng được cấp quyền.
- Exceptions:
  + Không đủ quyền truy cập.

FR-04: Xử lý đăng nhập sai quá 5 lần
- Description: Hệ thống bảo vệ tài khoản khỏi tấn công dò mật khẩu.
- Actor: Người dùng.
- Preconditions:
  + Người dùng tồn tại.
- Main Flow:
  1. Ghi nhận số lần nhập sai mật khẩu.
  2. Sau lần sai thứ 5, khóa tạm thời tài khoản hoặc chặn đăng nhập trong khoảng thời gian cấu hình.
  3. Thông báo lý do khóa và hướng dẫn thử lại hoặc liên hệ quản trị viên.
- Postconditions:
  + Ngăn chặn đăng nhập tiếp tục trong thời gian khóa.
- Exceptions:
  + Người dùng tiếp tục nhập sai trong thời gian khóa.

FR-05: Xử lý JWT hết hạn
- Description: Hệ thống xử lý khi JWT hết hạn trong quá trình sử dụng.
- Actor: Người dùng.
- Preconditions:
  + Người dùng đang sử dụng hệ thống.
- Main Flow:
  1. Phát hiện JWT hết hạn.
  2. Từ chối yêu cầu.
  3. Trả mã lỗi Unauthorized.
  4. Yêu cầu người dùng đăng nhập lại hoặc làm mới token nếu hệ thống hỗ trợ Refresh Token.
- Postconditions:
  + Không cho phép truy cập bằng token hết hạn.
- Exceptions:
  + Refresh Token cũng hết hạn hoặc không hợp lệ.

FR-06: Đăng nhập với tài khoản Inactive
- Description: Hệ thống không cho phép tài khoản Inactive đăng nhập.
- Actor: Người dùng.
- Preconditions:
  + Tài khoản tồn tại nhưng trạng thái Inactive.
- Main Flow:
  1. Kiểm tra trạng thái tài khoản sau khi xác thực thông tin.
  2. Nếu trạng thái Inactive, từ chối đăng nhập.
  3. Hiển thị thông báo tài khoản đã bị khóa hoặc vô hiệu hóa.
- Postconditions:
  + Không tạo JWT.
  + Không khởi tạo phiên đăng nhập.
- Exceptions:
  + Quản trị viên kích hoạt lại tài khoản thì người dùng mới được phép đăng nhập.