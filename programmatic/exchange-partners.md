/*
Tiêu đề: Giới thiệu về Đấu giá thống nhất
Mô tả: Chào mừng bạn đến với trung tâm tài liệu Đấu giá thống nhất
Phân loại: 1
*/

## Bắt đầu với Đấu giá thống nhất 
Chào mừng đến với trung tâm tài liệu Đấu giá thống nhất. Tại đây, bạn sẽ tìm thấy thông tin về nền tảng và các tài liệu tích hợp cho phép bạn tham gia vào trao đổi đặt giá thầu theo thời gian thực của Unity. Đấu giá thống nhất cung cấp cho các đối tác bên mua (DSP) quyền truy cập vào khoảng không quảng cáo độc quyền, nhiều định dạng quảng cáo toàn diện và 1,5 tỷ người dùng Unity trên 80.000+ ứng dụng trên toàn cầu. 

Đấu giá thống nhất cho phép các DSP và nhà quảng cáo đặt giá thầu trên mỗi lần hiển thị quảng cáo. Tất cả các phiên Đấu giá thống nhất đều đấu giá theo giá thứ hai, nghĩa là người trúng thầu sẽ trả cao hơn 1 xu so với giá cao nhất tiếp theo. Việc triển khai của Unity dựa trên đặc điểm kỹ thuật OpenRTB 2.3 và có thể yêu cầu các thông số là tùy chọn cho Phòng quảng cáo tương tác ([IAB](https://www.iab.com/our-story/)). Vui lòng đọc hướng dẫn tích hợp và [liên hệ với] (mailto:ads-programmatic@unity3d.com)Unity nếu bạn có bất kỳ câu hỏi nào. 

### Yêu cầu 
Để tham gia Đấu giá thống nhất, vui lòng xem xét các tiêu chí sau: 
* **Hỗ trợ OpenRTB 2.3+**: Unity hỗ trợ OpenRTB 2.3 và một số thành phần của OpenRTB 2.5. Đối tác nên hỗ trợ các thông số kỹ thuật tương tự như được mô tả [ở đây](https://www.iab.com/wp-content/uploads/2015/06/OpenRTB-API-Specification-Version-2-3.pdf). 
* **Triển khai theo dõi lượt hiển thị nURL**: là ```nURL```một trường trong \[```bid```đối tượng\] của phản hồi giá thầu (https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects), hoặc URL thông báo giành chiến thắng được gọi theo thời gian thực trao đổi đấu thầu (RTB). ```nURL```là một trong số các yêu cầu phản hồi giá thầu duy nhất cần thiết cho tích hợp Unity, được xác định trong các cột mô tả thuộc tính. 
* **Tài nguyên phát triển**: Các đối tác triển khai phiên bản OpenRTB của Unity phải có đủ tài nguyên phát triển để hoàn thành những việc sau: 
  * [Bảng câu hỏi trước tích hợp] (https://goo.gl/forms/LOEA8HYrOeweVCbD3) giúp Unity nắm được cách hỗ trợ tốt nhất cho tích hợp của bạn. 
  * Xác thực nội dung quảng cáo. 
  * Kiểm tra sự khác biệt và tăng cường. 

### Cách thức hoạt động 
1. Unity nhận được yêu cầu quảng cáo từ thiết bị di động. 
2. Unity đưa ra ```HTTP POST``` yêu cầu cho tất cả các điểm cuối của đối tác đấu thầu (mỗi nhà thầu phải trả lời trong vòng 200 mili giây, tổng số lượt đi). Unity chuyển giá trị này qua ```tmax```[trường](https://unityads.unity3d.com/help/programmatic/bid-requests#request-objects) yêu cầu giá thầu. 
3. Đấu giá thống nhất thực hiện đấu giá theo giá thứ hai dựa trên phản hồi của người đặt giá thầu hợp lệ. 
4. Sau khi thắng cuộc đấu giá, Unity truy xuất HTML của giá thầu thắng cuộc và trình theo dõi khách hàng để lưu vào bộ nhớ đệm trước. 
5. Khi người dùng hiển thị quảng cáo, Unity ping \[```nURL```\] (https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects) của nhà thầu thắng cuộc để thông báo cho DSP về lần hiển thị.
6. Quảng cáo hiển thị cho người dùng cuối và Unity kích hoạt các trình theo dõi sự kiện khác cùng với tải quảng cáo.

## Nguồn tài liệu 
* Thông số kỹ thuật của OpenRTB (Đặt giá thầu theo thời gian thực) 
  * [Yêu cầu giá thầu](https://unityads.unity3d.com/help/programmatic/bid-requests) 
  * [Phản hồi giá thầu](https://unityads.unity3d.com/help/programmatic/bid-responses) 
* [Bảo mật dữ liệu](https://unityads.unity3d.com/help/programmatic/data-privacy)
  * [Xóa điểm cuối cho người dùng chọn từ chối](https://unityads.unity3d.com/help/programmatic/data-privacy#endpoint-deletion-for-user-opt-out)
* [Các tính năng tối ưu hóa](https://unityads.unity3d.com/help/programmatic/optimization) 
  * [Tiện ích dữ liệu theo ngữ cảnh](https://unityads.unity3d.com/help/programmatic/optimization#contextual-data-extensions) 
  * [Tiện ích dữ liệu khả năng xem (MRC)](https://unityads.unity3d.com/help/programmatic/optimization#viewability-data-extensions) 
  * [Mất thông báo](https://unityads.unity3d.com/help/programmatic/optimization#loss-notifications) 
* [Thông số định dạng quảng cáo](https://unityads.unity3d.com/help/programmatic/creative-formats) 
* [Câu hỏi thường gặp](https://unityads.unity3d.com/help/programmatic/faq)

