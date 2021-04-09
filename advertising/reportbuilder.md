/\*  
Tiêu đề: Trình tạo báo cáo
Phân loại: 15  
\*/

LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu Bảng điều khiển tập trung hợp nhất mới. Tham khảo [Hướng dẫn sử dụng bảng điều khiển mới](https://unityads.unity3d.com/help/The-New-Dashboard) để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới. 

## Tổng quan

Bài viết này mang đến cái nhìn toàn diện về từng cài đặt cho chiến dịch của bạn.

* [Làm việc với Bảng điều khiển](#working-with-dashboards) 
* [Làm việc với Khối dữ liệu](#working-with-data-cubes)
* [Làm việc với các tiêu chí](#dimensions)
* [Làm việc với các chỉ số](#measure-metrics-)
* [Ví dụ và Bí quyết](#examples-and-tips)

Trình tạo báo cáo là một công cụ báo cáo đơn giản dạng kéo-thả dễ sử dụng được cung cấp trong   [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com/). Hãy sử dụng tính năng minh họa dữ liệu bằng hình ảnh của Trình tạo báo cáo để:

* Phân tích các chỉ số hiệu suất và thu nhận thông tin chuyên sâu trong dữ liệu chiến dịch của bạn.

* Minh họa dữ liệu bằng hình ảnh với các tùy chọn biểu đồ tùy thích.

* Khắc phục hiệu suất của chiến dịch.

* Lọc dữ liệu theo các phương thức mang lại thông tin chuyên sâu có thể vận dụng vào hành động.  

* So sánh dựa trên một hoặc nhiều tiêu chí.

Hãy sử dụng Trình tạo báo cáo như một công cụ độc lập hoặc để bổ trợ cho các công cụ thông tin kinh doanh của riêng bạn, bao gồm các dữ liệu mà bạn đã thu thập bằng [API Số liệu Thống kê Quảng cáo](https://unityads.unity3d.com/help/advertising/stats-api) của Unity.  

Truy cập Trình tạo báo cáo từ menu bên trái của   [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com/). Trang đích hiển thị hai mục [KHỐI DỮ LIỆU](#working-with-data-cubes) và [BẢNG ĐIỀU KHIỂN](#working-with-dashboards).

* Khối dữ liệu cung cấp bộ lọc báo cáo chi tiết để bạn có thể phân tích sâu và dễ dàng sửa đổi nội dung hiển thị.

* Bảng điều khiển cung cấp cái nhìn tổng quan toàn diện về hiệu suất của chiến dịch.

![Bảng điều khiển ban đầu](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_0.png)

Bảng điều khiển cung cấp cái nhìn toàn diện về chiến dịch của bạn, đồng thời các khối dữ liệu sẽ giúp bạn phân tích sâu và lọc trên [35 tiêu chí](#dimensions) và hơn 10 [chỉ số](#metrics).

## Làm việc với Bảng điều khiển

Để bắt đầu xem toàn cảnh, hãy nhấn vào **Minh họa hiệu suất** dưới **BẢNG ĐIỀU KHIỂN**. 

![Minh họa hiệu suất](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_1.png)

Bảng điều khiển đầu tiên mà bạn thấy là Tổng quan.  Dưới mỗi giá trị, bạn sẽ thấy một giá trị dương hoặc âm  phản ánh sự khác biệt giữa giai đoạn này và giai đoạn tương tự trước đó. Để giúp bạn nhận ra xu hướng, các giá trị dương có màu xanh lá, còn giá trị âm có màu đỏ, kèm theo mũi tên chỉ xuống. 

### Chỉ số

Mục trên cùng cung cấp thông tin tổng quan về hiệu suất chiến dịch tích lũy trong khoảng thời gian xác định (mặc định là **7 ngày vừa qua**). Thông tin tổng quan theo dõi các chỉ số sau đây:

* **Lượt chạy**: Số lần người dùng xem quảng cáo của bạn. Số lượt chạy thường được gọi là **lượt xem**.

* **Lượt cài đặt:** Số lượt cài đặt phát sinh từ quảng cáo của bạn.

* **Chi tiêu:** Tổng ngân sách đã chi tiêu trong giai đoạn này dựa trên số lượt cài đặt và chi phí cho mỗi lượt cài đặt.

* **eCPM:** Chi phí hiệu quả trên 1.000 lượt xem là chi phí ước tính để đạt được 1.000 lượt xem.

* **CPI:** Chi phí cho mỗi lượt cài đặt

* **CVR (Lượt cài đặt/Lượt chạy):** Tỷ lệ chuyển đổi là tổng số lượt cài đặt chia cho số lượt chạy hoặc lượt xem.  

### Thay đổi bộ lọc của bảng điều khiển

Bạn có thể thay đổi bảng điều khiển, khoảng thời gian và các bộ lọc khác.

![Bộ lọc của bảng điều khiển](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_2.png)

**1** - Sử dụng menu bên trái để chọn bảng điều khiển:

* Tổng quan (mặc định)

* Phân tích quảng cáo

* Phân tích nguồn

* Audience Pinpointer - ROAS

* Audience Pinpointer - Retention

**2** - Nhấn vào \*\*7 ngày vừa qua\*\* để chọn trong danh sách các lựa chọn lọc khoảng thời gian để hiển thị.

Nhấn vào biểu tượng **+** để chọn trong danh sách các [tiêu chí](#dimensions) để lọc.  

### Đặt múi giờ, bộ nhớ đệm và tần suất cập nhật

Nhấn vào biểu tượng cài đặt ở góc trên bên phải để thiết lập múi giờ, tần suất cập nhật và tùy chọn bộ nhớ đệm.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_3.png" width="300" height="500" style="border: 1px solid black;">

**1 - ** Đặt múi giờ cho giai đoạn hiển thị dữ liệu.

**2 -** Đặt tần suất làm mới dữ liệu. Bạn có thể nhấn vào biểu tượng làm mới bất kỳ lúc nào để cập nhật dữ liệu thủ công.

**3 -** Đặt tùy chọn bật bộ nhớ đệm.

**4 -** Nhấn vào **Xem bản chất** để xem biểu thức lập trình của bộ lọc dữ liệu.

### Chuyển sang Khối dữ liệu

Trong quá trình kéo xuống trên bảng điều khiển hiệu suất, bạn sẽ thấy các bảng biểu khác. Nhấn vào biểu tượng có mũi tên kép để mở rộng bất kỳ mục nào trong mục Tổng quan hiệu suất. Thao tác này sẽ chuyển sang chế độ Khối dữ liệu để bạn có thể phân tích sâu hơn.    

![Chuyển sang chế độ khối dữ liệu](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_4.png) 

### So sánh các khoảng thời gian

Giá trị xanh hoặc đỏ dưới mỗi chỉ số cho thấy delta dương hoặc âm (thay đổi) trong khoảng thời gian tương tự, cả dưới dạng số và tỷ lệ phần trăm.

Ví dụ: Hình ảnh dưới đây hiển thị số lượt chạy trong các chiến dịch của bạn trong 7 ngày qua, so với khoảng thời gian 7 ngày trước đó.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_5.png" border="5">

Trong trường hợp này, quảng cáo của bạn đã được xem 3 triệu lần, đại diện cho mức tăng 646.256 (hoặc 24,1%) lượt xem quảng cáo so với khoảng thời gian 7 ngày trước đó. Để biết thêm thông tin, hãy xem mục [so sánh](#spotting-trends-with-compare).

## Làm việc với Khối dữ liệu

Để lập báo cáo tùy chỉnh, hãy chọn Khối dữ liệu mà bạn muốn.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_6.png">

Khối dữ liệu cho phép bạn khám phá và minh họa dữ liệu dưới các góc độ khác nhau, các chỉ số tùy chỉnh, các loại biểu đồ, tiêu chí và các hiển thị.

### Sử dụng các tiêu chí để tùy chỉnh báo cáo

Khi bạn mở Khối dữ liệu, danh sách các [tiêu chí](#dimensions) sẽ xuất hiện ở cột bên trái.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_7.png">

Thêm các tiêu chí làm khối tạo lập báo cáo của bạn. Hãy sử dụng trường **BỘ LỌC **để giới hạn phạm vi dữ liệu xuất hiện trong báo cáo và trường **HIỂN THỊ **để xác định trường dữ liệu nào sẽ xuất hiện trong báo cáo. 

**Lưu ý**: Tiêu chí có thể xuất hiện trong cả thanh BỘ LỌC và HIỂN THỊ.

**Ví dụ: ** Giả sử bạn muốn nghiên cứu một phần các quốc gia là nơi bạn đang chạy chiến dịch. Hãy kéo tiêu chí quốc gia vào thanh BỘ LỌC rồi chọn quốc gia mà bạn muốn thêm. Sau đó, để xem các quốc gia được liệt kê dưới dạng tiêu đề cột và để có thể sắp xếp theo tiêu chí đó, hãy kéo "quốc gia" vào thanh HIỂN THỊ.
 
Để áp dụng cả các tiêu chí vào báo cáo của bạn:

* kéo tiêu chí từ cột bên trái sang biểu tượng **+ ** trong thanh BỘ LỌC hoặc HIỂN THỊ. 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_8.png">

* làm nổi bật tiêu chí trong bảng bên trái rồi sử dụng menu ngữ cảnh để chọn **Bộ lọc** hoặc **Hiển thị**. Nút **Thêm **còn cho phép bạn sắp xếp cách hiển thị dữ liệu và giới hạn nội dung hiển thị. 

#### Làm việc với thanh BỘ LỌC

Khi bạn kéo tiêu chí vào thanh BỘ LỌC, cửa sổ pop-up sẽ xuất hiện: 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_9.png">

Ảnh này minh họa báo cáo chỉ hiển thị dữ liệu iOS và chỉ có dữ liệu trong vòng 30 ngày qua. Bảng này xuất hiện sẽ liệt kê các kết quả theo phiên bản HĐH.

Để biết thêm về việc sàng lọc kết quả, hãy xem mục [Sử dụng bộ lọc](#using-filters).

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_10.png">

#### Làm việc với thanh HIỂN THỊ

* Di chuyển các tiêu chí trên thanh HIỂN THỊ theo thứ tự mà bạn muốn hiển thị kết quả. 
* Sau khi bạn kéo một tiêu chí vào thanh HIỂN THỊ, màn hình sẽ thay đổi để phản ánh trường mới này.  

#### Tiêu chí

<table>
  <tr>
    <td>**Dimension**</td>
    <td>**Description**</td>
  </tr>
  <tr>
    <td>Time</td>
    <td>The time period for which to display data (default is Latest 7 days)</td>
  </tr>
  <tr>
    <td>Country</td>
    <td>The user’s country</td>
  </tr>
  <tr>
    <td>Platform</td>
    <td>The user’s platform (Android or iOS)</td>
  </tr>
  <tr>
    <td>Campaign Set ID</td>
    <td>The unique numerical identifier of the app plus platform combination.</td>
  </tr>
  <tr>
    <td>Campaign Set Name</td>
    <td>The name of the app plus platform combination.</td>
  </tr>
  <tr>
    <td>Campaign ID</td>
    <td>The unique identifier of individual campaigns</td>
  </tr>
  <tr>
    <td>Campaign Name</td>
    <td>The names of included campaigns</td>
  </tr>
  <tr>
    <td>Campaign Type</td>
    <td>The bid type of the campaign (e.g. standard CPI, ROAS, or Retention)</td>
  </tr>
  <tr>
    <td>Creative Pack ID</td>
    <td>The unique identifier of the creative pack (including ad format and end card)</td>
  </tr>
  <tr>
    <td>Creative Pack Name</td>
    <td>The name of the creative pack, which is the content of your ad campaign. </td>
  </tr>
  <tr>
    <td>Creative Type </td>
    <td>The type of creative (video or playable) </td>
  </tr>
  <tr>
    <td>Video Orientation </td>
    <td>The screen orientation of the creative (portrait or landscape)</td>
  </tr>
  <tr>
    <td>Device Language</td>
    <td>The language settings of the device</td>
  </tr>
  <tr>
    <td>Device Orientation </td>
    <td>The screen orientation of the device (portrait or landscape)</td>
  </tr>
  <tr>
    <td>Device Type (Apple)</td>
    <td>The specific device type where the ad serves (iPhone 7, iPhone 9; limited to Apple only)</td>
  </tr>
  <tr>
    <td>Limited Ad Tracking (iOS)</td>
    <td>The LAT setting of the device (enabled or disabled) </td>
  </tr>
  <tr>
    <td>Screen density </td>
    <td>How many pixels appear within a constant area of the display. See [Android pixel size  documentation](https://developer.android.com/training/multiscreen/screendensities). </td>
  </tr>
  <tr>
    <td>Screen Size (Android)</td>
    <td>Amount of physical space available for displaying an interface. See [Android screen size documentation](https://developer.android.com/training/multiscreen/screensizes). </td>
  </tr>
  <tr>
    <td>OS Version</td>
    <td>The device’s operating system version</td>
  </tr>
  <tr>
    <td>Connection Type</td>
    <td>The way you are connected to the internet (WIFI or Cellular).</td>
  </tr>
  <tr>
    <td>Source App ID</td>
    <td>The alpha-numeric identifier of the app that displayed your ad</td>
  </tr>
  <tr>
    <td>Source Category</td>
    <td>The app store category of the app that displayed your ad</td>
  </tr>
  <tr>
    <td>COPPA</td>
    <td>Indicates whether the source app’s target audience is under 13 years old in the United States in accordance with COPPA compliance</td>
  </tr>
  <tr>
    <td>Target Store ID</td>
    <td>The identifier of the app listing on the Google Play or Apple App store</td>
  </tr>
  <tr>
    <td>Target Game ID</td>
    <td>The unique identifier of the target (advertised app)</td>
  </tr>
  <tr>
    <td>Target Game Name</td>
    <td>The target (advertised app) name</td>
  </tr>
  <tr>
    <td>Target Game Category </td>
    <td>The app store category of the game or app being advertised</td>
  </tr>
  <tr>
    <td>Source Bids Enabled </td>
    <td>Indicates whether the source bidding feature is enabled</td>
  </tr>
  <tr>
    <td>Start Attribution Enabled </td>
    <td>Start (Impression) is fired when the ad starts</td>
  </tr>
  <tr>
    <td>View Attribution Enabled </td>
    <td>Completed view is fired when the ad ends</td>
  </tr>
  <tr>
    <td>Click Attribution Enabled </td>
    <td>Click event is fired when the user clicks the download button</td>
  </tr>
  <tr>
    <td>Organization ID</td>
    <td>Unique identifier of the account Organization</td>
  </tr>
</table>

### Sử dụng bộ lọc

Áp dụng các bộ lọc vào dữ liệu để nhận thông tin chuyên sâu mạnh mẽ về hiệu suất của chiến dịch. Bạn có thể áp dụng các bộ lọc cho bất kỳ [tiêu chí] nào(#dimensions). Để tinh chỉnh bộ lọc, hãy kéo một tiêu chí vào biểu tượng **+** trên trường BỘ LỌC rồi nhấn vào để mở menu ngữ cảnh.

Áp dụng các tham số bằng các thao tác sau:

<table>
  <tr>
    <td>**Operation**</td>
    <td>**Description**</td>
    <td>**Example**</td>
  </tr>
  <tr>
    <td>Include</td>
    <td>Use this operation to include the selected dimension parameters in your report. Anything not checked is excluded from the report for the corresponding dimension.</td>
    <td>To isolate campaign data for Android users:
<ol>
<li>Add the **Platform** dimension to your filters.</li>
<li>In the operations dropdown, select **Include**.</li>
<li>Select **Android** from the dimension parameters, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Exclude</td>
    <td>Use this operation to exclude the selected dimension parameters from your report. Anything not checked is included in the report for the corresponding dimension.</td>
    <td>To isolate campaign data for users that are not in the U.S.:
<ol>
<li>Add the **Country** dimension to your filters.</li>
<li>In the operations dropdown, select **Exclude**.</li>
<li>Select **US** from the dimension parameters, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Contains</td>
    <td>Use this operation to include any dimension parameters containing a partial string.</td>
    <td>To isolate campaign data for users that are running some version of the iOS 13 operating system:
<ol>
<li>Add the **OS Version** dimension to your filters.</li>
<li>In the operations dropdown, select **Contains**.</li>
<li>Type **13** in the dimension parameters search bar, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Regex </td>
    <td>Use this operation to specify custom or compound parameters to include in your report. Some common examples include fuzzy matches, grouping, and &quot;or&quot; statements.

For more information, see section on [regular expressions](#regular-expressions-regex-).</td>
    <td>To isolate campaign data for three specific target games:
<ol>
<li>Add the **Target Game ID** dimension to your filters.</li>
<li>In the operations dropdown, select **Regex**.</li>
<li>Type **^exampleID1$|^exampleID2$|^exampleID3$** in the dimension parameters search bar, then click **Okay**.</li></ol></td>
  </tr>
</table>

#### Biểu thức chính quy (REGEX)

Các bộ lọc của Trình tạo báo cáo hỗ trợ biểu thức chính quy và chuỗi các ký tự xác định thói quen tìm kiếm. Để áp dụng các thao tác regex vào một tiêu chí bộ lọc, hãy chọn **Regex** từ menu thả xuống của thao tác xuất hiện khi bạn nhấn vào một tiêu chí trên THANH BỘ LỌC.

![Chọn regex](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_11.png)

Đối số regex có phân biệt dấu cách và viết hoa, viết thường. Để biết thêm thông tin về cách sử dụng, hãy đọc các ví dụ sau đây về [biểu thức chính quy](https://en.wikipedia.org/wiki/Regular_expression).

##### **Ví dụ về Regex**

Giả sử như bạn có chế độ xem báo cáo mặc định hiển thị tất cả dữ liệu từ tất cả các chiến dịch trong vòng 7 ngày qua và bạn muốn xem các chiến dịch cụ thể.

Đầu tiên, hãy kéo **Tên chiến dịch** từ bảng **TIÊU CHÍ** sang trường **HIỂN THỊ**:

![Sử dụng chế độ hiển thị](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_12.png)

Nếu bạn muốn nghiên cứu riêng những chiến dịch đó với các từ Trang trại hay Thành phố thì sao? Để làm điều này, hãy thêm bộ lọc **Tên chiến dịch**, sử dụng tùy chọn **Regex ** với từ khóa "Trang trại|Thành phố":

![Ví dụ về regex](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_13.png)

Khi bạn nhấn **OK** sẽ chỉ hiển thị tên chiến dịch có chứa đoạn văn bản nhất định.

### Làm việc với các chỉ số

Bảng bên phải hiển thị các cài đặt **ĐO**. Nhấn vào biểu tượng các tùy chọn quá tải để so sánh hoặc lọc theo các chỉ số riêng biệt và menu thả xuống để chọn tiêu chí  nào  để áp dụng.  

![Lựa chọn bộ lọc](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_14.png)

#### **Đo (chỉ số)**
Bạn có thể áp dụng các chỉ số sau vào bảng đo lường của mình.

<table>
  <tr>
    <td>Metric</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Starts</td>
    <td>Start (Impression) is fired when the ad starts</td>
  </tr>
  <tr>
    <td>Views</td>
    <td>The number of times people watched the entire ad </td>
  </tr>
  <tr>
    <td>Clicks</td>
    <td>The number of times people clicked on the button to install a game. </td>
  </tr>
  <tr>
    <td>Installs</td>
    <td>The number of times people actually installed an app. </td>
  </tr>
  <tr>
    <td>Spend</td>
    <td>Budget spent based on number of installs and cost per install </td>
  </tr>
  <tr>
    <td>eCPM (effective cost per mille)</td>
    <td>Estimated cost per 1,000 impressions.  </td>
  </tr>
  <tr>
    <td>CPI ($)</td>
    <td>Cost per Install </td>
  </tr>
  <tr>
    <td>CTR (Clicks Starts)</td>
    <td>Clickthrough rate, or the number of times users clicked the install link divided by the number of impressions.</td>
  </tr>
  <tr>
    <td>CVR (Installs/Starts)</td>
    <td>Conversion rate, or the number of installs divided by the number of impressions. </td>
  </tr>
  <tr>
    <td>View Completion Rate</td>
    <td>The number of views divided by the number of starts. </td>
  </tr>
</table>

#### Phát hiện xu hướng bằng tính năng SO SÁNH

Nhấn vào **SO SÁNH** để xem những thay đổi trong các khung thời gian khác nhau. Điều này có thể giúp bạn phân tích sâu và hiểu tác động của hiệu suất.

![Các khoảng thời gian](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_15.png)

Hãy sử dụng tính năng này để phát hiện xu hướng. Các chỉ báo màu đỏ và xanh hiển thị thay đổi là dương (xanh) hay âm (đỏ) để bạn có thể xem lướt qua hiệu suất.

![so sánh r-builder](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_16.png)

![so sánh r-builder2](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_17.png)

#### Loại biểu đồ

Khi bạn thêm hoặc bớt tiêu chí, Trình tạo báo cáo có thể tự động thay đổi thành dạng biểu đồ có thể xử lý dữ liệu của bạn hiệu quả hơn. Bạn có thể đổi lại hoặc chọn kiểu biểu đồ khác bằng cách nhấn vào chỉ báo minh họa dữ liệu. Khi bạn thay đổi kiểu biểu đồ, Trình tạo báo cáo có thể nhắc bạn thêm hoặc bớt tiêu chí.

Để xem các loại biểu đồ khác nhau có sẵn, hãy nhấn vào kiểu biểu đồ hiện hành.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_18.png" width="300" height="600">

#### Yêu cầu với biểu đồ

Khi bạn đổi kiểu biểu đồ, Trình tạo báo cáo sẽ hướng dẫn bạn thêm các tiêu chí bổ sung nếu cần.

<table>
  <tr>
    <td>Name</td>
    <td>Limitations and rules</td>
  </tr>
  <tr>
    <td>Overall</td>
    <td>This needs a Measure value but can be used with just a time filter and no dimension. </td>
  </tr>
  <tr>
    <td>Table</td>
    <td>At least one Dimension</td>
  </tr>
  <tr>
    <td>Grid</td>
    <td>Exactly two Dimensions</td>
  </tr>
  <tr>
    <td>Line Chart</td>
    <td>Requires a time dimension. </td>
  </tr>
  <tr>
    <td>Area Stack</td>
    <td>Requires a time dimension. </td>
  </tr>
  <tr>
    <td>Bar Chart</td>
    <td>Flexible, but you might want to limit this to dimensions with few types. </td>
  </tr>
  <tr>
    <td>Sunburst</td>
    <td>Flexible, but you might want to limit this to dimensions with few types.</td>
  </tr>
  <tr>
    <td>Heatmap</td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Treemap</td>
    <td>Flexible.  </td>
  </tr>
  <tr>
    <td>Sankey</td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Bubble Chart </td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Cross Tab</td>
    <td>At least two dimensions. </td>
  </tr>
  <tr>
    <td>Geo Marks
Geo Shades </td>
    <td>These are not in use at this time. </td>
  </tr>
</table>


# Ví dụ và Bí quyết

## Các câu hỏi mà bạn có thể hỏi dữ liệu

#### Tôi nên hỗ trợ phiên bản HĐH nào?

Vấn đề: Duy trì khả năng tương thích ngược (nghĩa là hoạt động trên các mức hệ điều hành cũ hơn) cho trò chơi và quảng cáo của bạn là một việc làm tốn kém. Tiếp tục hỗ trợ các hệ thống cũ hơn thì có đáng không? Hãy giả sử rằng bạn có câu hỏi này về các thiết bị iOS.

Đây là hai phương thức tìm ra câu trả lời.

**Phương pháp tầm nhìn lớn**

1. Sử dụng **Chiến dịch của tôi, **sẽ hiển thị tất cả các phiên bản HĐH trong 30 ngày qua bằng cách chọn các bộ lọc này:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_19.png" width="300" height="200">

Để thu hẹp kết quả về iOS, hãy kéo nền tảng vào BỘ LỌC rồi nhấn chọn HĐH:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_20.png" width="300" height="300">

2. Nhấn vào phần đầu của cột mà bạn nghĩ rằng sẽ giúp bạn có được câu trả lời. Bạn có thể sắp xếp lên trên hoặc xuống dưới:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_21.png">

Trong bảng này, bạn có thể xem nhanh để biết được các HĐH đang được sử dụng. Thông tin này hữu ích, nhưng không cung cấp thông tin bạn muốn để xem nhanh.  

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_22.png">

Nhấn vào tiêu đề bảng **Lượt cài đặt**.  Nếu Lượt cài đặt hiển thị mũi tên hướng lên, bạn sẽ thấy dữ liệu được sắp xếp với hệ điều hành ít được sử dụng nhất ở trên cùng. 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_23.png">

Để xem thông tin này sao cho hiệu quả, hãy thử nghiệm với các loại biểu đồ và thiết lập khác nhau như Biểu đồ cây. Hãy cân nhắc kết quả giới hạn ở top 5.  

#### Quảng cáo của tôi đạt hiệu quả ở đâu?

Sử dụng các cài đặt **Bộ lọc** và **Hiển thị** để tạo bảng như sau:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_24.png">

Khi xem lướt qua trang này, bạn sẽ thấy video quảng cáo đặt ở Úc đạt hiệu quả vượt trội:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_25.png">

Nhấn vào hàng có nhãn **video** để xem thêm thông tin này rồi nhấn vào **Chọn**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_26.png">

Bằng cách rút gọn những nội dung bạn đang xem thành AU và video, các bộ lọc ở trên cùng cũng thay đổi.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_27.png">

Nhưng thông tin này chưa đủ. Kéo **Tên chiến dịch** từ danh sách Tiêu chí vào thanh HIỂN THỊ.

Nhấn vào và sắp xếp theo tiêu đề để khám phá xem quảng cáo nào giúp AU đạt hiệu quả cao hơn. Sau đó bạn có thể áp dụng kiến thức này cho các chiến dịch khác:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_28.png">

#### Giới hạn nội dung hiển thị

Nếu bạn đang thấy nhiều hơn nội dung cần xem, bạn có thể giới hạn nội dung hiển thị. Ví dụ, nếu bạn muốn xem top 10 quốc gia trong biểu đồ, hãy nhấn vào tiêu chí **HIỂN THỊ **và đặt **Giới hạn** để rút gọn các yếu tố hiển thị:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_29.png">

#### Tìm hiểu thêm về so sánh theo thời gian

Để xem tình trạng lượt cài đặt và eCPM trong quý trước đó, hãy nhấn vào dấu ba chấm và chọn **So sánh**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_30.png">

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_31.png">

Để chọn giá trị khớp với bộ lọc thời gian hiện tại, hãy chọn **Khoảng thời gian trước**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_32.png" width="300" height="200">

### Gỡ tất cả bộ lọc và tiêu chí

Nhấn **Đặt lại** để gỡ tất cả bộ lọc, trừ khoảng thời gian.

## Để biết thêm thông tin

Trình tạo báo cáo sẽ cung cấp cho bạn thông tin chuyên sâu hữu ích. Vui lòng liên hệ với [bộ phận hỗ trợ](mailto:ads-support@unity3d.com) nếu bạn cần trợ giúp cách sử dụng hoặc cần thêm thông tin. 


