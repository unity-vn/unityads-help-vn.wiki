/*
Tiêu đề: Vị trí
Phân loại: 2
*/

LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu Bảng điều khiển tập trung hợp nhất mới. Tham khảo [Hướng dẫn sử dụng bảng điều khiển mới](https://unityads.unity3d.com/help/The-New-Dashboard) để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới.

## Tổng quan
__Vị trí__ là các sự kiện được kích hoạt trong trò chơi của bạn có hiển thị nội dung kiếm tiền. Trong hướng dẫn này, bạn sẽ học cách thiết lập, triển khai và cá nhân hóa Vị trí đặt quảng cáo. 

## Quản lý Vị trí đặt quảng cáo
Quản lý Vị trí đặt quảng cáo trên trang Kiếm tiền:

1. Từ thẻ **Kiếm tiền** của bảng điều khiển, nhấn vào Khám phá. 
![Bảng điều khiển mới](https://github.com/Applifier/unity-ads/wiki/monetization/mz-button-new.png)

Trang Kiếm tiền xuất hiện. 

2. Nhấn vào **Dự án** rồi nhập tên dự án trong thanh tìm kiếm để tìm dự án bạn muốn. (Lưu ý rằng sau khi tham gia dự án, bạn có thể chuyển sang các dự án khác từ menu trên cùng.

3. Mở rộng trình đơn Kiếm tiền, sau đó chọn **Vị trí** hoặc **Quản lý Vị trí**. 

![Menu kiếm tiền mới](https://github.com/Applifier/unity-ads/wiki/monetization/mz-placements-menu.png)

## Tạo Vị trí mới
Để tạo __Vị trí__ mới, nhấn vào **Vị trí** từ menu Kiếm tiền trên trang Kiếm tiền. 

* Nhấn vào biểu tượng để xem video hoặc video có thưởng để sửa thông tin về từng loại. 
* Nhấn vào thiết bị để thay đổi loại lựa chọn vị trí xuất hiện theo mặc định. 
* Nhấn vào **THÊM VỊ TRÍ** để bắt đầu thêm thông tin về vị trí mới. 

![Kiểu vị trí mới](https://github.com/Applifier/unity-ads/wiki/monetization/placements-manag-border.png)

**Tên Vị trí** mà bạn chỉ định tự động tạo ra __ID Vị trí__ mà bạn gọi trong khi thực hiện mã của mình. Hãy lưu ý rằng bạn có thể thay đổi tên Vị trí sau, nhưng khi tạo Vị trí, bạn không thể thay đổi ID tương ứng.

### Kiểu vị trí
Khi tạo Vị trí mới, bạn phải xác định kiểu của vị trí đó:

* Chọn **Không tặng thưởng** để hiển thị quảng cáo __xen kẽ__ cơ bản hoặc nội dung khuyến mại. Vị trí không tặng thưởng cho phép người chơi bỏ qua quảng cáo sau một khoảng thời gian nhất định.
* Chọn **Có tặng thưởng** cho phép người chơi chọn tham gia xem quảng cáo để đổi lấy các ưu đãi. Vị trí có thưởng không cho phép người chơi bỏ qua quảng cáo.
* Lựa chọn __Banner__ để tạo Vị trí đặt Banner quảng cáo chuyên dụng. 

**Lưu ý**: Loại Vị trí Cá nhân hóa không còn khả dụng. Để biết thêm thông tin, hãy xem phần [Câu hỏi thường gặp](https://unityads.unity3d.com/help/resources/monetization-faq#why-are-personalized-placements-and-iap-promo-being-deprecated-).

Mỗi Dự án sử dụng Unity Ads gồm hai __Vị trí__ mặc định để thuận tiện cho bạn:
* ‘`video`’ là Vị trí không có thưởng dành cho các định dạng __Video quảng cáo__ và __Quảng cáo tương tác__, cho phép người dùng bỏ qua quảng cáo sau 5 giây.
* ‘`rewardedVideo`’ là Vị trí có thưởng dành cho các định dạng __Video quảng cáo__ và __Quảng cáo tương tác__ nhưng không cho phép bỏ qua.

[Hướng dẫn cách tốt nhất](https://unityads.unity3d.com/help/resources/best-practices) của chúng tôi cung cấp ví dụ về việc triển khai hiệu quả các vị trí đặt quảng cáo. 

Nhấn vào **TẠO VỊ TRÍ MỚI** để thiết lập các cài đặt của Vị trí.

### Cài đặt vị trí
Bạn có thể chỉnh sửa Cài đặt vị trí bất kỳ lúc nào bằng cách chọn Vị trí mong muốn từ menu **Vị trí** trên bảng điều khiển. Hãy sử dụng menu Nền tảng thả xuống ở góc bên phải để xác định các Cài đặt vị trí sau đây cho từng nền tảng riêng biệt.

#### Cài đặt nội dung
Những cài đặt này áp dụng cho nội dung mà bạn đặt lên trên Vị trí của mình.

![Menu cấu hình vị trí](https://github.com/Applifier/unity-ads/wiki/monetization/PlacementsContentSettings.png)

| **Cài đặt** | **Mô tả** |
| :---------- | :-------------- |
| Kiểu nội dung | Chọn **Quảng cáo**, **IAP Promo** hoặc cả hai.<br><br>Nếu bật **Quảng cáo**, bạn có thể chọn các định dạng sau để hiển thị:<br><br><ul><li>__Video quảng cáo__ là loại quảng cáo video toàn màn hình.</li><li>__Quảng cáo hiển thị__ là ảnh tĩnh toàn màn hình.</li><li>__Quảng cáo tương tác__ là loại quảng cáo tương tác toàn màn hình.</li></ul><br>Nếu bật __IAP Promo__ thì bạn có thể liên kết các Promo với Vị trí<br>**Lưu ý**: IAP Promo là tính năng ngưng hoạt động, sẽ không còn hỗ trợ trong tương lai. |
| Cho phép Bỏ qua | Nhấn vào biểu tượng Sửa để xác định số giây người dùng phải chờ để có thể bỏ qua quảng cáo trong Vị trí này.<br><br>**Gợi ý**: Để chạy [__quảng cáo có thưởng__](https://unityads.unity3d.com/help/resources/best-practices#rewarded-ads) trong Vị trí của bạn, hãy đặt tùy chọn này thành **Không** để người dùng không thể bỏ qua video. |

#### Cài đặt chung
Những cài đặt này áp dụng cho hành vi của chính Vị trí đó.

![Menu cấu hình vị trí](https://github.com/Applifier/unity-ads/wiki/monetization/PlacementsGeneralSettings.png)

| **Cài đặt** | **Mô tả** |
| :---------- | :-------------- |
| **ID Vị trí** | Mã định danh duy nhất để tham chiếu khi triển khai mã của bạn. Sau khi tạo Vị trí, bạn sẽ không thể thay đổi ID tương ứng của Vị trí đó nữa. |
| **Trạng thái** | Theo mặc định, trạng thái của Vị trí mới** là** Bật. Nhấp vào biểu tượng chỉnh sửa, sau đó bỏ chọn **Bật Vị trí** và nhấn vào **LƯU** để thay đổi trạng thái thành **Tắt**. Vị trí bị tắt sẽ không hiển thị nội dung kiếm tiền. | 
| **Tên vị trí** | Nhấn vào biểu tượng chỉnh sửa để đổi Tên vị trí. Việc thay đổi cài đặt này sẽ không ảnh hưởng đến ID Vị trí.<br><br>**Lưu ý**: Bảng điều khiển Nhà phát triển hiện không hỗ trợ [Quảng cáo AR](https://unityads.unity3d.com/help/monetization/content-types#ar-ads-integration) tự chạy hoặc [Quảng cáo chéo](https://unityads.unity3d.com/help/monetization/content-types#cross-promotion-guide) trong Vị trí.
| **Tắt âm** | Theo thiết lập mặc định, quảng cáo cho Vị trí mới không được tắt âm. Nếu bạn muốn tắt âm mặc định cho quảng cáo trong Vị trí này, hãy nhấn vào biểu tượng Sửa, sau đó đánh dấu chọn **Tắt âm**. |

## Triển khai Vị trí trong trò chơi
Triển khai Vị trí trong trò chơi của bạn là một quy trình 3 bước:

1. Hãy khởi chạy SDK Unity Ads thật sớm trong vòng đời hoạt động của trò chơi, tốt nhất là khi ra mắt. Unity khuyên bạn nên sử dụng SDK mới nhất (3.0+). 
2. Trong mã của bạn, hãy kiểm tra xem Nội dung vị trí đã sẵn sàng hiển thị thông qua Vị trí cụ thể của bạn hay chưa.
3. Truy xuất nội dung có sẵn và hiển thị.

Để xem hướng dẫn tích hợp mã toàn diện, hãy đọc tài liệu về nền tảng phát triển của bạn:

* [Nhà phát triển Unity (C#)](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [Nhà phát triển iOS (Objective-C)](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Nhà phát triển Android (Java)](https://unityads.unity3d.com/help/android/integration-guide-android)