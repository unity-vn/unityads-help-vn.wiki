/*
Tiêu đề: Phản hồi giá
Mô tả: Các thông số kỹ thuật để tích hợp Sàn giao dịch đấu giá thống nhất
Phân loại: 4
*/

## Tổng quan
Unity hỗ trợ định dạng JavaScript Object Notation (JSON) cho dữ liệu phản hồi giá. Kiểu mime để biểu diễn JSON tiêu chuẩn "application/json" và được xác định trong trường tiêu đề ```HTTP``` là: 

`ContentType: application/json`

Sau khi ứng dụng của bạn nhận được lệnh bán gửi đến điểm cuối chuyên dụng của Unity, ứng dụng của bạn phải trả về phản hồi giá hoặc thể hiện là không đặt giá trong vòng tối đa 200 ms. 

Unity gửi tập tin nén gzip Chấp nhận-Mã hóa và chân thành khuyên bạn nên nén dữ liệu cho phản hồi này. Để biết thêm thông tin, hãy xem mục **2.4 Mã hóa dữ liệu** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).   

Đối tượng phản hồi và thuộc tính của các đối tượng đó được trình bày chi tiết dưới đây. Trường mô tả chỉ rõ các thuộc tính bắt buộc, tuy nhiên tốt nhất là bạn nên đưa vào tất cả các thuộc tính.  

## đối tượng phản hồi 
Nhóm đối tượng mô tả phản hồi của bên đặt giá đối với [yêu cầu đặt giá](https://unityads.unity3d.com/help/programmatic/bid-requests). 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `id` | chuỗi | `"id":"7jrUifdKuw3HDIR9dbqDVJ"` | ID do Unity tạo đã được chuyển giao cùng yêu cầu đặt giá và được trả lời bằng phản hồi giá.<br><br>**Lưu ý**: Thuộc tính này là **bắt buộc** trong phản hồi. |
| `cur` | chuỗi | `"cur": "USD"` | Loại tiền tệ, sử dụng [mã tiền tệ ISO](https://en.wikipedia.org/wiki/ISO_4217#Active_codes). Unity hỗ trợ đồng đô la Mỹ (`"USD"`) cũng như các loại tiền tệ khác như `"CNY"`. Hãy đảm bảo rằng trường này phù hợp với trường loại tiền tệ được xác định trong cấu hình của nguồn quảng cáo và `exchange_rate` không để trống, nếu không Unity sẽ bỏ qua phản hồi giá này.<br><br>**Lưu ý**: Thuộc tính này là **bắt buộc** trong phản hồi.  |
| `bidid` | chuỗi | `"bidid": “CHYr9b0ODI8OGLpedtfCpuCH”` | ID phản hồi do bên đặt giá tạo để hỗ trợ ghi nhật ký và theo dõi. |
| `nbr` | int | `"nbr": 6` | Lý do từ chối đặt giá. Để xem danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.24 Mã lý do không đặt giá** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf). Ngoài ra, hãy xem mục [Phản hồi không đặt giá](#no-bid-responses) dưới đây. |
| `seatbid` | mảng đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `seatbid`\](#đối-tượng-seatbid). | Unity Auction cho phép nhiều đối tượng `seatbid` trong một phản hồi, tuy nhiên hiện tại chỉ sử dụng một mảng đối tượng `seatbid`.<br><br>Đối tượng seatbid được chọn chứa `bid.id` bằng với `impression.id`.<br><br>Nếu nhiều đối tượng `seatbid` đáp ứng các tiêu chí này, Unity Auction sẽ chọn một đối tượng ngẫu nhiên.<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc **trong phản hồi. |

## đối tượng seatbid 
Một nhóm đối tượng chứa một mảng \[đối tượng `bid`\] (#đối-tượng-đặt-giá) cho phép đối tác đặt giá thay cho nhiều tài khoản. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `bid` | mảng đối tượng | Để biết thêm thông tin, hãy tham khảo mục \[đối tượng `bid`\](#đối-tượng-đặt-giá). | Một hoặc nhiều lượt đặt giá. Khi thực hiện nhiều lần đặt giá, bao gồm cả đề xuất cao nhất của bạn để tối đa hóa cơ hội thắng phiên đấu giá (sau đó Unity sẽ áp dụng mức giá bán cao thứ hai sau giá trúng thầu).<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `seat` | chuỗi | `"seat": "1234"` | ID suất của bên mua (VD: đơn vị quảng cáo hoặc công ty thay mặt bạn đặt giá).<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `group` | int | `"group": 0` | Cho biết có giành được hoặc mất lượt xem theo nhóm hay không:<br><br><ul><li>`0` (mặc định; bạn có thể giành được hoặc mất từng lượt xem riêng lẻ)</li><li>`1` (phải giành được hoặc mất lượt xem theo nhóm)</li></ul> |

## đối tượng đặt giá 
Một nhóm đối tượng chứa thông tin về giá của bên mua. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `id` | chuỗi | `"bidid": "1234567890123456789"` | ID phản hồi do bên đặt giá tạo để hỗ trợ ghi nhật ký và theo dõi.<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `impid` | chuỗi | `"impid": "1"` | ID của lượt xem có liên quan đến giá này. Giá trị này khớp với ID lượt xem có ấn tượng đã nêu trong yêu cầu đặt giá.<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `price` | nổi | `"price": 0.78` | Giá bán trong chi phí trên mỗi 1000 lượt xem ([CPM](https://en.wikipedia.org/wiki/Cost_per_mille)). Unity Auction bỏ qua các giá trị bằng hoặc nhỏ hơn 0, hoặc các giá trị bị mã hóa.<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `adid` | chuỗi | `"adid": "12345678"` | ID do bên đặt giá tạo cho quảng cáo tải trước để áp dụng nếu trúng thầu. |
| `nurl` | chuỗi | Để xem thêm ví dụ, hãy tham khảo mục [Ví dụ về phản hồi giá](#example-bid-responses). | URL thông báo trúng thầu mà Unity gửi đi khi hiển thị quảng cáo. Thuộc tính này cũng đóng vai trò là bộ đếm lượt xem có giá trị.<br><br>**Lưu ý**: Unity gửi `nURL` tại thời điểm thực hiện dịch vụ và thay thế macro giá bán (`${AUCTION_PRICE}`) với giá thực tế mà lượt thầu chấp nhận (giá bán cao thứ hai).<br><br>**Lưu ý**: Thuộc tính này là **yêu cầu riêng cho Đấu giá Thống nhất**. |
| `iurl` | chuỗi | `"iurl": "https://secure-datacenter.dsp.com/cr?id=12345678"` | URL không có tính năng sửa bộ nhớ đệm đối với hình ảnh là đại diện cho nội dung của chiến dịch (vì chất lượng quảng cáo và để đảm bảo an toàn). |
| `cid` | chuỗi | `"cid": "1234"` | ID chiến dịch do bên đặt giá tạo để hỗ trợ kiểm tra chất lượng quảng cáo. Ảnh iURL nên đại diện cho tập hợp nội dung này. |
| `crid` | chuỗi | `"crid": "12345678"` | ID Quảng cáo do đối tác cung cấp để hỗ trợ kiểm tra chất lượng quảng cáo. |
| `dealid` | chuỗi | `"dealid": "Unity-MM-0034"` | Mã định danh duy nhất cho giao dịch trực tiếp (nếu có)<br><br>**Lưu ý**: ID này phải khớp với [ID giao dịch](https://unityads.unity3d.com/help/programmatic/bid-requests#deal-objects) đã gửi trong yêu cầu đặt giá.
| `cat` | mảng chuỗi | `"cat": ["IAB3-12", "IAB21-2", "IAB10-9" "NEX3-102"]` | Danh mục nội dung IAB áp dụng cho quảng cáo. Để biết danh sách các giá trị được hỗ trợ, hãy xem bảng **5.1 Danh mục nội dung** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `adm` | chuỗi | Để xem thêm ví dụ, hãy tham khảo ví dụ về **Phản hồi VAST** trong mục [Ví dụ về phản hồi giá](#example-bid-responses). | Phương pháp thể hiện chênh lệch giá quảng cáo trong trường hợp giá thắng thầu (thay thế thông báo thắng thầu nếu có bao gồm chênh lệch giá trong cả hai phương pháp).<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `adomain` | mảng chuỗi | Chính xác:<br><br><ul><li>`"adomain": ["yourgame.com"]`</li><li>`"adomain": ["studio.yourgame.com"]`</li></ul>Không chính xác:<br><br><ul><li>`"adomain": ["yourgame.com/something"]`</li><li>`"adomain": ["www.yourgame.com"]`</li></ul> | Tên miền đơn vị quảng cáo để kiểm tra danh sách đen. Quảng cáo có thể không xoay được và chỉ cho phép một tên miền.<br><br>Định dạng chỉ có thể là tên miền gốc, không có giao thức (lưu ý rằng bạn có thể đưa cả tên miền phụ vào nếu không phải là "www"; hãy xem ví dụ).<br><br>**Lưu ý: **Thuộc tính này là **bắt buộc** trong phản hồi. |
| `bundle` | chuỗi | Ví dụ của Google:<br><br>`"bundle": "com.unityexample.game"`<br><br>Ví dụ của Apple:<br><br>`"1198634425"` | Mã định danh ứng dụng cho một nền tảng cụ thể (ID cửa hàng cho App Store của Apple hoặc Google Play) tách biệt với ứng dụng được quảng cáo và độc lập với sàn giao dịch.<br><br>**Lưu ý**: Thuộc tính này là **yêu cầu riêng cho Đấu giá Thống nhất** quảng cáo ứng dụng. |
| `attr` | mảng int | `"attr": [1, 13]` | Mảng thuộc tính mô tả quảng cáo. Để biết danh sách đầy đủ các giá trị được hỗ trợ, hãy xem bảng **5.3 Thuộc tính của quảng cáo** trong [Hướng dẫn API OpenRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf). |
| `w` | int | `"h": 568` | Chiều rộng của quảng cáo tính bằng pixel độc lập trên thiết bị ([DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)).<br><br>**Lưu ý**: Trường này là **bắt buộc đối với quảng cáo biểu ngữ** và được đề xuất cho mọi định dạng. |
| `h` | int | `"w": 320` | Chiều cao của quảng cáo tính bằng pixel độc lập trên thiết bị ([DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)).<br><br>**Lưu ý: **Trường này là bắt** buộc đối với quảng cá**o biểu ngữ và đề xuất cho mọi định dạng. |
| `api` | int | `"api":7` | Có hỗ trợ khung API cho lượt xem này. Giá trị của `7`biểu thị khả năng hỗ trợ Đo lường mở (Open Measurement - OM). Để biết thêm thông tin, hãy tham khảo tài liệu về [Phần mở rộng OM](https://unityads.unity3d.com/help/programmatic/optimization#open-measurement-extensions). |

### các đối tượng bid.ext 
Một nhóm đối tượng phụ mở rộng `bidđối tượng.` 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `appid` | chuỗi | `"appid": "1234567890123"` | ID cửa hàng ứng dụng cho ứng dụng đang được quảng cáo, nếu có. Để biết thêm thông tin về việc định vị ID trên Cửa hàng ứng dụng, hãy xem tài liệu bảng điều khiển của Unity về [ID Cửa hàng](https://unityads.unity3d.com/help/resources/dashboard-guide#store-ids). |
| `appname` | chuỗi | `"appname": "Example Game"` | Tên ứng dụng đang được quảng cáo, nếu có. |
| `storeurl` | chuỗi | `"storeurl": "https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8"` | URL Cửa hàng ứng dụng của ứng dụng đang được quảng cáo, nếu có.<br><br>**Lưu ý**: Thuộc tính này **là yêu cầu riêng cho Đấu giá Thống nhất quảng cáo ứng dụng**. |
| `length` | int | `"length": 15` | Độ dài của đoạn video tính bằng giây, nếu có. |
| `crtype` | chuỗi | `"crtype": "VAST 3.0"` | Loại quảng cáo của tài nguyên quảng cáo. Các loại sau là hợp lệ:<br><br><ul><li>`VAST`</li><li>`VAST 2.0`</li><li>`VAST 3.0`</li><li>`VAST 4.0`</li><li>`VAST VPAID`</li><li>`VAST VPAID URL`</li><li>`MRAID playable`</li><li>`MRAID URL`</li><li>`MRAID 2.0`</li><li>`BANNER`</li><li>`HTML`</li><li>`HTML5`</li><li>`JS`HTML</li></ul>**Lưu ý**: Những giá trị này có phân biệt viết hoa và viết thường. Lưu ý: Thuộc tính này là **bắt buộc** trong phản hồi. |
 
## Ví dụ về phản hồi giá 
### Phản hồi MRAID 
```
{ 
  "id": "7jrUifdKuw3HDIR9dbqDVJ",
  "seatbid": [{
    "bid": [{
      "id": "1234567890123456789",
      "impid": "1",
      "price": 0.78,
      "adid": "12345678",
      "nurl": "https://secure-datacenter.dsp.com/ab?e=wqT_3FL5gUgASotCQAAAQZjkxNjQ.\u0026referrer=play.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.any.game\u0026pp=${AUCTION_PRICE}",
      "adm": "<img src="https://my.impression.com/custom/pixel?1234%3D" style="display: none;">\n <a href="https:/my.custom.click/event?&partner=myDSP"><div style="position: fixed; top:0; left:0; width: 100vw; height: 100vh; background-position: center center; background-image: url('https://ex_assets.com/ad_assets/files/000/897/403/original/.jpg?c=1595511733'); background-size: contain;"></div></a>\n<script type="application/javascript"> bmTrackViewableChange=function(e){mraid.addEventListener("viewableChange",function(){console.log("empty viewableChange.....event")}),e&&bmSendImpression()},bmSubscribeViewableEvent=function(){bmSendFill(),bmSubscribeClickEvent(),mraid.addEventListener("ready",function(){console.log("empty ready event")}),mraid.isViewable()?bmSendImpression():(mraid.addEventListener("viewableChange",function(){}),mraid.addEventListener("viewableChange",bmTrackViewableChange))},bmSubscribeClickEvent=function(){window.addEventListener("click",function(e){bmSendClick()},!1)};bmAddContextToUrl(),"loading"===mraid.getState()?(mraid.addEventListener("ready",function(){}),mraid.addEventListener("ready",bmSubscribeViewableEvent)):bmSubscribeViewableEvent();\n</script>",
      "adomain": ["viaplay.fi"],
      "bundle": "com.unityexample.game",
      "iurl": "https://secure-datacenter.dsp.com/cr?id=12345678",
      "cid": "1234",
      "crid": "12345678",
      "cat": ["IAB3-12", "IAB3-8", "IAB21-2", "IAB10-9", "IAB3", "NEX3-101", "IAB3-11", "IAB3-10", "NEX3-102", "IAB3-5", "IAB3-6"],
      "attr": [],
      "h": 320,
      "w": 480,
      "appcategory": ["Games"],
      "appsubcategory": ["Adventure", "Action"],
      "ext": {
        "appname": "Example Game",
        "storeurl": "https://play.google.com/store/apps/details?id=com.unityexample.game",
        "crtype": "MRAID 2.0"
      }
    }],
    "seat": "1234"
  }],
  "bidid": "CHYr9b0ODI8OGLpedtfCpuCH",
  "cur": "USD",
} 
 ``` 

### Phản hồi VAST 
``` 
{ 
    "id": "7jrUifdKuw3HDIR9dbqDVJ", 
    "bidid": "CHYr9b0ODI8OGLpedtfCpuCH", 
    "cur": "USD", 
    "seatbid": [{ 
        "seat": "Example Partner", 
 	    "bid": [{ 
 	        "impid": "1", 
 	        "adomain": ["examplegame.com"], 
 	        "iurl": "https://secure-datacenter.dsp.com/cr?id=12345678", 
 	        "crid": "12345678", 
 	        "cid": "1234", 
 	        "adid": "87654321", 
 	        "cat": ["IAB9-25", "IAB9-25"], 
 	        "bundle": "com.unityexample.game", 
 	        "attr": [], 
 		    "h": 568, 
 		    "w": 320, 
 		    "id": "unrtb-com.unityexample.game-320x568-1ADJE5D8721B3-453S-9DYA-B0AVD69AA1A1", 
 		    "price": 15.04, 
 		    "nurl": "https://rtb-unity-east.yourdsp.co/ads/impression.go?partnerkey=unrtb&siteid=unrtb-com.catchall.game-320x568&adid=179e7ee9&adtype=5&deviceid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&earnings=${AUCTION_PRICE}&ip=82.73.235.50&countrycode=NL&apikey=unrtb&device=iPhone&os=10.3.2&ni=0&appid=123456789&adgroup=NewGame_iOS_NL&bizmodel=cpa&price=0&adom=abcdefghijk.com&adgroupid=180968&campaignid=123456789&creativeid=329c8ef3&ccimpid=X96142d9408c8a40179e7ee907061405&nb=0&accountid=1028&siteaccountid=9876543210&pubappid=1122334455&amu=0&its=1357924680&test=bt",
			"adm": "<?xml version="1.0"?><VAST version="2.0"><Ad id="179e7ee9"><InLine><AdSystem>yourdsp</AdSystem><Error><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=err]]></Error><Impression><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=1234567890&adgroupID=180968&ra=&code=impression]]></Impression><Creatives><Creative AdID="179e7ee9"><Linear><Duration>00:00:15</Duration><TrackingEvents><Tracking event="skip"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123456789&adgroupID=180968&ra=&code=skip&s=]]></Tracking><Tracking event="engagedView"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123456789&adgroupID=180968&ra=&code=engagedView&s=]]></Tracking><Tracking event="creativeView"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=creativeView&s=]]></Tracking><Tracking event="start"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=start&s=]]></Tracking><Tracking event="firstQuartile"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=firstQuartile&s=]]></Tracking><Tracking event="midpoint"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=midpoint&s=]]></Tracking><Tracking event="thirdQuartile"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=thirdQuartile&s=]]></Tracking><Tracking event="complete"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=complete&s=]]></Tracking></TrackingEvents><VideoClicks><ClickThrough><![CDATA[https://c.yourdsp.com/ads/c.php?a=unrtb&b=unrtb-com.catchall.game-320x568&c=179e7ee9&d=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&ct=0&nb=0&its=1499375139&gf=https%3A%2F%2Fcdngs.yourdsp.com%2F1028%2F768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4&f=&ra=&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&campaignID=123184311&adgroupID=180968&adgroup=NewGame_iOS_NL&defcpa=0&defcpc=0&appid=1186994231&creativeID=329c8ef3&adType=5&countrycode=NL&ccimpid=X96142d9408c8a40179e7ee907061405&accountid=1028&siteaccountid=4917655231945&pubappid=&sg=&it=&inf=0&price=0.04800847457627119&cg=New,Set&creativeID=329c8ef3]]></ClickThrough><ClickTracking><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=click]]></ClickTracking></VideoClicks><MediaFiles><MediaFile delivery="progressive" type="video/mp4" bitrate="500" width="768" height="1024" scalable="true" maintainAspectRatio="true"><![CDATA[https://cdngs.yourdsp.com/1028/768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4]]></MediaFile></MediaFiles></Linear></Creative><Creative AdID="179e7ee9"><CompanionAds><Companion width="768" height="1024"><StaticResource creativeType="image/jpeg"><![CDATA[]]></StaticResource><TrackingEvents><Tracking event="creativeView"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=engagedView]]></Tracking></TrackingEvents><CompanionClickThrough><![CDATA[https://c.yourdsp.com/ads/c.php?a=unrtb&b=unrtb-com.catchall.game-320x568&c=179e7ee9&d=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&ct=0&nb=0&its=1499375139&gf=https%3A%2F%2Fcdngs.yourdsp.com%2F1028%2F768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4&f=&ra=&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&campaignID=123184311&adgroupID=180968&adgroup=NewGame_iOS_NL&defcpa=0&defcpc=0&appid=1186994231&creativeID=329c8ef3&adType=5&countrycode=NL&ccimpid=X96142d9408c8a40179e7ee907061405&accountid=1028&siteaccountid=4917655231945&pubappid=&sg=&it=&inf=0&price=0.04800847457627119&cg=New,Set&creativeID=329c8ef3]]></CompanionClickThrough></Companion></CompanionAds></Creative></Creatives></InLine></Ad></VAST>", 
 		    "ext": { 
 			    "advertisername": "One Cool Advertiser", 
 			    "appid": "1234567890123", 
 			    "appname": "Example Game", 
 			    "storeurl": "https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8", 
 			    "length": 15, 
 			    "crtype": "VAST" 
 		    } 
 		}] 
 	}] 
 } 
 ``` 

## Phản hồi không đặt giá (NBR) 
Đấu giá Thống nhất có hỗ trợ nhiều loại phản hồi cho trường hợp không đặt giá. Sử dụng một trong những loại phản hồi này để thể hiện rõ ràng mong muốn không đặt giá cho lượt xem là một việc làm quan trọng, nếu không thì phản hồi có thể bị diễn giải là lỗi quá thời gian chờ. 

| **Phản hồi** | **Ví dụ** |
|:---|:---| 
| Không có nội dung | ```HTTP 204 No Content``` |
| Đối tượng JSON rỗng | ```{}``` |
| Phản hồi giá có hình thức chuẩn (có hoặc không có mã lý do) | ```{"id": “1234567890”, “seatbid”: {}, “nbr”: 2}``` |
| Khác| <ul><li>```200 OK```</li><li>```302 Redirect```</li></ul> |

Để biết thêm thông tin, hãy tham khảo các phương pháp **Báo hiệu không đặt giá** tốt nhất trong mục 7.1 của [Hướng dẫn oRTB](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).  

### Mã lý do NBR 
\| **Giá trị** \| **Mô tả** \|
\|:---\|:---\| 
\| ```0``` \| Lỗi không xác định \|
\| ```1``` \| Lỗi kỹ thuật \|
\| ```2``` \| Yêu cầu không hợp lệ \|
\| ```3``` \| Trình thu thập dữ liệu web xác định \|
\| ```4``` \| Lưu lượng có khả năng không phải con người \|
\| ```5``` \| Đám mây, Trung tâm dữ liệu hoặc Proxy IP \|
\| ```6``` \| Thiết bị không hỗ trợ \|
\| ```7``` \| Đơn vị phát hành hoặc trang bị chặn \|
\| ```8``` \| Người dùng không khớp \|

## Ẩn giá
Khi gửi ```nURL```, Unity khuyên bạn nên thực hiện ẩn giá trị ```${AUCTION_PRICE:BF}``` để bảo mật thông tin nhạy cảm về giá cho phía khách hàng.  

### Phương pháp 
Để ẩn dữ liệu, Unity sử dụng thuật toán bảo mật Blowfish ở chế độ ECB, áp dụng đệm PKCS5 (đệm PKCS7 cho các kích thước khối 8 byte) cho dữ liệu nhập. Sau đó, dữ liệu này sẽ được mã hóa URL base64 để dữ liệu nhị phân này hợp lệ dưới dạng URL. Mã nguồn sẽ được cung cấp theo yêu cầu để khắc phục sự cố. 

Ví dụ về mã giả: 

```
base64_URLEncode(blowfish_ecb_encrypt_pkcs5_padding(plaintext))
``` 

| **Tham số** | **Ví dụ về giá trị** |
|:---|:---| 
| khóa | `"encryption_key"` |
| văn bản thuần túy | `"10.20"` |
| có mã hóa, mã hóa URL base64 | `"z5eznndAkpE="` |

Hãy lưu ý rằng Unity sử dụng khóa mã hóa khác khi vận hành thực tế. 

### Giải mã 
Để giải mã dữ liệu, chuỗi nhập được giải mã URL base64. Sau đó, đệm PKCS5 sẽ được gỡ ra khỏi dữ liệu mã hóa, rồi đảo ngược mã hóa ECB blowfish. 

Ví dụ về mã giả: 

```blowfish_ecb_decrypt_pkcs5_padding(base64_URLDecode(encodedtext))``` 

[Trở lại đầu trang](#overview)