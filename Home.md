Welcome to the Clickjacking wiki!

### CLICKJACKING ATTACK ### 

# Clickjacking là gì # 
Clickjacking attack là một loại hình tấn công mạng trong đó kẻ tấn công đặt các đường link ẩn trên giao diện người dùng của 1 website, khiến người dùng truy cập website bấm nhầm các đường link đó thay vì đường link gốc. Một cuộc tấn công bằng clickjacking sử dụng các tính năng dường như vô hại của HTML và JavaScript để buộc nạn nhân thực hiện các hành động không mong muốn, chẳng hạn như nhấp vào một nút ẩn thực hiện một thao tác ngoài ý muốn. Đây là một vấn đề bảo mật phía máy khách ảnh hưởng đến nhiều trình duyệt và nền tảng khác nhau.

# Cách thức # 
Kiểu tấn công này thường được thiết kế để cho phép kẻ tấn công gây ra hành động của người dùng trên 1 trang web cụ thể, ngay cả khi mã thông báo chống CSRF đang được sử dụng. Trước khi kẻ tấn công có thể tấn công Clickjacking, hacker sẽ thực hiện kiểm tra để xác định xem trang web mà kẻ tấn công nhắm tới có dễ bị tấn công clickjacking hay không. Kẻ tấn công sẽ chạy thử 1 đoạn mã html có frame chứa url của trang web target.

![image](https://github.com/ducnorth2712/Clickjacking/assets/112828799/fe4d5be2-d76a-4220-b497-96f86c387218)

Đoạn code chứa ủl của trang web mà kẻ tấn công muốn khai thác. Nếu nội dung của trang web đó được tải thành công vào khung, thì trang đó dễ bị tấn công và không có kiểu bảo vệ chống lại các cuộc tấn công bằng Clickjacking.

Có 2 nạn nhân của clickjacking attack: website gốc và khách ghé thăm website. Website gốc bị sử dụng làm nền tảng để thực hiện clickjacking attack, trong khi khách ghé thăm webste trở thành nạn nhân trực tiếp mà kẻ tấn công nhắm đến. Một số loại clickjacking attack phổ biến bao gồm: đánh cắp thông tin đăng nhập, kích hoạt webcam hoặc microphone trên thiết bị, dụ dỗ tải malware, kích hoạt giao dịch chuyển tiền, thực hiện mua hàng ngoài ý muốn, định vị người dùng. Đa số các cuộc tấn công thường thấy sẽ tập trung vào việc ăn cắp cookie. Mục đích của clickjacking attack không chỉ giới hạn trong những điều nêu trên. Bởi giao diện người dùng của website có thể bị phủ lên bất kỳ loại link nào (gọi là UI redressing), kẻ tấn công có vô số cách để gây thiệt hại cho các nạn nhân.

Các cuộc tấn công về click jacking sẽ có 2 dạng:
 * Tấn công về tầng ứng dụng 
 * DNS Hhijacking
Khác với tấn công về tầng ứng dụng, DNS sẽ có cách thức khác biệt hơn, Thay vì tấn công trên chính web của target, DNS sẽ tấn công thông qua các bản ghi DNS bằng cách chỉnh sửa các Domain name để điều hướng người dùng tới một trang web khác so với trang web mà người dùng muốn truy cập.

Mục đích chính của các cuộc tấn công này đều nhằm vào dữ liệu người dùng. 

P/s: phần 2 sẽ là tiêu đề "DucNorth đã lấy kênh tiktok của 1 user với 28,9k follow như thế nào?"
