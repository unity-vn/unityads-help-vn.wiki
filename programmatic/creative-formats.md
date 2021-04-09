/*
Tiêu đề: Định dạng quảng cáo hỗ trợ
Mô tả: Thông số về định dạng quảng cáo hỗ trợ
Phân loại: 8
*/

Đấu giá Thống nhất hỗ trợ các định dạng [quảng cáo hiển thị](#static-display-ads) dạng tĩnh (HTML) và [video quảng cáo](#video-ads) (VAST). Bài viết này khái quát các thông số kỹ thuật và các phương pháp tốt nhất cho các đối tác Nền tảng bên cầu (DSP). 

## Quảng cáo hiển thị dạng tĩnh 
Hiển thị dạng tĩnh, xen kẽ hiển thị và quảng cáo hiển thị đều chỉ cùng một định dạng quảng cáo tại Unity [](https://unityads.unity3d.com/help/monetization/placements) vì những định dạng này thường được sử dụng cho các Vị trí xen kẽ có sản phẩm hình ảnh tĩnh. Định dạng này thường sử dụng ảnh kèm theo siêu liên kết hoặc sự kiện nhấn vào URL đích từ đơn vị quảng cáo. Ví dụ: 

`<a href="https://click-destination.com"><img src="https://ad-image.jpg"></a>` 

### Thông số quảng cáo hiển thị tĩnh 
Sau đây là các yêu cầu đối với định dạng quảng cáo hiển thị:

* Nội dung phải có định dạng là một đoạn nhỏ mã HTML (hoặc JS), không phải văn bản hoặc trang web HTML đầy đủ. 
* Nếu nội dung chỉ được tạo trên JavaScript, nội dung đó phải được bọc bằng các thẻ ```<script>```. 
* Unity SDK kết xuất ngôn ngữ đánh dấu quảng cáo trong chế độ xem dạng web toàn màn hình trên thiết bị di động. Tuy nhiên, đối tác quảng cáo chịu trách nhiệm phóng to và canh chỉnh nội dung vào trung tâm. Unity tải nội dung từ góc trên bên trái theo mặc định. Để tránh điều này, hãy sử dụng CSS để canh chỉnh nội dung của bạn vào trung tâm theo nhiều kích thước màn hình di động. 

Unity rất khuyến khích bạn tận dụng thông tin có sẵn trong [yêu cầu đặt giá](https://unityads.unity3d.com/help/programmatic/bid-requests) của Đấu giá Thống nhất để gửi các sản phẩm được tối ưu hóa cho thiết bị, nền tảng và kết nối mạng 

#### Ví dụ về quảng cáo hiển thị 
Ví dụ về HTML chứa siêu liên kết: 
```
<style>html, body { margin: 0; padding: 0; width: 100%; height: 100%; vertical-align: middle; } html { display: table; } body { display: table-cell; vertical-align: middle; text-align: center; -webkit-text-size-adjust: none; } </style><a href="https://click-link-with-tracking.com/click?with-click-information"><img src="https://host-url.com/display/ad_image.fig" width="320" height="480"></a><img height="1" width="1" src="https://impression-tracking.com/pixel?id=1234">
```

Ví dụ về HTML chứa tập lệnh JS: 
```
<script src="https://display-ad.com/ad-location-js-file"><script><style>some css style</style><img src="https://impression-pixel-url">
```

## Quảng cáo video 
Mẫu đặt video quảng cáo ([VAST](https://www.iab.com/guidelines/digital-video-ad-serving-template-vast-3-0/)) là lược đồ XML để đặt quảng cáo lên các trình phát video kỹ thuật số. Unity hỗ trợ VAST 3.0 (tiêu chuẩn do Cục Quảng cáo Internet ([IAB](https://www.iab.com/)) phát triển và duy trì) và tương thích ngược với bản 2.0 ngoại trừ một số tính năng. 

### Cách hoạt động của VAST trong Unity 
Mẫu XML VAST điển hình có chứa:

* Lượt xem và URL Lỗi để theo dõi từng sự kiện. 
* Thông tin về độ dài video và URL cho các sản phẩm được lưu trữ. 
* URL theo dõi video theo các sự kiện bắt đầu mở video, một phần tư, một nửa, ba phần tư và toàn bộ. 
* URL theo dõi lượt nhấn và URL đích theo sự kiện nhấn vào video. 
* Thông tin quảng cáo đồng hành tùy chọn cho URL sản phẩm video, theo dõi và nhấn vào. 

**Lưu ý**: Unity SDK phân tích VAST XML để thu hồi các tệp media video và kích hoạt các URL theo dõi liên quan. Việc định dạng XML đúng với sản phẩm media chính xác là rất quan trọng, nếu không SDK sẽ không thể kết xuất quảng cáo cho dù nhận được phản hồi giá VAST. 

### Thông số kỹ thuật video quảng cáo
Sau đây là các yêu cầu đối với video quảng cáo:

* Unity hỗ trợ VAST 2.0 và 3.0 cho video tuyến tính có quảng cáo đồng hành tùy chọn. 
* VAST InLine chứa tất cả các yếu tố cần thiết để kết xuất video quảng cáo. 
* VAST Wrapper chỉ định VAST XML khác với độ sâu lớp bọc tối đa là 5. 
* Tệp media video hỗ trợ gồm: 
    * `'video/mp4'` chỉ có kiểu MIME cho cả iOS và Android. 
    * Thời lượng video dưới 40 giây. Thẻ thời lượng video là bắt buộc ở định dạng `HH:MM:SS`. 
    * Kích thước tệp video dưới 20 MB. 
* Unity hỗ trợ quảng cáo đồng hành xuất hiện sau khi xem xong video quảng cáo đầu tiên:  
    * `<StaticResource>` dưới dạng ảnh/jpeg, ảnh/jpg, ảnh/gif hoặc image/png. 
    * `<HTMLResource>` dưới dạng một "đoạn" mã HTML. 
* Đối với các sự kiện nhấn vào, URL nhấn vào nên là một mục đơn lẻ, còn URL theo dõi lượt nhấn có thể là nhiều mục.  
    * Kích thước hướng ngang là 480 x 320 pixel. 
    * Kích thước hướng dọc là 320 x 480 pixel.
*  Để báo cáo lỗi, Unity kích hoạt URL theo dõi `<Error>` có mã lỗi liên quan: 
    * `100`: Lỗi phân tích XML 
    * `20x`: Thời lượng hoặc kích thước không được hỗ trợ  
    * `30x`: Lỗi liên quan đến lớp bao bọc 
    * `40x`: Lỗi liên quan đến tệp media 
    * `60x`: Lỗi liên quan đến quảng cáo đồng hành 
    * `90x`: Các lỗi chưa xác định khác 
*  Unity **không** hỗ trợ ad pod, quảng cáo phi tuyến tính hoặc các biểu tượng ngành từ bản 3.0 

### Phương pháp tốt nhất 
* Để ví dụ về lược đồ XML VAST, vui lòng xem [ví dụ về định dạng XML](#example-xml-formats) dưới đây. 
* Giới hạn chuyển hướng lớp bao bọc VAST là 2-3. Kiểm tra điểm URL cuối cùng để có tệp XML VAST thích hợp.  
* Thêm `'bitrate'``'delivery'``'type'``'width'` và `'height'` dưới dạng thuộc tính thẻ. 
* Kích thước tệp video đề xuất là dưới 5 MB cho người dùng có kết nối Wi-Fi và 2 MB cho người dùng có kết nối di động với tốc độ bit là 512 kbps trở xuống. Unity SDK tính toán kích thước tệp video theo tốc độ bit và thời lượng. 

### Thông số Đo lường mở
Unity Ads [hỗ trợ quảng cáo có khả năng Đo lường mở](https://unityads.unity3d.com/help/programmatic/optimization#open-measurement-extensions). Để định dạng quảng cáo của bạn cho OM trong VAST:

* Đối với VAST phiên bản 4.1 trở lên, hãy thêm `<AdVerifications>` vào thẻ VAST. Đối với các phiên bản VAST 4.0 trở xuống, hãy thêm `AdVerifications>` làm `<Extension>` dưới `<Extensions>`.
* Trong thẻ `<Verification>`, hãy thêm như sau:
    * Khóa `vendor` của bạn, được sử dụng để xác định xem tập lệnh xác minh của bạn có phải nhận tham số bổ sung nào không.
    * [Tập lệnh xác minh](#om-verification-script-guidelines) của bạn trong thẻ `<JavaScriptResource>`.
    * `<VerificationParameters>` là không bắt buộc.

Ví dụ:

```
<AdVerifications>
    <Verification vendor="company.com-omid">
        <JavaScriptResource apiFramework="omid" browserOptional="true">
            <![CDATA[https://verification.com/omid_verification.js]]>
        </JavaScriptResource>
        <VerificationParameters>
            <!CDATA[verification params key value pairs]]>
        </VerificationParameters>
    </Verification>
</AdVerifications>
```

Để biết thêm thông tin, hãy xem [tài liệu IAB](https://iabtechlab.com/blog/vast-4-1-open-measurement-the-long-awaited-video-verification-solution/) trên VAST 4.1 hỗ trợ Đo lường mở.

#### Hướng dẫn tập lệnh xác minh OM
* Hãy đăng ký quan sát phiên truy cập, video và các sự kiện quảng cáo ngay khi tập lệnh này chạy (cách này sẽ giảm tải khâu quản lý sự kiện và đảm bảo rằng tất cả các sự kiện đều được gọi theo thứ tự).
* Khi đăng ký quan sát phiên truy cập, luôn thêm khóa nhà cung cấp khớp với thuộc tính `vendor='key'` trong nút `<Verifications>` của bạn.
* Xem [ví dụ](https://github.com/InteractiveAdvertisingBureau/Open-Measurement-JSClients/blob/master/src/validation-verification-script/validation-verification-client.js) tập lệnh xác minh đơn giản sau.

### Các sự cố thông thường 
Nếu phản hồi giá của bạn thắng phiên đấu giá nhưng quảng cáo của bạn không hiển thị lượt xem hoặc gửi các sự kiện theo dõi, sau đây là một số lý do tiềm ẩn để điều tra:

* XML trống: XML trả về từ Wrapper `VASTTagURI` bị trống hoặc lỗi. 
* Lỗi phân tích XML: Thiếu các yếu tố thẻ bắt buộc như `<VAST>``<Duration>` hoặc `<MediaFile>`. 
* Kích thước tệp video quá lớn: `<MediaFile>` khả dụng của video/mp4 là trên 20 MB. 
* Thời lượng video quá dài: Thời gian quá 40 giây.  

### Ví dụ về định dạng XML
Ví dụ về quảng cáo tuyến tính VAST có Đồng hành trong `<InLine>`: 
```
<VAST version="3.0">
    <Error id="to-track-error"><![CDATA[http://error-tracking-url]]></Error>
    <Ad id="ad_id">
        <InLine>
            <AdSystem>2.0</AdSystem>
            <AdTitle>ad title</AdTitle>
            <Impression id="to-track-impression"><![CDATA[http://impression-url]]></Impression>
            <Error id="to-track-error"><![CDATA[http://error-tracking-url]]></Error>
            <Creatives>
                <Creative>
                    <Linear>
                        <Duration>00:00:15</Duration>
                        <TrackingEvents>    
                        // start, firstQuartile, midepoint, thirdQuartile, complete, mute, unmute
                            <Tracking event='start'><![CDATA[http://tracking-url]]></Tracking>
                            ....
                        </TrackingEvents>
                        <VideoClicks>
                            <ClickThrough><![CDATA[https://video_click.com]]></ClickThrough>
                            <ClickTracking><![CDATA[https://video_click_tracking.com]]></ClickTracking>
                        </VideoClicks>
                        <MediaFiles>
                            <MediaFile delivery='progressive' width='16' height='9' type='video/mp4' bitrate='600' apiFramework='NONE'><![CDATA[https://media_file_site.your_file.mp4]]>
                            </MediaFile>
                            //  ... multiple media files per quality
                        </MediaFiles>
                    </Linear>
                </Creative>
            <Creative>
                <CompanionAds>  // For end card
                    <Companion>   // Static resource asset only usually image file
                        <StaticResource creativeType="image/jpeg">
                            <![CDATA[end card url]]>
                        </StaticResource>
                        <TrackingEvents>
                            <Tracking event='creativeView'><![CDATA[https://endcard_tracking]]></Tracking>
                        </TrackingEvents>
                        <CompanionClickThrough><![CDATA[[https://click_url](https://click_url)]]></CompanionClickThrough>
                        <CompanionClickTracking><![CDATA[https://tracking_url]]></CompanionClickTracking>
                    </Companion>
                </CompanionAds>
            </Creatives>
        </InLine>
    </Ad>
</VAST>
```
Ví dụ về VAST trong `<Wrapper>`: 
```
<VAST version="2.0">
    <Ad id="1234">
        <Wrapper>
            <Error><![CDATA[https://vast_wrapper_error.tracking.com]]></Error>
            <Impression>...</Impression>
            <VASTAdTagURI><![CDATA[http://vast-ad--url]]></VASTAdTagURI>  // point to inline xml
        </Wrapper>
    </Ad>
</VAST>
```

### Mã lỗi Unity VAST
\| **Mã lỗi** \| **Mô tả** \|
\| -------------- \| --------------- \|
\| `100` \| Lỗi phân tích XML. \|
\| `101` \| Lỗi xác minh lược đồ. \|
\| `102` \| Phiên bản không được hỗ trợ.     \|
\| `200`\|  Định dạng không được hỗ trợ.      \|
\| `202` \| Thời lượng video quá dài hoặc không được định dạng đúng cách (HH:MM:SS). \|
\| `203 `\| Kích thước không được hỗ trợ. \|
\| `300` \| Lỗi lớp bao bọc chung. \|
\| `301` \| Quá thời gian chờ URI lớp bao bọc \|         
\| `302` \| Đã đạt giới hạn độ sâu lớp bao bọc. Unity cố gắng tạo tối đa 5 lộ trình để tìm nạp nội dung VAST thông qua `VASTAdTagURI`. \|
\| `303` \| Không tìm thấy quảng cáo trong Lớp bao bọc\| 
\| `400` \| Không thể phát tuyến tính. \| 
\| `401` \| Không tìm thấy tệp media video hỗ trợ trong URL media 
\| `402` \| Quá thời gian chờ tệp media.\|
\| `403` \| Tệp media nhận được không được hỗ trợ. Hãy đảm bảo rằng các tệp này là loại `'video/mp4'` với kích thước tệp tối đa là 20 MB. \|
\| `404` \| URL tệp media không được hỗ trợ trong iOS. Đảm bảo sử dụng giao thức HTTPS. 
\|\| `499` \| Tệp media thiếu URL dạng Nhấn vào hợp lệ dưới `<VideoClicks>`. \|
\| `600` \| Quảng cáo đồng hành (thẻ kết thúc) có lỗi chung. \|
\| `601` \| Kích thước Quảng cáo đồng hành (thẻ kết thúc) không được hỗ trợ. Kích thước ảnh tối thiểu là 320 x 480 pixel (hướng dọc) hoặc 480 x 320 pixel (hướng ngang). \|
\| `602` \| Quảng cáo đồng hành (thẻ kết thúc) không thể hiển thị. 
\|\| `603` \| Không thể tìm nạp Quảng cáo đồng hành (thẻ kết thúc). \|
\| `604` \| Không tìm thấy URL tài nguyên Quảng cáo đồng hành (thẻ kết thúc). \|
\| `699` \| Quảng cáo đồng hành (thẻ kết thúc) không chứa URL Nhấn vào hợp lệ. \|
\| `900` \| Lỗi không xác định. \|
\| `901` \| Lỗi VPAID chung. \|
\| `998` \| URL không hợp lệ. \|
\| `999` \| Lỗi không xác định. \|