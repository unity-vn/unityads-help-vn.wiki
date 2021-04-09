/*
Tiêu đề: Câu hỏi thường gặp
Mô tả: Các câu hỏi thường gặp về Đấu giá Thống nhất
Phân loại: 9
*/

#### Tôi có cần sử dụng Mã hóa giá không? 
Unity khuyên bạn nên sử dụng nhưng không yêu cầu ẩn giá để tích hợp với sàn giao dịch. [Ẩn giá](https://unityads.unity3d.com/help/programmatic/bid-responses#price-obfuscation) sẽ đảm bảo phương thức bảo mật để chuyển giao thông tin giá nhạy cảm trở lại cho đối tác nhưng nếu bỏ qua thì cũng không cản trở quy trình tích hợp. 

#### Các trung tâm dữ liệu của Unity nằm ở đâu?
Tất cả lưu lượng trên toàn cầu đều được định tuyến đến trung tâm dữ liệu US-EAST ở Virginia. 

#### Unity đếm lượt xem như thế nào?
Unity đếm lượt xem khi kết xuất quảng cáo. Unity lưu trước vào bộ nhớ đệm, sau đó kích hoạt \[```nURL```\](https://unityads.unity3d.com/help/programmatic/bid-responses#đối-tượng-đặt-giá) và pixel lượt xem cùng lúc kết xuất quảng cáo.  

#### TTL là bao lâu?
Thời gian tồn tại ([TTL](https://en.wikipedia.org/wiki/Time_to_live)) là 120 phút cho tất cả các định dạng. 

#### Có hỗ trợ thông báo thua thầu không?
Có. Để biết thêm thông tin, hãy xem mục **Thông báo thua thầu** của tài liệu về [Các tính năng tối ưu hóa](https://unityads.unity3d.com/help/programmatic/optimization#loss-notifications). 

#### Ngưỡng quá thời gian chờ là bao lâu? 
Ngưỡng mặc định là 200 ms, mặc dù Unity có thể kéo dài ngưỡng này trong một số trường hợp nhất định (để biết thêm thông tin, hãy liên hệ với chuyên viên quản lý tài khoản của bạn). 

#### Có yêu cầu URL bảo mật không?
Có. Tất cả các URL mà Unity dự kiến kích hoạt đều phải tuân thủ [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) và có tiền tố ```https://```. 

#### Có hỗ trợ Yêu cầu GZIP và Phản hồi không? 
Có, Unity có thể gửi yêu cầu GZIP và theo mặc định sẽ yêu cầu các đối tác gửi lại phản hồi GZIP. Điều này sẽ hỗ trợ băng thông và tối ưu hóa chi phí.