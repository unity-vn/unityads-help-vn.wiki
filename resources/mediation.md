/*
Tiêu đề: Hướng dẫn hệ thống phân phối quảng cáo   
ationPhân lo
ại: 22*/


## Tích hợp Unity Ads trong nền tảng phân phối quảng cáo
Mặc dù Unity Ads mang lại giá trị cao nhất thông qua [Đấu giá Thống nhất](https://unity.com/solutions/unity-ads), nhưng nó cũng tích hợp liền mạch với các giải pháp dàn xếp để phù hợp với quy trình làm việc của bạn.

Đối tác phân phối quảng cáo của bạn chỉ định quy trình tích hợp cho Unity Ads. Bạn có thể xem hướng dẫn tích hợp và bộ điều hợp SDK cho các đối tác dàn xếp được sử dụng rộng rãi sau đây:

* [MoPub](https://developers.mopub.com/docs/mediation/networks/unityads/)
* [AdMob](https://developers.google.com/admob/unity/mediation/unity)
* [IronSource](https://developers.ironsrc.com/ironsource-mobile/unity/unityads-mediation-guide/#step-1)
* [Fyber](https://dev-unity.fyber.com/docs)

## Các câu hỏi thường gặp
#### Unity Ads có tích hợp được với tất cả các nhà cung cấp phân phối quảng cáo không?
Unity Ads tương thích với đa số các đối tác phân phối quảng cáo đáng tin cậy. Bạn nên sử dụng một trong những đối tác đã liệt kê phía trên để đảm bảo thành công, vì họ cung cấp đầy đủ các hướng dẫn tích hợp dành riêng cho Unity. Nếu bạn chọn một đối tác khác, Unity khuyên bạn nên xác nhận rằng họ có tài nguyên tích hợp để đảm bảo khả năng tương thích với Unity Ads. 

#### Khi chọn nhà cung cấp phân phối quảng cáo, có cần phải xem xét bất kỳ vấn đề hiệu suất nào không?
Unity khuyên bạn nên tích hợp với đối tác phân phối quảng cáo nguồn mở, cung cấp bộ điều hợp SDK có thể tùy chỉnh. Điều này đảm bảo bên dàn xếp và nguồn quảng cáo (Unity) có sự chênh lệch dữ liệu tối thiểu và mang lại kết quả tốt hơn. 

#### Tôi có cần Unity Ads SDK để chạy Unity Ads trong hệ thống phân phối quảng cáo không?
Có. Để đối tác dàn xếp của bạn gọi mạng Unity, bạn cần cài đặt SDK Kiếm tiền của Unity. Để biết thêm thông tin về cách thực hiện việc này, tham khảo tài liệu [Bắt đầu] (https://unityads.unity3d.com/help/monetization/getting-started)Kiếm tiền từ Unity. Bạn có thể tải xuống và nhập SDK mới nhất cho nền tảng của mình tại đây:

* [Unity (C#)](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)
* [iOS (Objective-C)](https://github.com/Unity-Technologies/unity-ads-ios)
* [Android (Java)](https://github.com/Unity-Technologies/unity-ads-android/releases)

#### Tôi có thể chạy Unity Ads song song với nền tảng phân phối quảng cáo của mình không?
Bạn có thể chạy Unity ads tách biệt với nền tảng phân phối quảng cáo của mình. Nếu trò chơi của bạn được tạo bằng Unity, bạn có thể tải xuống gói Tài sản từ [Cửa hàng tài sản Unity](https://assetstore.unity.com/packages/add-ons/services/unity-monetization-3-0-66123). Nếu trò chơi của bạn không được tạo bằng Unity, bạn có thể tải xuống SDK cho [iOS] (https://github.com/Unity-Technologies/unity-ads-ios)hoặc [Android] (https://github.com/Unity-Technologies/unity-ads-android/releases)và truy cập tất cả các tính năng tương tự. Để khám phá những gì được bao gồm trong SDK Kiếm tiền của Unity 3.0, hãy đọc [bài đăng trên Blog Unity] này(https://blogs.unity3d.com/2018/10/19/revolutionizing-how-game-developers-monetize-with-unity-monetization-sdk-3-0/).

**Lưu ý**: Khi thực hiện việc này, bạn không nên sử dụng bộ [điều hợp mua hàng phân phối quảng cáo ](#using-iap-promo-in-mediation), vì nó sẽ tạo ra xung đột. 

#### Nếu tôi chạy Unity Ads thông qua đối tác phân phối quảng cáo, tôi có thể vẫn tận dụng tất cả các tính năng của SDK Kiếm tiền từ Unity không?
Gần như tất cả các tính năng của SDK Kiếm tiền đều tương thích với hệ thống phân phối quảng cáo. Tuy nhiên, tính năng kiếm tiền tiên tiến nhất của nó, [Vị trí Cá nhân hóa](https://unity.com/solutions/mobile-business/monetize-your-game/personalized-placements), hoạt động tốt nhất khi tất cả các điểm tiếp xúc quảng cáo chạy qua Unity. Điều này là do Vị trí Cá nhân hóa kết hợp với quảng cáo của bạn và hệ thống doanh thu mua hàng trong ứng dụng thông qua cách đưa ra quyết định phân phát tự động, dựa trên trình phát dự đoán cao nhất LTV của thuật toán máy học Unity.    

#### Tôi có thể đặt Unity Ads ở nhiều vị trí trong nền tảng phân phối quảng cáo của mình không?
Có. Bạn có thể tích hợp Unity Ads vào nhiều mức giá trong mô hình thác nước của mình.
Thu nhập của tôi có dựa trên những con số do Unity hoặc đối tác phân phối quảng cáo của tôi báo cáo không?
Mọi thu nhập được tạo ra thông qua Unity Ads đều dựa trên các số hóa đơn được báo cáo của Unity. Mặc dù không được có sự khác biệt đáng kể giữa con số của Unity và của bên đối tác phân phối quảng cáo, nhưng việc sử dụng đối tác dàn xếp nguồn mở sẽ giúp đảm bảo hai nguồn thông tin trùng khớp nhất có thể.
