/*
Tiêu đề: Yêu cầu đặt giá
Mô tả: Các thông số kỹ thuật để tích hợp sàn giao dịch Đấu giá Thống nhất
Phân loại: 3
*/

## Tổng quan
Khi Unity nhận được yêu cầu quảng cáo, phiên Đấu giá Hợp nhất sẽ gửi yêu cầu đặt giá đến tất cả các bên đặt giá tiềm năng, bao gồm dữ liệu sử dụng cho quảng cáo cá nhân hóa trong trường hợp người dùng không hạn chế sử dụng dữ liệu này (xem tài liệu về [quyền riêng tư với dữ liệu](https://unityads.unity3d.com/help/programmatic/data-privacy)). 

**Lưu ý**: Điểm cuối của bạn phải hỗ trợ giao thức `HTTPS` để nhận yêu cầu đặt giá. 

Unity hỗ trợ định dạng JavaScript Object Notation (JSON) cho dữ liệu yêu cầu đặt giá. Kiểu mime cho đại diện JSON chuẩn là `application/json` và được xác định trong trường tiêu đề HTTP dưới dạng: 

`contentType: application/json`
 
Unity gửi tập tin nén gzip Chấp nhận-Mã hóa và chân thành khuyên bạn nên nén dữ liệu cho phản hồi này. Để biết thêm thông tin, hãy xem mục **2.4 Mã hóa dữ liệu** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

**Lưu ý**: Unity sẽ chuyển giao từng thuộc tính phản hồi giá sau đây nếu có, trừ khi được ghi chú khác trong cột mô tả.  

## đối tượng yêu cầu 
Nhóm đối tượng mô tả yêu cầu đặt giá. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---|
| `id` | chuỗi | `"id": "bcaIDT1Nbv0zU8mn9tXQ6j"` | ID do Unity tạo. ID này phải được trả về trong [đối tượng Phản hồi giá](#bid-responses). |
| `imp` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `impression`\](#đối-tượng-lượt-xem). | Unity hỗ trợ một đối tượng `impression` trong mỗi yêu cầu đặt giá. |
| `pmp` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `pmp`\](#đối-tượng-lượt-xem). Để biết thêm thông tin, hãy tham khảo mục \[đối tượng \](#đối-tượng-seatbid). | Nền tảng sàn giao dịch riêng tư để bên mua và bên bán trực tiếp thỏa thuận, có thể gắn liền với lượt xem. Các thỏa thuận thực tế được biểu diễn dưới dạng một tập hợp \[đối tượng `deal`\](#đối-tượng-thỏa-thuận) |
| `app` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `app`\](#đối-tượng-ứng-dụng). | Đối tượng `app` mô tả trò chơi. |
| `device` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `device`đối tượng \](#đối-tượng-thiết-bị). | Đối tượng `device` mô tả thiết bị của người dùng. |
| `user` | đối tượng | Để biết thêm thông tin, hãy tham khảo tài liệu về [các nhóm bảo mật dữ liệu](https://unityads.unity3d.com/help/programmatic/data-privacy#user-object-extension). | Đối tượng đại diện cho người dùng thiết bị hoặc người xem quảng cáo là con người. |
| `at` | int | `"at": 2` | Loại đấu giá được sử dụng; tất cả các phiên Đấu giá Thống nhất là đấu giá theo giá cao thứ hai, vì vậy giá trị này luôn luôn là `2`. |
| `tmax` | int | `"tmax": 200` | Giá trị thời gian chờ tính bằng mili giây.<br><br>**Lưu ý**: Chúng tôi đề nghị các đối tác phản hồi trong vòng 200 ms để tránh bị rớt kết nối mạng. |
| `bcat` | tập hợp chuỗi | `"bcat": ["IAB9-9", "IAB8"]` | Danh mục đơn vị quảng cáo bị chặn, sử dụng [các ID phân loại IAB](#appendix--iab-category-mapping).<br><br>**Lưu ý**: Thuộc tính này được hỗ trợ nhưng không bắt buộc. |
| `badv` | tập hợp chuỗi | `"badv": ["blockedAdvertiser.com"]` | Danh sách các đơn vị quảng cáo, sử dụng tên miền của họ.<br><br>**Lưu ý**: Thuộc tính này được hỗ trợ nhưng không bắt buộc. |
\| `bapp` \| tập hợp chuỗi \| Danh sách các ứng dụng bị chặn bởi mã nhận dạng ứng dụng độc lập với sàn giao dịch trên nền tảng cụ thể của chúng. Trên Android, danh sách nên là gói hoặc tên gói (Ví dụ: `com.foo.mygame`). Trên iOS, danh sách này là ID dạng số.<br><br>**Lưu ý:**: Vui lòng liên hệ với Unity nếu bạn muốn chuyển giao thuộc tính này. \|
\| `source` \| đối tượng \| Để biết thêm thông tin, hãy xem mục \[đối tượng `source`\](#đối-tượng-nguồn). \| Đối tượng nguồn cung cấp dữ liệu về nguồn khoảng không quảng cáo và thực thể nào đưa ra quyết định cuối cùng.\|
\| `regs` \| đối tượng \| Để biết thêm thông tin, hãy xem tài liệu về [các nhóm quyền riêng tư với dữ liệu](https://unityads.unity3d.com/help/programmatic/data-privacy#user-object-extension). \| Đối tượng xác định bất kỳ ngành nghề, quy định pháp luật hoặc quy định quản lý của chính phủ áp dụng cho yêu cầu này. \|

## đối tượng nguồn 
Nhóm đối tượng mô tả bản chất và hành vi của thực thể là nguồn của yêu cầu đặt giá từ phía khởi nguồn là sàn giao dịch. Mục đích chính của đối tượng này là xác định việc ra quyết định sau khi đấu giá hoặc từ điểm khởi nguồn nếu bản thân sàn giao dịch không kiểm soát quyết định cuối cùng. Để biết thêm thông tin, hãy tham khảo mục **Đối tượng: Nguồn** trong [Hướng dẫn OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `pchain ` | chuỗi | `"pchain": "12abcd3456789:12345"` | Chuỗi liên tiếp ID thanh toán có chứa cú pháp nhúng được mô tả trong Giao thức ID thanh toán TAG v1.0.|
| `omidpn` | chuỗi | `"omidpn": "Unity3d"` | Mã định danh để tích hợp SDK Đo lường mở. Đây là tham số giống với tham số `name` của đối tượng Đối tác OMID. Để biết thêm thông tin, hãy tham khảo tài liệu về [Phần mở rộng OM](https://unityads.unity3d.com/help/programmatic/optimization#open-measurement-extensions). |
| `omidpv` | chuỗi | `"omidpv": "1.2.10"` | Phiên bản tích hợp của SDK Đo lường mở. Đây là `versionString`tham số giống với tham số của đối tượng Đối tác OMID. Để biết thêm thông tin, hãy tham khảo tài liệu về [Phần mở rộng OM](https://unityads.unity3d.com/help/programmatic/optimization#open-measurement-extensions). |

## đối tượng imp 
Nhóm đối tượng mô tả lượt xem quảng cáo. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `banner` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `banner`\](#đối-tượng-biểu-ngữ). | Đối tượng `banner` mô tả lượt xem hiển thị biểu ngữ.<br><br>**Lưu ý**: Thuộc tính này chỉ được chuyển giao cho quảng cáo biểu ngữ và hiển thị. |
| `displaymanager` | chuỗi | `"displaymanager": "unity sdk"` | Tên của đối tác dàn xếp quảng cáo, công nghệ SDK hoặc người chơi chịu trách nhiệm kết xuất quảng cáo đó. |
| `displaymanagerver` | chuỗi | `3001` | Phiên bản của đối tác dàn xếp quảng cáo, công nghệ SDK hoặc người chơi chịu trách nhiệm kết xuất quảng cáo đó. |
| `id` | chuỗi | `"id": "1"` | Unity hỗ trợ một đối tượng `impression` trong mỗi yêu cầu đặt giá; giá trị `id` luôn là `1`. |
| `instl` | int | `"instl": 1` | Yêu cầu quảng cáo biểu ngữ có giá trị `0`; tất cả các Vị trí khác đều là quảng cáo đan xen có  giá trị `1`. Để biết thêm thông tin, tham khảo tài liệu về [Vị trí](https://unityads.unity3d.com/help/monetization/placements). |
| `secure` | int | `"secure": 1` | Unity yêu cầu các lượt xem phải có các sản phẩm quảng cáo và chênh lệch giá `HTTPS URL` bảo mật; giá trị luôn là `1`. |
| `tagid` | chuỗi | `"tagid": "15939-video"` | Unity chuyển giao `<appID>-<adType>` dưới dạng mã định danh. |
| `video` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `video`\](#đối-tượng-video). | Đối tượng `video` mô tả một lượt xem video.<br><br>**Lưu ý**:Quảng cáo Quảng caQuảng caQuảng Thuộc tính này luôn được chuyển giao chỉ khi là video quảng cáo. |

### đối tượng video 
Một tập hợp con gồm các nhóm đối tượng `impression` mô tả lượt xem một video quảng cáo. Để biết thêm thông tin, hãy xem mục **3.2.7 Đối tượng: Video** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `api` | tập hợp int | `"api": [7]` | Hỗ trợ khung API cho lượt xem này. Giá trị của biểu`7` thị khả năng hỗ trợ Đo lường mở (Open Measurement - OM). Để biết thêm thông tin, hãy tham khảo tài liệu về [Phần mở rộng OM](https://unityads.unity3d.com/help/programmatic/optimization#open-measurement-extensions). | 
| `battr` | tập hợp int | `"battr": [ 1, 3, 5, 6, 8, 9, 13]` | Các thuộc tính quảng cáo bị chặn. Để biết danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.3 Thuộc tính của quảng cáo** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Lưu ý**: Chính sách của Unity là chặn các thuộc tính sau theo mặc định:<br><br><ul><li>`[1]` Quảng cáo âm thanh (tự động phát)</li><li>`[3]` Có thể mở rộng (tự động)</li><li>`[5]` Có thể mở rộng (người dùng khởi chạy - di chuột lên hình)</li><li>`[6]` Quảng cáo video trong banner (tự động phát)</li><li>`[8]` Bật lên (VD: Ở trên, Ở dưới hoặc Khi thoát)</li><li>`[9]` Hình ảnh khêu gợi hoặc kích thích</li><li>`[13]` Tương tác với người dùng (VD: trò chơi nhúng)</li></ul> |
| `h` | int | `"h": 600` | Chiều cao của trình phát video tính bằng pixel độc lập trên thiết bị ([DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)). |
| `maxduration` | int | `"maxduration": 30` | Thời gian tối đa của video quảng cáo tính bằng giây; giá trị này luôn là `30`. |
| `mimes` | tập hợp chuỗi | `"Mimes": ["video/mp4"]` | Hỗ trợ các kiểu mime nội dung; giá trị này hiện luôn là `["video/mp4"]`. |
| `minduration` | int | `"minduration": 5` | Thời gian tối thiểu của video quảng cáo tính bằng giây; giá trị này luôn là `5`. |
| `pos` | int | `"pos": 7` | Vị trí video; Khoảng không quảng cáo của Unity Ads luôn được thiết lập toàn màn hình (`7`). Để xem danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.4 Vị trí Video** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf). |
| `protocols` | tập hợp int | `"protocols": [2, 3, 5, 6]` | Tập hợp giao thức video được hỗ trợ. Để biết danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.8 Giao thức** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Lưu ý**: Unity hỗ trợ toàn diện VAST 2.0 (`2`) và VAST 2.0 Wrapper (`5`) và có thể hỗ trợ một số tính năng của VAST 3.0 (`3`) và VAST 3.0 Wrapper (`6`). Vui lòng liên hệ với chuyên viên quản lý tài khoản của bạn để biết chi tiết. |
| `w` | int | `"w": 1024` | Chiều rộng của trình phát video tính bằng pixel độc lập trên thiết bị ([DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)). |

### đối tượng biểu ngữ 
Một tập hợp con gồm các nhóm đối tượng `impression` mô tả một lượt xem quảng cáo biểu ngữ. Để biết thêm thông tin, hãy xem mục **3.2.6 Biểu ngữ** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `api` | tập hợp int | `"api": [5]` | Các đơn vị phát hành có hỗ trợ khung API; Unity hỗ trợ MRAID 2.0 (`5`). Để biết danh sách các giá trị được hỗ trợ, hãy xem bảng **5.1 Khung API** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf). |
| `battr` | tập hợp int | `"battr": [ 1, 3, 5, 6, 8, 9]` | Các thuộc tính quảng cáo bị chặn. Để biết danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.3 Thuộc tính của quảng cáo trong** [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Lưu ý**: Chính sách của Unity là chặn các thuộc tính sau theo mặc định:<br><br><ul><li>`[1]` Quảng cáo âm thanh (tự động phát)</li><li>`[3]` Có thể mở rộng (tự động)</li><li>`[5]` Có thể mở rộng (người dùng khởi chạy - di chuột lên hình)</li><li>`[6]` Quảng cáo video trong banner (tự động phát)</li><li>`[8]` Bật lên (VD: Ở trên, Ở dưới hoặc Khi thoát)</li><li>`[9]` Hình ảnh khêu gợi hoặc kích thích</li></ul> |
| `format` | tập hợp đối tượng | `"format": [{"w": 728, "h": 90}]` | Tập hợp đối tượng `format` biểu thị các kích thước biểu ngữ và hiển thị được hỗ trợ. <br><br>Các kích thước hỗ trợ định dạng quảng cáo biểu ngữ:<br><br><ul><li>320x50</li><li>468x60</li></li><li>728x90</li></ul> Các kích thước hỗ trợ định dạng quảng cáo hiển thị:<br><br><ul><li>250x300</li><li>300x250</li><li>320x480</li><li>1024x768</li></ul>
||||**Lưu ý**: Đối tượng `imp.banner` chỉ được chuyển giao cho yêu cầu biểu ngữ và hiển thị. Nếu không xác định định dạng, các kích thước sẽ mặc định là `imp.banner.h` và `imp.banner.w`. Nếu không xác định định dạng biểu ngữ, các kích thước sẽ mặc định là `h` và `w`. Nếu bạn có câu hỏi về các kích thước hỗ trợ khác nhau, vui lòng liên hệ với Unity. |
| `h` | int | `"h": 320`  | Chiều cao hiển thị biểu ngữ tính bằng pixel độc lập trên thiết bị ([DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)). |
| `pos` | int | `"pos": 7` | Vị trí quảng cáo. Để xem danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.4 Vị trí quảng cáo** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf). |
| `w` | int | `"w": 480` | Chiều rộng hiển thị biểu ngữ tính bằng pixel độc lập trên thiết bị [(DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)). |

## đối tượng pmp 
Nhóm đối tượng mô tả các thuộc tính sàn giao dịch riêng tư để bên mua và bên bán thỏa thuận trực tiếp, có thể gắn với lượt xem. Để biết thêm thông tin, hãy xem mục **3.2.11 Đối tượng: Pmp** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `deals`| tập hợp đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `deal`\](#đối-tượng-thỏa-thuận). | Tập hợp các đối tượng `deal` thể hiện các thỏa thuận cụ thể áp dụng cho lượt xem này. |
| `private_auction` | int | `"private_auction": 0` | Chỉ báo điều kiện đấu giá cho các suất được đặt tên trong \[đối tượng `deal`\](#đối-tượng-thỏa-thuận):<br><br><ul><li>`0` (mặc định; mọi giá đều được chấp nhận)</li><li>`1` (các mức giá bị hạn chế theo các thỏa thuận đã ghi rõ và các điều khoản trong đó)</li></ul> |

## đối tượng thỏa thuận 
Nhóm đối tượng mô tả một thỏa thuận cụ thể được thiết lập để ưu tiên giữa bên mua và bên bán. Sự tồn tại của thỏa thuận biểu thị rằng có sẵn lượt xem theo các điều khoản của thỏa thuận đó. Để biết thêm thông tin, hãy xem mục **3.2.11 Đối tượng: Thỏa thuận** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `at` | int | `"at": 3` | Kiểu đấu giá ưu tiên không bắt buộc trong yêu cầu đặt giá:<br><br><ul><li>`1`(Giá đầu tiên)</li><li>`2` (Thêm giá thứ hai)</li><li>`3` (giá trị được chuyển giao trong `bidfloor` được chấp thuận theo giá thỏa thuận).</li></ul> |
| `id` | chuỗi | `"id": "abcdef12345"` | Mã định danh duy nhất cho thỏa thuận trực tiếp. |
| `wadomain` | tập hợp chuỗi | `"wadomain": ["advertiser1.com", "advertiser2.com"]` | Tập hợp các tên miền của đơn vị quảng cáo được chấp nhận đặt giá cho thỏa thuận này. Bỏ trống nghĩa là không hạn chế đơn vị quảng cáo. |

## đối tượng ứng dụng 
Nhóm đối tượng mô tả ứng dụng tạo yêu cầu quảng cáo. Để biết thêm thông tin, hãy xem mục **3.2.14 Đối tượng: Ứng dụng** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `bundle` | chuỗi | Ví dụ của Google:<br><br>`"bundle": "com.unityexample.game"`<br><br>Ví dụ của Apple:<br><br>`"1198634425"` | Gói ứng dụng hoặc tên gói, dự kiến là duy nhất trên toàn bộ sàn giao dịch.<br><br><ul><li>Ứng dụng **Android** chuyển giao Bundle ID.</li><li>Ứng dụng **iOS** chuyển giao Bundle ID hoặc Store ID.</li></ul>**Lưu ý**: Thuộc tính này có thể không được chuyển giao trong trường hợp các thỏa thuận theo hợp đồng với đơn vị phát hành nghiêm cấm. |
| `id` | chuỗi | `"id": "a1b2c3d4e5f6g7h8i9j0123456789abc"` | ID ứng dụng trên từng sàn giao dịch. |
| `name` | chuỗi | `"name": "Trash Dash"` | Tên ứng dụng.<br><br>**Lưu ý**: Thuộc tính này có thể không được chuyển giao trong trường hợp các thỏa thuận theo hợp đồng với đơn vị phát hành nghiêm cấm. |
| `publisher` | chuỗi | `"publisher": "ExamplePublisher"` | ID đơn vị phát hành trên từng sàn giao dịch. |
| `storeurl` | chuỗi | `"storeurl":` `"https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8"` | URL cửa hàng ứng dụng cho ứng dụng đã cài đặt (để tuân thủ [QAG](https://archive.iab.com/iab.atlasworks.com/QAGInitiative/overview.html) 1.5).<br><br>**Lưu ý**: Thuộc tính này được hỗ trợ nhưng không bắt buộc. |

## đối tượng thiết bị 
Nhóm đối tượng mô tả thiết bị của người dùng cuối. Để biết thêm thông tin, hãy xem mục **3.2.18 Đối tượng: Thiết bị** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `connectiontype` | int | `"connectiontype": 1` | Kiểu kết nối mạng. Để xem danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.22 Kiểu kết nối** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Lưu ý: **Thuộc tính này được hỗ trợ nhưng không bắt buộc. |
| `devicetype` | int | `"devicetype": 4` | Kiểu thiết bị chung. Để xem danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.21 Kiểu thiết bị** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>Vui lòng lưu ý rằng tính năng tách biệt giữa điện thoại và máy tính bảng đã ra mắt trong phiên bản OpenRTB 2.2:<br><br><ul><li>`1` biểu thị thiết bị Điện thoại hoặc Máy tính bảng.</li><li>`4` chỉ định một chiếc điện thoại.</li><li>`5` chỉ định một chiếc máy tính bảng.</li></ul>Để đảm bảo độ chính xác, Unity sử dụng `4` và `5` bất cứ khi nào có thể. Khi có mặt các loại thiết bị khác nhau, vui lòng chọn một trong hai loại. |
| `geo` | đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `geo`\](#đối-tượng-vị). | Địa điểm của thiết bị (giả định là địa điểm hiện tại của người dùng). |
| `hwv` | chuỗi | `"hwv": "samsung SM-J200H"` | Phiên bản phần cứng của thiết bị. |
| `ifa` | chuỗi | `"ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m"` | ID Quảng cáo Android (AID) hoặc Mã định danh iOS cho Đơn vị Quảng cáo (IFA/IDFA) phê duyệt cho đơn vị quảng cáo sử dụng trong hàm clear (không phải hàm băm).<br><br>**Lưu ý**: Trường này bị xóa khi buộc phải [tuân thủ COPPA hoặc GDPR](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| `ip` | chuỗi | `"ip": "12.34.5.6"` | Địa chỉ IP thiết bị.<br><br>**Lưu ý**: Trường này bị ẩn khi buộc phải [tuân thủ COPPA hoặc GDPR](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| `language` | chuỗi | `"language": "en"` | Ngôn ngữ trình duyệt, sử dụng các mã [ISO-639-1-alpha-2](https://en.wikipedia.org/wiki/ISO_639-1) |
| `lmt` | int | `"lmt": 0` | Tín hiệu "Theo dõi Quảng cáo Giới hạn" được xác nhận về mặt thương mại (VD: iOS hoặc Android).<br><br><ul><li>`0` biểu thị việc theo dõi không bị hạn chế.</li><li>`1` biểu thị việc theo dõi phải bị hạn chế theo các hướng dẫn thương mại. Thuộc tính này luôn được chuyển giao khi được đặt là `1`. |
| `make` | chuỗi | `"make": "Apple"` | Nhà sản xuất thiết bị. |
| `model` | chuỗi | `"model": "iPhone7,2"` | Mẫu thiết bị. |
| `os` | chuỗi | `"os": "ios"` | Hệ điều hành thiết bị. |
| `osv` | chuỗi | `"osv": "3.1.2"` | Phiên bản hệ điều hành thiết bị. |
| `ua` | chuỗi | `"ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 10_0 like Mac OS X)` `AppleWebKit/602.1.50 (KHTML, like Gecko) Mobile/14A345"` | Chuỗi tác nhân người dùng trình duyệt web. |


## Ví dụ về yêu cầu đặt giá 
### Yêu cầu đặt giá VAST 
```
{ 
    "id": "bcaIDT1Nbv0zU8mn9tXQ6j", 
    "at": 2, 
    "tmax": 200, 
    "source": {
        "pchain": "12abcd3456789:12345"
        "omidpn": "Unity3d",
        "omidpv": "1.2.10"
    },
    "imp": [{ 
        "id": "1", 
        "secure": 1, 
        "instl": 1, 
        "tagid": "15939-video", 
        "video": { 
            "mimes": [
                "video/mp4" 
            ], 
            "minduration": 15, 
            "maxduration": 30, 
            "protocols": [2, 3, 5, 6], 
            "pos": 7, 
            "battr": [1, 3, 5, 6, 8, 9, 13], 
            "w": 1024, 
            "h": 600,
            "api": [7] 
        } 
    }], 
    "app": { 
        "id": "1", 
        "bundle": "com.unity3d.ads.example", 
        "name": "Unity Mobile Game", 
        "storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m", 
        "make": "Apple", 
        "model": "iPhone", 
        "ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 10_0 like Mac OS X) AppleWebKit/602.1.50 (KHTML, like Gecko) Mobile/14A345", 
        "os": "ios", 
        "ip": "12.34.5.6", 
        "devicetype": 4, 
        "carrier": "Apple", 
        "osv": "10.1", 
        "hwv": "iphone6", 
        "geo": { 
            "lat": 55.5492, 
            "lon": 59.0456, 
            "country": "USA", 
            "city": "San Francisco", 
            "type": 2, 
            "utcoffset": 180 
        }, 
        "connectiontype": 3, 
        "language": "en", 
        "h": 1184, 
        "w": 768 
    }, 
    "regs": { 
        "coppa": 0 
    }, 
    "ext": {} 
}
``` 

### Yêu cầu đặt giá MRAID (có thể tương tác) 
```
{ 
    "id": "abcIDT1Def0zU8mn9gHI6j", 
    "source": {
        "pchain": "12abcd3456789:12345"
    },
    "imp": [{ 
        "id": "1", 
     	"banner": { 
    	    "w": 1024, 
       	    "h": 768, 
       	    "battr": [1, 3, 5, 6, 8, 9], 
       	    "pos": 7, 
       	    "api": [5] 
    	}, 
    	"instl": 1, 
    	"tagid": "com.unity-game.trashdash-m3-ios-display", 
    	"secure": 1 
   }], 
    "app": { 
        "id": "a1b2c3d4e5f6g7h8i9j0123456789abc", 
        "name": "Example Game", 
        "bundle": "com.unity.examplegame", 
        "storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m", 
   	"ua": "Mozilla/5.0 (iPad; CPU OS 11_2_2 like Mac OS X) AppleWebKit/604.4.7 (KHTML, like Gecko) Mobile/15C202", 
   	"geo": { 
     	    "lat": 55.5492, 
     	    "lon": 59.0456, 
     	    "country": "USA", 
     	    "city": "San Francisco", 
     	    "type": 2, 
     	    "utcoffset": 180 
        }, 
   	"ip": "12.34.5.6", 
   	"devicetype": 5, 
   	"model": "iPad5,3", 
   	"os": "ios", 
   	"osv": "11.2.2", 
   	"hwv": "iPad Air 2 (Wi-Fi)", 
   	"h": 768, 
   	"w": 1024, 
   	"language": "en", 
   	"connectiontype": 2 
    }, 
    "at": 2, 
    "tmax": 200, 
    "regs": {}, 
    "ext": {} 
} 
```
 
### Yêu cầu đặt giá MRAID (không thể tương tác) 
```
{ 
    "id": "ApJv9QAmN3FJjEcTtFDtW3", 
    "imp": [{ 
	"id": "1", 
    	"banner": { 
       	    "w": 480, 
       	    "h": 320, 
       	    "battr": [1, 3, 5, 6, 8, 9, 13], 
       	    "pos": 7 
     	}, 
     	"instl": 1, 
     	"tagid": "com.pixel.gun3d-display", 
     	"secure": 1 
    }], 
    "app": { 
    	"id": "1", 
    	"bundle": "com.unity3d.ads.example", 
    	"name": "Unity Mobile Game", 
    	"storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ua": "Mozilla/5.0 (Linux; Android 5.1.1; SM-J200H Build/LMY48B; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/64.0.3282.137 Mobile Safari/537.36", 
   	"geo": { 
     	    "lat": 55.5492, 
     	    "lon": 59.0456, 
     	    "country": "USA", 
     	    "city": "San Francisco", 
     	    "type": 2, 
     	    "utcoffset": 180 
   	}, 
	"source": {
     	    "pchain": "12abcd3456789:12345"
   	},
	"ip": "12.34.5.6", 
  	"devicetype": 4, 
   	"make": "samsung", 
   	"model": "SM-J200H", 
   	"os": "android", 
   	"osv": "5.1", 
   	"hwv": "samsung SM-J200H", 
   	"h": 540, 
   	"w": 960, 
   	"language": "ru", 
   	"carrier": "Tele2", 
   	"connectiontype": 2, 
   	"ifa": "dd92e219-68ae-43b9-bcb7-e6fb7557806e" 
    }, 
    "at": 2, 
    "tmax": 200, 
    "regs": {}, 
    "ext": {} 
} 
```

[Trở lại đầu trang](#overview)

### Phụ lục: sắp xếp danh mục IAB 
Bảng này nêu các danh mục nội dung IAB chính thức và các ID RTB của chúng được chuyển giao trong `therequest.bcat` (danh mục bị chặn) trường yêu cầu đặt giá. Bảng này cũng xếp danh mục IAB với danh mục nội dung để các đơn vị phát hành có thể lọc từ [Bảng điều khiển Nhà phát triển](https://operate.dashboard.unity3d.com/) của Unity. 

| **Danh mục Unity**| **Danh mục IAB** | **ID RTB** |
|:---|:---|:---| 
| Đồ uống có cồn | Cocktail/Bia | IAB8-5 |
| Đồ uống có cồn | Thuốc lá | IAB9-9 |
| Đồ uống có cồn | Rượu | IAB8-18 |
| Cuộc thi và Mua sắm | Phiếu mua hàng | IAB22-2 |
| Cuộc thi và Mua sắm | Mua sắm | IAB22 |
| Cuộc thi và Mua sắm | Cuộc thi & Quà lưu niệm | IAB22-1 |
| Hẹn hò và Mạng xã hội | Hẹn hò | IAB14-1 |
| Hẹn hò và Mạng xã hội | Đám cưới | IAB14-7 |
| Hẹn hò và Mạng xã hội | Hôn nhân | IAB14-4 |
| Thực phẩm | Ăn ngoài | IAB8-9 |
| Thực phẩm | Ăn chay | IAB8-17 |
| Thực phẩm | Ẩm thực Trung Hoa | IAB8-4 |
| Thực phẩm | Cà phê/Trà | IAB8-6 |
| Thực phẩm | Dị ứng thực phẩm | IAB8-10 |
| Thực phẩm | Ẩm thực Mỹ | IAB8-1 |
| Thực phẩm | Ẩm thực Nhật Bản | IAB8-14 |
| Thực phẩm | Nấu ăn Lành mạnh/Ít chất béo | IAB8-12 |
| Thực phẩm | Ẩm thực Ý | IAB8-13 |
| Thực phẩm | Cajun/Creole | IAB8-3 |
| Thực phẩm | Đồ ăn & Đồ uống | IAB8 |
| Thực phẩm | BBQ & Đồ nướng | IAB8-2 |
| Thực phẩm | Theo nền ẩm thực | IAB8-7 |
| Thực phẩm | Ẩm thực Mexico | IAB8-15 |
| Thực phẩm | Ẩm thực Pháp | IAB8-11 |
| Thực phẩm | Ăn chay thuần | IAB8-16 |
| Thực phẩm | Đồ tráng miệng & Bánh | IAB8-8 |
| Ứng dụng Tập luyện Sức khỏe | Giảm cân | IAB7-44 |
| Ứng dụng Tập luyện và Sức khỏe | Tập thể dục | IAB7-1 |
| Ứng dụng Tập luyện và Sức khỏe | Vật lý trị liệu | IAB7-36 |
| Y tế và Y khoa | Nhi khoa | IAB7-35 |
| Y tế và Y khoa | Hoảng sợ/Lo lắng | IAB7-34 |
| Y tế và Y khoa | Trầm cảm | IAB7-18 |
| Y tế và Y khoa | Rối loạn lưỡng cực | IAB7-9 |
| Y tế và Y khoa | Sức khỏe nam giới | 7-31 |
| Y tế và Y khoa | Tâm lý học/Tâm thần học | IAB7-37 |
| Y tế và Y khoa | Y học thay thế | IAB7-5 |
| Y tế và Y khoa | Cholesterol | IAB7-12 |
| Y tế và Y khoa | Tự kỷ/Rối loạn phát triển lan tỏa | IAB7-8 |
| Y tế và Y khoa | Điều trị tổng thể | IAB7-26 |
| Y tế và Y khoa | Cai thuốc lá | IAB7-41 |
| Y tế và Y khoa | Thảo dược cho sức khỏe | IAB7-25 |
| Y tế và Y khoa | Bệnh tim | IAB7-24 |
| Y tế và Y khoa | Són tiểu | IAB7-29 |
| Y tế và Y khoa | GERD/Trào ngược dạ dày | IAB7-22 |
| Y tế và Y khoa | Cảm lạnh & Cảm cúm | IAB7-15 |
| Y tế và Y khoa | Rối loạn giấc ngủ | IAB7-40 |
| Y tế và Y khoa | Sức khỏe phụ nữ | IAB7-45 |
| Y tế và Y khoa | Chăm sóc răng | IAB7-17 |
| Y tế và Y khoa | Hen suyễn | IAB7-7 |
| Y tế và Y khoa | Bệnh tuyến giáp | IAB7-43 |
| Y tế và Y khoa | Dị ứng | IAB7-4 |
| Y tế và Y khoa | Lạm dụng thuốc | IAB7-42 |
| Y tế và Y khoa | Hoảng sợ/Rối loạn lo âu | IAB7-34 |
| Y tế và Y khoa | Da liễu | IAB7-19 |
| Y tế và Y khoa | Tình dục | IAB7-39 |
| Y tế và Y khoa | Vô sinh | IAB7-30 |
| Y tế và Y khoa | Hội chứng mệt mỏi mạn tính | IAB7-13 |
| Y tế và Y khoa | Đau đầu/Đau nửa đầu | IAB7-23 |
| Y tế và Y khoa | Hội chứng ruột kích thích/Bệnh Crohn | IAB7-27 |
| Y tế và Y khoa | Dinh dưỡng | IAB7-32 |
| Y tế và Y khoa | Tiểu đường | IAB7-20 |
| Y tế và Y khoa | Ung thư | IAB7-11 |
| Y tế và Y khoa | AIDS/HIV | IAB7-3 |
| Y tế và Y khoa | Chứng động kinh | IAB7-21 |
| Y tế và Y khoa | Rối loạn tăng động giảm chú ý | IAB7-2 |
| Y tế và Y khoa | Viêm khớp | IAB7-6 |
| Y tế và Y khoa | Chỉnh hình | IAB7-33 |
| Y tế và Y khoa | Đau mạn tính | IAB7-14 |
| Y tế và Y khoa | Điếc | IAB7-16 |
| Y tế và Y khoa | Sức khỏe & Thể chất | IAB7 |
| Y tế và Y khoa | U não | IAB7-10 |
| Luật pháp, Chính phủ và Chính trị | Vấn đề pháp lý | IAB11-2 |
| Luật pháp, Chính phủ và Chính trị | Nhập cư | IAB11-1 |
| Luật pháp, Chính phủ và Chính trị | Chính trị | IAB11-4 |
| Luật pháp, Chính phủ và Chính trị | Luật pháp, Chính phủ & Chính trị | IAB11 |
| Xổ số và Đánh bạc | Đánh bạc | IAB9-7 |
| Tin tức và Thời tiết | Tin tức quốc tế | IAB12-1 |
| Tin tức và Thời tiết | Tin tức địa phương | IAB12-3 |
| Tin tức và Thời tiết | Thời tiết | IAB15-10 |
| Tin tức và Thời tiết | Tin tức quốc gia | IAB12-2 |
| Tin tức và Thời tiết | Tin tức | IAB12 |
| Tài chính cá nhân | Tài chính cá nhân | IAB13 |
| Tài chính cá nhân | Tin tức tài chính | IAB13-3 |
| Tài chính cá nhân | Tùy chọn | IAB13-9 |
| Tài chính cá nhân | Kế hoạch nghỉ hưu | IAB13-10 |
| Tài chính cá nhân | Tín dụng/Nợ & Vay | IAB13-2 |
| Tài chính cá nhân | Quỹ phòng hộ | IAB13-5 |
| Tài chính cá nhân | Lập kế hoạch thuế | IAB13-12 |
| Tài chính cá nhân | Nhập môn đầu tư | IAB13-1 |
| Tài chính cá nhân | Đầu tư | IAB13-7 |
| Tài chính cá nhân | Lập kế hoạch tài chính | IAB13-4 |
| Tài chính cá nhân | Cổ phiếu | IAB13-11 |
| Tài chính cá nhân | Bảo hiểm | IAB13-6 |
| Tài chính cá nhân | Quỹ tương hỗ | IAB13-8 |
| Tôn giáo và Tâm linh | Giáo hội Mặc Môn | IAB23-9 |
| Tôn giáo và Tâm linh | Tôn giáo & Tâm linh | IAB23 |
| Tôn giáo và Tâm linh | Đạo Công Giáo | IAB23-4 |
| Tôn giáo và Tâm linh | Đạo Phật | IAB23-3 |
| Tôn giáo và Tâm linh | Pagan giáo/Wiccan | IAB23-10 |
| Tôn giáo và Tâm linh | Vô thần/Bất khả tri | IAB23-2 |
| Tôn giáo và Tâm linh | Đạo Do Thái | IAB23-8 |
| Tôn giáo và Tâm linh | Đạo Hồi | IAB23-7 |
| Tôn giáo và Tâm linh | Ấn Độ Giáo | IAB23-6 |
| Tôn giáo và Tâm linh | Các tôn giáo thay thế | IAB23-1 |
| Tôn giáo và Tâm linh | Đạo Cơ-Đốc | IAB23-5 |
|  | Đồ họa 3D | IAB19-1 |
|  | Quảng cáo | IAB3-1 |
|  | Châu Phi | IAB20-2 |
|  | Căn hộ | IAB21-1 |
|  | Nghệ thuật/Công nghệ | IAB9-1 |
|  | Nghệ thuật & Thủ công | IAB9-2 |
|  | Sửa chữa ô tô | IAB2-2 |
|  | Kết hạt | IAB9-3 |
|  | Quyền Anh | IAB17-5 |
|  | Kinh doanh | IAB3 |
|  | Đi công tác | IAB20-7 |
|  | Máy ảnh & Máy quay | IAB19-5 |
|  | Cắm trại | IAB20-9 |
|  | Làm nến & xà phòng | IAB9-6 |
|  | Đua Ca nô/Chèo thuyền Kayak | IAB17-6 |
|  | Văn hóa xe hơi | IAB2-4 |
|  | Chơi bài | IAB9-7 |
|  | Tư vấn nghề nghiệp | IAB4-11 |
|  | Sự nghiệp | IAB4 |
|  | Vùng Caribê | IAB20-11 |
|  | Cổ vũ | IAB17-7 |
|  | Xì gà | IAB9-9 |
|  | Leo núi | IAB17-8 |
|  | Quần áo | IAB18-5 |
|  | Quần áo | IAB18-5 |
|  | Quần áo | IAB18-5 |
|  | Quần áo | IAB18-5 |
|  | Mạng máy tính | IAB19-8 |
|  | Xe mui trần | IAB2-6 |
|  | Xe Coupe | IAB2-7 |
|  | Xe Crossover | IAB2-8 |
|  | Tàu du lịch | IAB20-12 |
|  | Cơ sở dữ liệu | IAB19-12 |
|  | Hỗ trợ ly hôn | IAB14-2 |
|  | Chăm sóc người cao tuổi | IAB6-9 |
|  | Email | IAB19-15 |
|  | Giải trí | IAB10-2 |
|  | Châu Âu | IAB20-14 |
|  | Giáo dục | IAB5 |
|  | Gia đình & Làm cha mẹ | IAB6 |
|  | Hỗ trợ tài chính | IAB4-3 |
|  | Pháp | IAB20-15 |
|  | Nghề sáng tác tự do | IAB9-13 |
|  | Gia phả học | IAB9-14 |
|  | Địa chất học | IAB15-4 |
|  | Xuất bản sách | IAB9-15 |
|  | Hy Lạp | IAB20-16 |
|  | Giải pháp xanh | IAB3-8 |
|  | Đàn Guitar | IAB9-16 |
|  | Xe Hatchback | IAB2-11 |
|  | Rạp chiếu phim tại gia | IAB10-6 |
|  | Video/DVD gia đình | IAB19-17 |
|  | Trăng mật/Phượt | IAB20-17 |
|  | Đua ngựa | IAB17-16 |
|  | Hài | IAB1-4 |
|  | Trượt patin | IAB17-19 |
|  | Trang trí nội thất | IAB10-7 |
|  | Ý | IAB20-19 |
|  | Nhật Bản | IAB20-20 |
|  | Kim hoàn | IAB9-19 |
|  | Hội chợ việc làm | IAB4-4 |
|  | Tìm việc làm | IAB4-5 |
|  | Học ngoại ngữ | IAB5-8 |
|  | Động vật kích thước lớn | IAB16-5 |
|  | Tiếp thị | IAB3-11 |
|  | Mexico & Trung Mỹ | IAB20-21 |
|  | Xe Minivan | IAB2-14 |
|  | Xe đạp leo núi | IAB17-21 |
|  | Âm nhạc | IAB1-6 |
|  | Giải đua xe Nascar | IAB17-22 |
|  | Thế vận hội | IAB17-23 |
|  | Làm cha mẹ ở tuổi thiếu niên | IAB6-6 |
|  | Xe hiệu suất cao | IAB2-17 |
|  | Điện & Mô tô | IAB17-25 |
|  | Bất động sản | IAB21 |
|  | Chạy/Chạy bộ | IAB17-30 |
|  | Học bổng | IAB4-8 |
|  | Biên kịch | IAB9-28 |
|  | Xe Sedan | IAB2-20 |
|  | Phần mềm dùng thử/miễn phí | IAB19-30 |
|  | Tem & Xu | IAB9-29 |
|  | Lướt sóng/Lướt sóng nằm | IAB17-37 |
|  | Bóng bàn | IAB17-39 |
|  | Viễn thông | IAB4-9 |
|  | Truyền hình | IAB1-7 |
|  | Quần vợt | IAB17-40 |
|  | Công viên giải trí | IAB20-25 |
|  | Thú y | IAB16-7 |
|  | Ngôn ngữ lập trình | IAB19-32 |
|  | Bóng chuyền | IAB17-41 |
|  | Xe Wagon | IAB2-23 |
|  | Đi bộ | IAB17-42 |
|  | Trượt nước/Lướt ván ca nô | IAB17-43 |


[Trở lại đầu trang](#overview)