/\*  
Tiêu đề: app-ads.txt support  
Sort: 7  
\*/

LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu bảng điều khiển tập trung hợp nhất mới. Tham khảo [Hướng dẫn sử dụng bảng điều khiển mới] (https://unityads.unity3d.com/help/The-New-Dashboard)để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới. 

## Tổng quan
app-ads.txt là một ý tưởng [IAB](https://www.iab.com/) để chống gian lận và tạo ra tính minh bạch trong hệ sinh thái quảng cáo. Các nhà phát triển ứng dụng lưu trữ tệp _app-ads.txt_ trên trang web của họ, liệt kê những người bán được ủy quyền của nhà phát triển. Các nhà quảng cáo thương hiệu và nền tảng dành cho người mua (DSP) thu thập tệp và tham chiếu chéo tệp khi họ mua khoảng không quảng cáo theo chương trình thông qua trao đổi, nền tảng dành cho bên cung cấp (SSP) và mạng lưới quảng cáo để xác minh tính hợp pháp của những người bán mà họ đã mua khoảng không ứng dụng. 

Mặc dù việc triển khai app-ads.txt là không bắt buộc nhưng nếu không thực hiện, các nhà phát triển sẽ mất một lượng doanh thu đáng kể. DSP sử dụng tệp này để nắm bắt chuỗi cung ứng hàng tồn kho mà họ đang mua. Một số DSP sẽ chỉ mua từ các nhà phát triển đã triển khai chính xác tệp này. Việc khai báo đúng người bán được ủy quyền của các nhà phát triển sẽ giúp các nhà quảng cáo giảm đáng kể nguy cơ mua phải khoảng không quảng cáo giả mạo, theo thời gian các nhà phát triển chất lượng sẽ thu được nhiều doanh thu quảng cáo hơn. 

**Quan trọng**: Việc triển khai app-ads.txt là bắt buộc đối với các nhà phát hành hiển thị quảng cáo banner. Ngược lại sẽ dẫn đến nhu cầu banner giảm đáng kể.

Để biết thêm thông tin, hãy đọc [thông số IAB Teach Lab] (https://iabtechlab.com/wp-content/uploads/2019/03/app-ads.txt-v1.0-final-.pdf)và blog của Unity về [nâng cao chất lượng khoảng không quảng cáo](https://blogs.unity3d.com/2019/09/06/elevating-inventory-quality-app-ads-txt-and-open-measurement/).

## Triển khai
Unity cung cấp danh sách những người bán được chấp thuận, giúp bạn dễ dàng triển khai thông số kỹ thuật này cho trò chơi của mình. Xem ảnh chụp màn hình phía dưới.

1. Từ [Bảng điều khiển Hoạt động](https://operate.dashboard.unity3d.com), chọn **Cài đặt**, sau đó kéo đến phần **app-ads.txt**. 
2. Sao chép danh sách người bán từ bảng điều khiển.
3. Nếu bạn đã có tệp _app-ads.txt_, hãy thêm danh sách vừa sao chép vào tệp hiện có của bạn. Nếu chưa có, hãy tạo tệp mới và lưu lại với tên _app-ads.txt_, sau đó thêm danh sách đã sao chép vào tệp vừa tạo.
3. Đặt tệp _app-ads.txt_ vào thư mục gốc của trang web nhà phát triển của bạn (trang web bạn đã xác định trong trường "trang web nhà phát triển" trên các cửa hàng lưu trữ ứng dụng của bạn).

![cài đặt app-ads.txt trong bảng điều khiển Hoạt động.](https://github.com/Applifier/unity-ads/wiki/resources/AppAdsTxt.png)

**Quan trọng**: Danh sách này có thể thay đổi theo thời gian. Vui lòng kiểm tra trang cài đặt hàng tháng hoặc bất cứ khi nào bạn được thông báo.

## Các câu hỏi thường gặp
#### Đây có phải một yếu tố mới? Điểm khác biệt với ads.txt là gì?
app-ads.txt dành riêng cho các ứng dụng trên thiết bị di động. Nó cung cấp chức năng tương tự như [ads.txt](https://iabtechlab.com/ads-txt/), nhưng nằm trên trang web của nhà phát triển.

#### Việc này nhằm giải quyết vấn đề gì?
app-ads.txt bảo vệ nhà quảng cáo khỏi việc mua lưu lượng truy cập không hợp lệ hoặc gian lận và bảo vệ nhà phát hành không bị mất doanh thu do các nguồn độc hại chặn nhu cầu của họ.

#### Tại sao nhà phát hành nên sử dụng app-ads.txt?
Trong tương lai, một số nhà quảng cáo Thương hiệu lớn và DSP sẽ chỉ mua khoảng không quảng cáo từ các kho được ủy quyền, tạo động lực mạnh mẽ cho các nhà phát hành sử dụng app-ads.txt. Để đón đầu sự thay đổi này trong ngành và tránh bỏ phí doanh thu, Unity khuyên bạn nên thực hiện điều này càng sớm càng tốt.

#### Ý kiến của Unity về app-ads.txt là gì?
Unity hoàn toàn ủng hộ sáng kiến ​​này vì giúp chống gian lận và tạo ra sự minh bạch hơn cho quảng cáo di động. Khi các nhà phát triển ứng dụng thực hiện điều này sẽ thu hút nhiều nhà quảng cáo cao cấp hơn và đẩy mạnh doanh thu.

#### Tại sao nhà quảng cáo nên sử dụng app-ads.txt?
Giống như tệp ads.txt dành cho trang web, tệp này cung cấp cho các nhà quảng cáo sự đảm bảo cao hơn rằng họ đang mua các lần hiển thị hợp pháp từ những người bán lại được ủy quyền.