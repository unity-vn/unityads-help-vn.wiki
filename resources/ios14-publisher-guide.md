/\*  
Tiêu đề: Hướng dẫn cho đơn vị phát hành trên iOS 14  
Sort: 6  
\*/

Sự kiện Apple phát hành iOS 14 sẽ mang lại những thay đổi quan trọng cho hệ sinh thái quảng cáo. Unity đã triển khai một số biện pháp đơn giản để giúp bạn chuẩn bị và đảm bảo duy trì hoạt động kiếm tiền của bạn mà không bị gián đoạn. Vui lòng hoàn thành các bước sau đây để hỗ trợ thay đổi.

## Nâng cấp SDK quảng cáo của bạn
Unity Ads [phiên bản 3.4.8](https://unity.com/products/monetization) trở lên có hỗ trợ iOS 14. SDK cho phép các nhà phát triển bắt đầu xây dựng và thử nghiệm quyền theo dõi ứng dụng chéo của họ trước bản phát hành của Apple. 

**Quan trọng**: Chúng tôi khuyên tất cả các đơn vị phát hành Unity nên tích hợp SDK mới nhất vào ứng dụng dành cho iOS 14 của mình. Các ứng dụng sử dụng phiên bản Unity Ads cũ sẽ không thể gửi mã quảng cáo (IDFA) cho các đơn vị quảng cáo, do đó có thể ảnh hưởng đến hiệu suất nếu bạn không nâng cấp.

Để biết thêm thông tin về việc cập nhật SDK, hãy xem [hướng dẫn tích hợp iOS](https://unityads.unity3d.com/help/ios/integration-guide-ios).

## Cập nhật tập tin plist của bạn
Đối với các ứng dụng dành cho iOS, tập tin [danh sách thuộc tính thông tin](https://developer.apple.com/documentation/bundleresources/information_property_list) (_Info.plist_) là tài liệu chứa các cặp có giá trị-khóa để định danh và thiết lập cấu hình ứng dụng. Tập tin này nên chứa danh sách danh sách các ID mạng quảng cáo mà đơn vị phát hành sử dụng để thiết lập ứng dụng của họ, tạo điều kiện cho các nguồn quảng cáo phân bổ hợp lý chi tiêu cho quảng cáo thông qua cấu trúc SKAdNetwork của Apple. Để giúp các đơn vị phát hành tiết kiệm thời gian và công sức, Unity cung cấp danh sách cập nhật ID của các đơn vị quảng cáo trong ngành [để đưa vào tập tin plist của họ](https://unityads.unity3d.com/help/ios/integration-guide-ios#modifying-the-properties-list). Khi triển khai cùng Unity Ads phiên bản 3.4.8 trở lên, danh sách này sẽ cho phép Unity và các nguồn quảng cáo tin cậy khác có thể tự tin báo giá trên kho quảng cáo của đơn vị phát hành.

## Kiểm tra tiến trình cấp phép của Apple
Với SDK mới của Unity Ads mới của Unity Ads, bạn sẽ có thể đưa cửa sổ pop-up cấp quyền người dùng của Apple vào trò chơi của mình. Điều này cho phép bạn kiểm tra trải nghiệm người dùng trước khi dùng iOS 14 và chuẩn bị kỹ càng trước khi bản cập nhật có hiệu lực.

Unity sẽ cung cấp các tài nguyên cả trước và sau khi Apple phát hành chính thức. Tài liệu này sẽ được cập nhật thường xuyên, vì vậy vui lòng truy cập các tài nguyên này thường xuyên. Chúng tôi cũng sẽ trực tiếp thông báo mọi cập nhật quan trọng nếu cần. Đây là thay đổi lớn có ảnh hưởng đến ngành này trên diện rộng và chúng tôi đã thấy các doanh nghiệp chủ chốt phản hồi bằng những thay đổi lớn. Vui lòng đảm bảo rằng Unity đã chuẩn bị và xem nghĩa vụ của chúng tôi đối với các đơn vị phát hành và cộng đồng các đơn vị quảng cáo là ưu tiên hàng đầu của chúng tôi.
