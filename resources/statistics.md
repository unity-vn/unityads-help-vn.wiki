/*
Tiêu đề: Số liệu thống kê kiếm tiền  
Phân loại: 3*/


LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu bảng điều khiển tập trung hợp nhất mới. Tham khảo [Hướng dẫn sử dụng bảng điều khiển mới](https://unityads.unity3d.com/help/The-New-Dashboard) để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới. 

## Tổng quan
Unity Ads mang đến những công cụ báo cáo mạnh mẽ để phân tích các thông số kiếm tiền của bạn. Có ba phương pháp báo cáo như được khái quát dưới đây:

* Tải về [dữ liệu CSV thô](#downloading-raw-csv-data) trong mục Số liệu thống kê của Bảng điều khiển Nhà phát triển
* Thiết lập [báo cáo tự động hóa](#configuring-an-automated-report) trong mục Số liệu thống kê của Bảng điều khiển Nhà phát triển
* Sử dụng [API thông số] kiếm tiền(#using-the-monetization-stats-api)

## Tải về dữ liệu CSV thô
Để tạo ra báo cáo CSV cho Tổ chức của bạn:

1. Trên thẻ [**Hoạt động**](https://operate.dashboard.unity3d.com) của Bảng điều khiển Nhà phát triển, chọn **Số liệu thống kê** trên thanh điều hướng bên trái.
2. Trong mục **TẢI DỮ LIỆU THÔ DƯỚI ĐỊNH DẠNG CSV**, hãy thiết lập các tham số cho báo cáo của bạn. Hãy xác định phạm vi ngày, chia dữ liệu (theo nền tảng, quốc gia và vị trí) và độ chi tiết của số liệu thống kê được báo cáo.
3. Nhấn nút **TẢI VỀ**.

![Tải về tập tin CSV thô](https://github.com/Applifier/unity-ads/wiki/resources/DownloadRawCSV.png)

Để tạo báo cáo CSV cho một Dự án cụ thể, chọn Dự án của bạn trên thẻ **Hoạt động** trước khi làm theo các bước như trên.

## Thiết lập báo cáo tự động hóa
Để tạo các báo cáo tự động hóa trong một chu kỳ cụ thể: 

1. Trên thẻ [**Hoạt động**](https://operate.dashboard.unity3d.com) của Bảng điều khiển Nhà phát triển, chọn **Số liệu thống kê** trên thanh điều hướng bên trái.
2. Trong mục **THIẾT LẬP BÁO CÁO TỰ ĐỘNG HÓA**, nhấn vào nút **THÊM BÁO CÁO MỚI**. 

![Tạo báo cáo tự động hóa](https://github.com/Applifier/unity-ads/wiki/resources/AutomatedReport.png)

3. Trong cửa sổ thiết lập, hãy đặt tên báo cáo, sau đó đặt cách chia dữ liệu (theo quốc gia, vị trí hay nền tảng) và tần suất tạo báo cáo mà bạn muốn. Cuối cùng, hãy nhập địa chỉ email (cách nhau bằng dấu phẩy) để nhận báo cáo.

![Bộ lọc nội dung quảng cáo](https://github.com/Applifier/unity-ads/wiki/resources/ConfigureAutomatedReport.png)

## Sử dụng API thông số kiếm tiền
API thông số kiếm tiền giúp bạn truy xuất dữ liệu kiếm tiền trực tiếp dưới định dạng CSV. API lấy số liệu thống kê giống với số liệu có trên bảng điều khiển nhà phát triển, tuy nhiên bạn có thể sử dụng công cụ này để lập trình thao tác kéo dữ liệu về cho mục đích riêng của mình.

**Lưu ý**: Đối tác dàn xếp cần khóa Unity API để thu thập báo cáo chính xác cho mạng lưới Unity Ads. Nếu bạn đã sử dụng các [API Số liệu Thống kê Applifier](#using-the-applifier-stats-api) đã không còn trong phần tích hợp dàn xếp của bạn, vui lòng tham khảo đối tác dàn xếp của bạn trước khi [chuyển sang](#migrating-from-the-applifier-api) API Số liệu Thống kê Kiếm tiền. Hãy chú ý rằng bạn vẫn có thể sử dụng API Số liệu Thống kê Kiếm tiền để kiểm tra kết nối của mạng Unity khi báo cáo dữ liệu trực tiếp. Tất cả các khách hàng chưa dùng hệ thống đấu giá trung gian đều có thể chuyển sang API mới một cách an toàn.   

### Xác thực
Điểm cuối sử dụng khóa API trên [Bảng điều khiển hoạt động](https://operate.dashboard.unity3d.com/). Chọn **Xuất dữ liệu quảng cáo** > **Truy cập API** trên thanh điều hướng bên trái, rồi sao chép khóa API trong mục **Truy cập API kiếm tiền** hoặc nhấn vào **Tạo khóa API** nếu chưa có khóa API nào.

**Lưu ý**: Số liệu Thống kê API kiếm tiền tạo ra một khóa duy nhất cho mỗi người dùng. Nhằm mục đích tích hợp hệ thống đấu giá trung gian, khóa của bất kỳ cá nhân nào cũng sẽ hoạt động với toàn bộ Tổ chức.

Bạn phải nhập khóa API dưới dạng `"apikey=<token>"` tham số truy vấn hoặc sử dụng giao thức Tiêu đề Xác thực`"Authorization: Token <token>"`. URL chuyển hướng lấy dữ liệu. Đây là hành vi HTTP tiêu chuẩn được tất cả các máy khách HTTP hỗ trợ. 

Nếu bước xác thực thất bại, máy chủ xác thực sẽ phản hồi bằng mã lỗi `HTTP/2` và thông báo  trong phần nội dung. Ví dụ:

`400 {"errors":[{"msg":"access token required"}]}`

### Định dạng của Yêu cầu
Để truy xuất dữ liệu số liệu thống kê từ dịch vụ của Unity Ads, hãy sử dụng tính năng [yêu cầu GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods), trong đó `organizationId` là [**ID gốc của Tổ chức**](https://unityads.unity3d.com/help/resources/dashboard-guide#settings) của [Tổ chức Unity](https://docs.unity3d.com/Manual/OrgsUnityOrganizations.html) của bạn:

```
GET 
https://monetization.api.unity.com/stats/v1/operate/organizations/:organizationId
```

#### Tham số truy vấn
API hỗ trợ nhiều phương pháp để chia dữ liệu của bạn. Một số phương pháp là cần thiết để yêu cầu thành công. 

**Lưu ý**: Một số tham số sau đã được cập nhật từ [API của Applifier](#using-the-applifier-stats-api) Để xem danh sách các thay đổi, hãy xem phần [chuyển đổi](#migrating-from-the-applifier-api).

| **Tham số** | **Mô tả** | **Cần thiết** |
| :------------ | :-------------- | :----------- |
| `apikey` | Khóa xác thực API được truy xuất từ Bảng điều khiển thu hút. | Không (bạn có thể dùng giao thức Tiêu đề Xác thực để thay thế) |
| `fields` | Danh sách được phân cách bằng dấu phẩy xác định các cột của các trường có sẵn:<br><br><ul><li>`adrequest_count`</li><li>`start_count`</li><li>`view_count`</li><li>`available_sum`</li><li>`revenue_sum`</li></ul> | Có |
| `groupBy` | Danh sách được phân cách bằng dấu phẩy mở rộng các hàng, chia dữ liệu theo các trường sau:<br><br><ul><li>`placement`</li><li>`country`</li><li>`platform`</li><li>`game` (ID của trò chơi)</li></ul> | Không |
| `scale` | Giá trị chia dữ liệu theo mốc thời gian. Mỗi ngày sẽ phân tách tại thời điểm 00:00 UTC. Các tùy chọn được hỗ trợ là:<br><br><ul><li>`hour`</li><li>`day`</li><li>`week`</li><li>`month`</li><li>`year`</li><li>`all`</li></ul> | Có |
| `start` | Thời điểm bắt đầu của tập dữ liệu theo định dạng của [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601). | Có |
| `end` | Thời điểm kết thúc của tập dữ liệu theo định dạng của [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601). | Có |
| `gameIds` | Danh sách ID trò chơi nguồn được phân cách bằng dấu phẩy làm cơ sở để lọc kết quả.<br><br>**Lưu ý**: Để lấy ID nguồn , bạn có thể yêu cầu sử dụng `groupBy=game`. | Không |

API này hỗ trợ trả về các tập tin CSV hay JSON. Xác định định dạng xuất ra trong tiêu đề `"Accept"`

*   Đối với CSV, hãy sử dụng `"Accept: text/csv"` 
*   Đối với JSON, hãy sử dụng `"Accept: application/json"`

Sau đây là ví dụ về yêu cầu sử dụng các tham số thật (ngoại trừ bộ giữ chỗ ID gốc của Tổ chức và khóa API)

```
curl 
https://monetization.api.unity.com/stats/v1/operate/organizations/:organizationId?groupBy=country,placement,platform,game&fields=adrequest_count,available_sum,revenue_sum,start_count,view_count&scale=hour&start=2020-05-01T00:00:00Z&end=2020-06-01T23:59:00Z&apikey=:apiKeyValue -H "Accept: text/csv" --output stats.csv
```

**Lưu ý**: Việc chia dữ liệu theo nhiều khía cạnh làm kích thước CSV tăng theo số mũ, có thể khiến một số tập dữ liệu lớn bị quá thời gian chờ. Yêu cầu bị quá thời gian chờ nếu máy chủ mất hơn 60 giây để xử lý yêu cầu.

#### Mã trạng thái yêu cầu
Điểm cuối trả về mã trạng thái sau đây biểu thị kết quả của yêu cầu:

| **Mã** | **Mô tả** |
| :------- | :-------------- |
| `200` | Yêu cầu đã thành công. |
| `400` | `organizationId` hoặc các tham số bắt buộc khác bị loại ra khỏi truy vấn. |
| `401` | Khóa API bị thiếu trong yêu cầu hoặc không hợp lệ. | 
| `404` | Không tìm thấy tổ chức. |
| `408` | Yêu cầu quá thời gian chờ. |
| `429` | Vượt quá giới hạn số lượng yêu cầu. |
| `500` | Yêu cầu thất bại vì lý do không xác định. |
| `503` | Dịch vụ không khả dụng. |

## Chuyển đổi từ API của Applifier
Nhiều thay đổi từ [API của Applifier](#using-the-applifier-stats-api) không tương thích theo chiều ngược lại. Tuy nhiên những thay đổi này không mất nhiều thời gian và chỉ cần những chỉnh sửa nhỏ. Phần sau đây nhấn mạnh những thay đổi đó và hướng dẫn bạn cách áp dụng API mới.

Các điểm khác biệt chính sau đây sẽ áp dụng:

* URL điểm cuối
* Khóa API
* Sử dụng ID của Tổ chức thay vì ID của Nhà phát triển
* Tham số truy vấn

#### URL điểm cuối
URL của API mới là:

`https://monetization.api.unity.com/stats/v1/operate/organizations/:coreOrganizationId` 

`coreOrganizationId` là **ID Tổ chức** của bạn (xem mục dưới đây).

#### Khóa API
API cũ sử dụng khóa API kế thừa không được API mới hỗ trợ. Vị trí của API mới là trên [Bảng điều khiển hoạt động](https://operate.dashboard.unity3d.com/) (xem phần [Xác thực](#authentication)).

#### ID Tổ chức
API mới yêu cầu ID Tổ chức phải nằm trong URL. Để xác định vị trí, mở [Bảng điều khiển Hoạt động](https://operate.dashboard.unity3d.com/), chọn **Cài đặt** và sao chép trường **ID gốc của Tổ chức** trong mục **Thông tin tổ chức**.

#### Đã thay đổi tham số truy vấn
Bảng sau đây ánh xạ các tham số từ API cũ sang tham số tương đương trong API mới. Những thay đổi này cũng áp dụng cho tên cột CSV.

Tham số `fields` giống như cũ, nhưng cần lưu ý rằng hiện tại, tham số này là **bắt buộc**. Việc loại bỏ tham số sẽ không tự `all`đặt về giá trị giống như API của Applifier. Các tùy chọn tham số sau đây đã thay đổi:

| **Tham số API của Applifier** | **Tham số tương đương trong API kiếm tiền** |
| :-------------------------- | :------------------------------ |
| `adrequests` | `adrequest_count` |
| `available` | `available_sum` |
| `started` | `start_count` |
| `views` | `view_count` |
| `revenue` | `revenue_sum` |
| `platform` | Không hỗ trợ (dùng `groupBy`) |
| `all` | Không hỗ trợ |

Tham số `splitBy` hiện giờ là `groupBy`. Hãy lưu ý rằng hiện tại, tham số này là **không bắt buộc** Loại bỏ các tham số này sẽ đặt tham số mặc định thành `groupBy=none`. Các tham số sau đây đã thay đổi:

| **Tham số API của Applifier** | **Tham số tương đương trong API kiếm tiền** |
| :-------------------------- | :------------------------------ |
| `zone` | `placement` |
| Không hỗ trợ | `platform` |

Tham số `scale` giống như cũ, nhưng cần lưu ý rằng hiện tại, tham số này là **bắt buộc**. Việc loại bỏ tham số sẽ không tự đặt về giá trị `day` giống như API của Applifier. Các tùy chọn tham số sau đây đã thay đổi:

| **Tham số API của Applifier** | **Tham số tương đương trong API kiếm tiền** |
| :-------------------------- | :------------------------------ |
| `quarter` | Không hỗ trợ |

Các tham số `start` và `end` giống nhau. Tuy nhiên, mặc dù API của Applifier cho phép bạn xác định một khung thời gian tương quan với ngày hiện tại (Ví dụ: `start=7`) thì tính năng đó không còn được hỗ trợ nữa. Hiện tại, cả `start` và `end` đều là các tham số **bắt buộc**.

Tham số `sourceIDs` đại diện cho một ID cụ thể trên cửa hàng ứng dụng của nguồn. Hãy lưu ý rằng ID này khác với ID Trò chơi tham chiếu tới ID Unity nội bộ của nguồn

### Chuyển đổi cho khách hàng dàn xếp
API Số liệu Thống kê Applifier đã ngừng cung cấp nhưng vẫn hoạt động đối với các khách hàng dàn xếp trong quá trình các đối tác dàn xếp cập nhật tính năng gọi API của họ. Nếu đối tác đấu giá trung gian không được liệt kê ở mục này, hãy liên hệ trực tiếp với họ để biết thêm thông tin.

Để cập nhật khóa API của bạn trong hệ thống đấu giá trung gi bạn cần có t  
hông tin sau:
* **ID gốc của Tổ chức** (nằm trong [Bảng điều khiển hoạt động](https://dashboard.unity3d.com/operate) trong mục **Cài đặt**).
* **Khóa API Thông số Kiếm tiền** (nằm trong [Bảng điều khiển hoạt động](https://dashboard.unity3d.com/operate) trong mục **Xuất dữ liệu quảng cáo** > **Truy cập API**).

#### Cập nhật khóa API của bạn trong MAX
1. Trong bảng điều khiển MAX, chọn **Mạng** trên thanh điều hướng bên trái, sau đó là **Cài đặt** Unity.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/MAXupdate1.png)
2. Nhấn vào đường dẫn để kết nối lại mạng với thông tin truy cập mới.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/MAXupdate2.png)
3. Nhập **ID gốc của Tổ chức** và **Khóa API Thông số Kiếm tiền** từ Bảng điều khiển hoạt động của Unity, rồi nhấn **Lưu**. <br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/MAXupdate3.png)

MAX sẽ tự động chuyển sang gọi API báo cáo mới của Unity.

#### Cập nhật khóa API của bạn trong MoPub
1. Trong bảng điều khiển MoPub, sửa các cài đặt mạng của **Unity Ads**.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/MoPubUpdate1.png) 
2. Trong thẻ "Cài đặt mạng", hãy đảm bảo rằng công tắc **Truy cập báo cáo** đang bật.
3. Nhập **ID gốc của Tổ chức** và **Khóa API Thông số Kiếm tiền** từ Bảng điều khiển hoạt động của Unity.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/MoPubUpdate2.png)

MoPub sẽ tự động chuyển sang gọi API báo cáo mới của Unity.

#### Cập nhật khóa API của bạn trong IronSource
1. Trong bảng điều khiển IronSource, chọn **Kiếm tiền** > **THIẾT LẬP** > **Mạng SDK**.
2. Chọn **Unity Ads** trên danh sách các mạng có sẵn.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/IronsourceUpdate1.png)
3. Trong cửa sổ Cài đặt Tài khoản, nhập **ID gốc của Tổ chức** và **Khóa API Thông số Kiếm tiền** từ Bảng điều khiển hoạt động của Unity.

IronSource sẽ tự động chuyển sang gọi API báo cáo mới của Unity.

#### Cập nhật khóa API của bạn trong AdMob
1. Trong bảng bảng điều khiển AdMob, chọn **Dàn xếp** trên phần điều hướng bên trái.
2. Chọn thẻ **NGUỒN QUẢNG CÁO**. 
3. Xác định **Unity Ads** trong danh sách đổ xuống, rồi chọn **Sửa** trong cột Thông tin truy cập mạng.<br><br>\!\[\]( https://github.com/Applifier/unity-ads/wiki/resources/AdmobUpdate1.png)
4. Trong cửa sổ chỉnh sửa, nhập **ID gốc của Tổ chức** và **Khóa API Thông số Kiếm tiền** từ Bảng điều khiển hoạt động của Unity.

AdMob sẽ tự động chuyển sang gọi API báo cáo mới của Unity.

#### Hỗ trợ
Để xem thêm các câu hỏi liên quan đến quá trình chuyển đổi, vui lòng [liên hệ với bộ phận hỗ trợ](mailto:unityads-support@unity3d.com).

## Sử dụng API Thông số Applifier
**Lưu ý**: API của Applifier được hỗ trợ, nhưng sẽ ngưng hoạt động trong tương lai. Unity khuyên bạn nên [chuyển sang](#migrating-from-the-applifier-api) API mới.

API của Applifier hoạt động ở hai bước:

1. Người dùng thực hiện \[yêu cầu `GET`\](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) tới máy chủ xác thực. Sau khi xác thực thành công, máy chủ sẽ phản hồi bằng thông báo chuyển hướng HTTP 302, trong đó chứa địa chỉ URL cuối cùng của máy chủ số liệu thống kê.
2. Khi người dùng thực hiện yêu cầu `GET` với URL đã ký, máy chủ phản hồi bằng dữ liệu đã yêu cầu trong phần nội dung của thông báo dưới định dạng CSV.

### Xác thực
API này sử dụng khóa từ Bảng điều khiển Nhà phát triển. Cách tìm:

1. Trên [Bảng điều khiển hoạt động](https://operate.dashboard.unity3d.com), hãy đảm bảo rằng bạn đang xem Bảng điều khiển tổ chức (hay nói cách khác là bạn đang không chọn Dự án cụ thể nào).
2. Chọn **Xuất dữ liệu quảng cá**o trên thanh điều hướng bên trái để mở rộng các tùy chọn, rồi chọn** Truy cập AP**I.

Bạn phải điền Khóa API vào yêu cầu GET xác thực dưới dạng tham số `apikey`.

Sau khi xác thực thành công, máy chủ sẽ phản hồi bằng thông báo chuyển hướng HTTP 302. Nhận URL chuyển hướng từ tiêu đề HTTP `Location`.
 
URL chuyển hướng lấy dữ liệu. Đây là hành vi HTTP tiêu chuẩn được tất cả các máy khách HTTP hỗ trợ. Ví dụ, yêu cầu sau đây được trực tiếp xuất tập tin ra bảng điều khiển: 
 
```
curl -L 
"https://gameads-admin.applifier.com/stats/monetization-api?apikey=APIKEY" 
``` 

Để truy xuất dữ liệu từ máy chủ số liệu thống kê, bạn phải dùng một chữ ký URL hợp lệ. Nếu xác thực thất bại, máy chủ xác thực sẽ phản hồi bằng tiêu đề OK HTTP/1.1. 200 và thông báo lỗi trong phần nội dung:
 
```
{"error":"Authentication error","responseCode":500,"status":"error"}
```

### Định dạng của Yêu cầu
API số liệu thống kê kiếm tiền hỗ trợ định dạng yêu cầu sau đây:

```
https://gameads-admin.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```

Ví dụ:

```
curl -L 
"https://gameads-admin.applifier.com/stats/monetization-api?apikey=a0db664ac99b65cb4h1825e878e06472477dd067752dbeec828cb3b14vb723ee&splitBy=zone,country&fields=adrequests,available,views,revenue&start=2016-01-01&end=2016-10-01&scale=day&sourceIds=1003843" > ~/Desktop/UnityAdsMonetization.csv
```

### Chia dữ liệu
Để chia dữ liệu của bạn, hãy chỉ rõ các tham số sau:

| **Tham số** | **Mô tả** |
| :------------ | :-------------- |
|`<apikey>`|Khóa xác thực API được truy xuất từ Bảng điều khiển Nhà phát triển.|
|`<fields>`|Danh sách được phân cách bằng dấu phẩy xác định các cột của các trường có sẵn:<br><br><ul><li>`adrequests`</li> <li>`available`</li> <li>`started`</li> <li>`views`</li> <li>`revenue`</li> <li>`platform`</li> <li>`all`</li></ul><br>**Lưu ý**: Nếu bạn để giá trị trống, tham số sẽ có giá trị mặc định là `all`. Để mô tả chi tiết từng thông số, hãy xem phần [Giải thích các thông số Unity Ads](#understanding-unity-ads-metrics) dưới đây. |
|`<splitbyfields>`|Danh sách được phân cách bằng dấu phẩy mở rộng các hàng, chia dữ liệu theo các trường sau:<br><br><ul><li>`source`</li> <li>`zone`</li>	<li>`country`</li></ul><br>**Lưu ý**: khu vực nghĩa là Vị trí đặt quảng cáo Nếu bạn để giá trị trống, tham số sẽ có giá trị mặc định là `country`. Hãy sử dụng `splitBy=none` nếu bạn không muốn chia dữ liệu của mình.|
|`<scale>`|Giá trị chia dữ liệu theo mốc thời gian. Mỗi ngày sẽ phân tách tại thời điểm 00:00 UTC.<br><br><ul><li>`hour`</li> <li>`day`</li> <li>`week`</li> <li>`month`</li> <li>`quarter`</li> <li>`year`</li> <li>`all`</li></ul><br>**Lưu ý**: `all` gỡ phương thức chia theo mốc thời gian, trả lại tổng giá trị trong phạm vi thời gian xác định. Nếu bạn để giá trị trống, tham số sẽ có giá trị mặc định là `day`.| 
|`<start>` & `<end>`|Thời điểm bắt đầu và kết thúc của mỗi tập dữ liệu.<br><br>**Lưu ý**: Các số âm biểu hiện các ngày có liên quan đến ngày hiện tại (Ví dụ: `“start=-7”` biểu thị là 7 ngày trước). Chuỗi ngày sử dụng [định dạng ISO](https://en.wikipedia.org/wiki/ISO_8601) (Ví dụ: `2017-12-17T14:00:00.000Z`). Ngày bắt đầu và kết thúc được làm tròn đến hết giờ tiếp theo (Ví dụ: `14:00:05.000Z`làm tròn đến )`15:00:00.000Z`.|
|`<sourceIds>`|Danh sách ID trò chơi nguồn được phân cách bằng dấu phẩy làm cơ sở để lọc kết quả.<br><br>**Lưu ý**: Theo thiết lập mặc định, tham số này trả về tất cả các ID liên quan. Ví dụ, `sourceIds=1003843` lọc ra các kết quả để chỉ hiển thị dữ liệu có liên quan đến ID trò chơi này.| 

**Lưu ý**: Việc chia dữ liệu theo nhiều khía cạnh làm kích thước CSV tăng theo số mũ, có thể khiến một số tập dữ liệu lớn bị quá thời gian chờ. Yêu cầu bị quá thời gian chờ nếu máy chủ mất hơn 60 giây để xử lý yêu cầu.

Để xem thêm các câu hỏi liên quan đến API của Applifier, vui lòng [liên hệ với bộ phận hỗ trợ](mailto:unityads-support@unity3d.com).

## Giải thích các thông số Unity Ads
### Thuật ngữ
#### Yêu cầu quảng cáo
Máy khách trò chơi gửi _yêu cầu quảng cáo_ đến mạng lưới Unity Ads trong quá trình khởi tạo SDK. Nếu có sẵn quảng cáo, bộ nhớ đệm quảng cáo và máy chủ sẽ đáp ứng yêu cầu đã nhận. Khi người chơi xem quảng cáo trên bộ nhớ đệm, máy khách trò chơi sẽ gửi yêu cầu mới.

#### Khởi chạy quảng cáo (xem thêm mục Lượt xem)
Đếm lượt _khởi chạy quảng cáo_ khi bắt đầu phát video. Con số này thường được gọi là _lượt xem_. Chất lượng của lượt xem do trò chơi của bạn tạo ra sẽ chi phối doanh thu mà bạn kiếm được.

#### Có sẵn
Quảng cáo _có sẵn_ là phản hồi thành công cho một yêu cầu quảng cáo.

#### eCPM (Effective Cost per Mille - Chi phí hiệu quả trên 1000 lượt xem)
_eCPM_ là doanh thu bình quân mà trò chơi của bạn kiếm được trên mỗi 1000 _lượt xem_. Giá trị này phụ thuộc vào giá chào bán của các quảng cáo hiển thị trong trò chơi và hiệu suất tổng thể của các quảng cáo đó; bạn có thể hiểu giá trị này là đại diện chung cho giá trị của chỗ trống quảng cáo đối với đơn vị quảng cáo của bạn. 

#### Tỷ lệ thực thi
_Tỷ lệ thực thi_ là tỷ lệ quảng cáo _có sẵn_ được đáp ứng chia cho số _yêu cầu quảng cáo_. Unity Ads thường có tỷ lệ thực thi 95%+ mặc dù một số yếu tố như khu vực và cơ sở người chơi có thể làm giảm con số này.

Unity Ads có tỷ lệ thực thi toàn cầu đạt hơn 95%, nhưng một số vùng ngoài nước Mỹ và châu Âu có thể có kho quảng cáo nhỏ hơn nên không phải lúc nào cũng có sẵn quảng cáo. Điều quan trọng là bạn phải kiểm tra xem có sẵn quảng cáo trước khi hiển thị quảng cáo cho người dùng của mình hay không.

Để xem thêm gợi ý tối đa hóa lượt xem, hãy xem [hướng dẫn cách tốt nhất](https://unityads.unity3d.com/help/resources/best-practices).

#### Lượt xem (xem thêm mục Khởi chạy quảng cáo)
_Lượt xem_ biểu thị số lần lấy quảng cáo từ máy chủ và đếm mỗi khi bắt đầu phát video. Lượt xem tạo ra doanh thu, tuy nhiên chất lượng của lượt xem có sự khác nhau (xem mục _giải thích dữ liệu_ dưới đây). 

#### Lượt xem hoàn chỉnh
_Lượt xem hoàn chỉnh_ đếm số lượt khi người chơi xem toàn bộ video quảng cáo.

### Giải thích dữ liệu
Phần sau đây đưa ra thông tin chi tiết cho một số mối tương quan hữu ích giữa các yếu tố dữ liệu cần cân nhắc.

#### Yêu cầu quảng cáo nhưng không có khởi chạy quảng cáo
Chế độ thử nghiệm có thể gây ra sự cố này. Hãy kiểm tra để đảm bảo bạn đã tắt. 

#### eCPM thấp
Con số này phản ánh sự pha trộn giữa số lượng và chất lượng của lượt xem mà trò chơi của bạn cung cấp; hãy cân nhắc xem lại thiết kế tích hợp và chiến lược tiếp thị của bạn. Các loại tương tác người dùng sau đây được liệt kê theo thứ tự tăng dần về chất lượng và tiềm năng tạo doanh thu:
 
1. Khởi chạy quảng cáo (người chơi kích hoạt quảng cáo)
2. Lượt xem hoàn chỉnh (người chơi xem đến cuối quảng cáo)
3. Lượt nhấn (người chơi nhấn vào quảng cáo, dẫn tới liên kết sản phẩm bên ngoài)
4. Lượt cài đặt (người chơi nhấn vào trang sản phẩm bên ngoài và cài đặt sản phẩm) 

Hãy lưu ý điều này khi bạn cân chắc chiến lược kiếm tiền của mình. Vui lòng xem [hướng dẫn cách tốt nhất](https://unityads.unity3d.com/help/resources/best-practices) của chúng tôi để biết thêm những gợi ý tích hợp.

#### Lượt xem thấp: tỷ lệ yêu cầu quảng cáo:
Tỷ lệ yêu cầu quảng cáo thấp có thể biểu thị rằng SDK Quảng cáo đang khởi chạy thường xuyên hơn việc người chơi xem quảng cáo trong trò chơi của bạn. Yêu cầu quảng cáo sẽ đếm khi SDK khởi chạy bằng ID Trò chơi của bạn và yêu cầu quảng cáo trên mạng lưới, từ đó trả về quảng cáo để lưu vào bộ nhớ đệm. Nếu người chơi chưa từng xem các quảng cáo đó, hãy cân nhắc các chỉnh sửa sau đây đối với thiết kế tích hợp của bạn: 

* Tăng thêm cơ hội hoặc tạo ra cơ hội có tiềm năng hơn để người chơi xem quảng cáo.
* Đưa ra mức thưởng cao hơn khi người chơi chọn xem quảng cáo có thưởng. 

Vui lòng xem Hướng dẫn cách tốt nhất của chúng tôi để biết thêm những gợi ý về tích hợp.

#### Không có yêu cầu quảng cáo, khởi chạy hoặc lượt xem (báo cáo trống)
Hãy kiểm tra lại xem Dịch vụ gửi quảng cáo có bật hay không và bạn có gọi **ID Trò chơi** chính xác khi khởi chạy Quảng cáo hay không.