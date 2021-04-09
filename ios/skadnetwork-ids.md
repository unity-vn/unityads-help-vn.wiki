/*
Tiêu đề: SKAdNetwork IDs
Phân loại: 3  
*/

Những thiết bị chạy iOS iOS 14 trở lên được trò chơi hướng đến phải triển khai ID mạng cho Unity Ads và các đối tác được liên kết trong tệp danh sách thuộc tính thông tin (_Info.plist_). Để được hướng dẫn cách thực hiện việc này, tham khảo tài liệu về [cách sửa đổi danh sách thuộc tính](https://unityads.unity3d.com/help/ios/integration-guide-ios#modifying-the-properties-list).

Để giúp các đơn vị phát hành tiết kiệm thời gian và công sức, Unity cung cấp danh sách cập nhật ID của các đơn vị quảng cáo trong ngành để đưa vào tập tin plist của họ. Unity sẽ cập nhật danh sách này thường xuyên khi các nguồn quảng cáo mới [gửi ID của họ](https://partner.dashboard.unity3d.com/submit/skadnetwork). Khi triển khai cùng Unity Ads phiên bản 3.4.8 trở lên, danh sách này cho phép Unity và các nguồn quảng cáo tin cậy khác có thể tự tin báo giá trên kho quảng cáo của đơn vị phát hành. 

* Xem danh sách mới nhất ở định dạng [JSON](https://skan.mz.unity3d.com/v2/partner/skadnetworks.plist.json)
* Xem danh sách mới nhất ở định dạng [XML](https://skan.mz.unity3d.com/v2/partner/skadnetworks.plist.xml)

Để biết thêm thông tin, hãy đọc [hướng dẫn dành cho nhà phát hành] Unity Ads iOS 14(https://unityads.unity3d.com/help/resources/ios14-publisher-guide).