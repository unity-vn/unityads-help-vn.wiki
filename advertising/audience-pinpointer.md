/*  
Tiêu đề: Audience Pinpointer  
Phân loại: 6 
*/

## Tổng quan
Audience Pinpointer là dịch vụ thu hút người dùng mạnh mẽ sử dụng công nghệ máy học để giúp bạn tìm ra người chơi có giá trị tiềm năng nhất sau khi cài đặt ứng dụng. Với công nghệ định giá linh hoạt, Audience Pinpointer giúp bạn chào giá cao hơn cho những người dùng được dự đoán là có giá trị cao và chào giá thấp hơn để dễ tìm kiếm người dùng.

![Hướng tới người dùng giá trị cao với Audience Pinpointer.](https://github.com/Applifier/unity-ads/wiki/advertising/APP.png)

### Cách thức hoạt động
Mô hình học máy của Unity tận dụng giá trị theo thời gian thực của người dùng tại thời điểm yêu cầu quảng cáo. Thuật toán quyết định giá chào bán của mỗi người dùng dựa trên giá trị của từng cá nhân. Hệ thống này sẽ cập nhật liên tục dựa trên hành vi thực tế của người dùng và những sở thích của hàng triệu người dùng trên toàn nền tảng của Unity.

![Mô hình máy học của Audience Pinpoin]ter.(https://github.com/Applifier/unity-ads/wiki/advertising/APPmodel.png)

Audience Pinpointer cung cấp hai mô hình để lựa chọn:

* [****](#optimizing-for-retention)Retention: Tối ưu hóa tiêu chí duy trì để thu hút những người dùng có nhiều khả năng sẽ chơi game của bạn trong 7 ngày.
* [**ROAS**](#optimizing-for-revenue): Tối ưu hóa cho doanh thu để thu hút những người dùng dựa trên mức chi tiêu dự kiến của họ và tối đa hóa lợi nhuận trên chi tiêu cho quảng cáo (ROAS) trong 7 ngày đầu tiên chơi game.

#### Tối ưu hóa cho tiêu chí duy trì
Chiến thuật trong chiến dịch này hướng đến những người dùng có khả năng vẫn còn chơi game của bạn trong 7 ngày sau khi cài đặt. Audience Pinpointer sử dụng công nghệ định giá linh hoạt để bạn có thể trả mức giá hợp lý trên toàn bộ cơ sở người dùng. Hướng tiếp cận này đã được chứng minh là thành công nhất đối với những tựa game chủ yếu thu lợi nhuận từ quảng cáo.

Ví dụ:

* Mức duy trì 7 ngày bình quân trong tựa game của bạn là 10%.
* Mức duy trì 7 ngày dự kiến của Người dùng tiềm tăng 1 đối với tựa game của bạn là 20%, hay gấp đôi mức bình quân.
    * Giá chào bán cho Người dùng tiềm năng 1 là CPI cơ sở nhân 2
* Mức duy trì 7 ngày dự kiến của Người dùng tiềm tăng 2 đối với tựa game của bạn là 5%, hay bằng một nửa mức bình quân.
    * Giá chào bán cho Người dùng tiềm năng 2 là CPI cơ sở nhân 0,5.

#### Tối ưu hóa cho doanh thu
Chiến thuật trong chiến dịch này hướng tới những người dùng được dự đoán là sẽ chi tiêu và sử dụng giá chào bán linh động để thu hút được người dùng ở mức giá hợp lý. Các chiến dịch tối ưu hóa doanh thu giúp bạn đạt được lợi nhuận trên các mục tiêu chi tiêu cho quảng cáo (ROAS), được thể hiện dưới dạng doanh thu mà người chơi tạo ra trong 7 ngày đầu tiên chơi game của bạn, chia cho chi phí để thu hút họ.

Để có tác động tối đa, Unity khuyến cáo triển khai các chiến dịch tối ưu hóa cho doanh thu đồng thời với các chiến dịch tối ưu hóa duy trì và các chiến dịch CPI tiêu chuẩn để tối ưu hóa theo hướng đạt được tỷ lệ chuyển đổi cài đặt tốt nhất.

Ví dụ:

* ROAS 7 ngày mục tiêu của bạn là 10%, nghĩa là một người dùng phải chi tiêu 10% mức giá chào bán của bạn để thu hút được họ trong vòng 7 ngày đầu tiên chơi game.
* Giá chào bán CPI tối đa của bạn là $20.
* Audience Pinpointer dự đoán Người dùng tiềm năng 1 sẽ tạo ra $1 doanh thu trong vòng 7 ngày đầu tiên chơi game. 
    * Giá chào bán CPI cho Người dùng tiềm năng 1 là $10 ($1 / 0.1 = $10, nghĩa là nằm trong phạm vi giá chào bán tối đa).
* Audience Pinpointer dự đoán Người dùng tiềm năng 2 sẽ tạo ra $5 doanh thu trong vòng 7 ngày đầu tiên chơi game.
    * Giá chào bán CPI dành cho Người dùng tiềm năng 2 là $20 ($5 / 0.1 = $50, tức là vượt qua mức trần giá chào bán tối đa $20).

## Bắt đầu
Các chiến dịch linh động của Audience Pinpointer phát huy hiệu quả rất cao cùng với các chiến dịch tiêu chuẩn vì mỗi loại xem xét các cấp độ dữ liệu khác nhau để tối ưu hóa. Hãy triển khai các chiến dịch của Audience Pinpointer theo ba bước cơ bản:

1. Kích hoạt việc chuyển lượt chơi sau cài đặt và các sự kiện mua hàng sang Unity.
2. Unity xác nhận việc tiếp nhận và tính hợp lệ của các sự kiện.
3. Thiết lập chiến dịch retention hoặc ROAS trong[Acquire dashboard](https://acquire.dashboard.unity3d.com/).

Lưu ý: Bạn phải đáp ứng [các mức tối thiểu](#eligibility-for-roas-and-retention) để đủ điều kiện. 

### Chuyển tiếp các sự kiện sau cài đặt
Audience Pinpointer yêu cầu bạn phải chuyển tiếp các sự kiện lượt chơi sau cài đặt (thể hiện sự duy trì) và các sự kiện mua hàng trong ứng dụng, tạo điều kiện để Unity linh hoạt tìm kiếm người dùng thích hợp. Để xem hướng dẫn cách thực hiện, hãy xem tài liệu về [chuyển tiếp các sự kiện sau cài đặt cho Unity](https://unityads.unity3d.com/help/advertising/post-install-events#required-audience-pinpointer-event-parameters).

Sau khi Unity xác nhận các sự kiện sau cài đặt của bạn, bạn sẽ có thể tạo ra các chiến dịch Audience Pinpointer trong bảng điều khiển (Dashboard).

### Tạo chiến dịch Audience Pinpointer
Cách tạo chiến dịch Audience Pinpointer mới:

1. Từ phần [Acquire dashboard](https://acquire.dashboard.unity3d.com/), di chuyển đến tựa game mà bạn muốn quảng cáo và chạm vào **Create campaign**.
2. Trong bảng hội thoại tạo chiến dịch, hãy đặt tên cho chiến dịch, rồi chọn **Retention** hoặc **ROAS**.

**Lưu ý**: Nếu Unity chưa xác thực dữ liệu sự kiện sau cài đặt cho tựa game của bạn, các tùy chọn này sẽ không khả dụng.

![Tạo chiến dịch Audience Pinpointer mới].(https://github.com/Applifier/unity-ads/wiki/advertising/CreateAPPCampaign.png)

### Thiết lập các thông số của chiến dịch
Kéo đến phần **Countries and Bids **trong menu thiết lập chiến dịch để xem các quốc gia đủ điều kiện làm đối tượng cho chiến dịch duy trì. Nhấn vào **Adjust** để sửa các thông số của mỗi khu vực địa lý. 

#### Các chiến dịch Retention
Chỉ định giá chào bán **Cơ sở** và **Tối đa** cho mỗi khu vực địa lý mà bạn muốn chọn làm mục tiêu. Giá chào bán cơ sở là CPI mà bạn sẵn sàng chi trả cho người dùng trung bình đủ điều kiện cho chiến dịch này, còn giá chào bán tối đa là CPI cao nhất mà bạn sẵn sàng trả cho người dùng có tiềm năng tiếp tục chơi game của bạn. Thuật toán tính giá chào bán sử dụng thông tin này để thiết lập linh hoạt giá chào bán của bạn cho từng người dùng dựa trên sự duy trì dự kiến của họ. Mặc dù giá chào bán có thể dao động nhẹ trên hoặc dưới mức giá chào bán cơ sở, nhưng giá này sẽ không bao giờ vượt qua giá chào bán tối đa. 

Bạn có thể chỉnh sửa từng giá trị hoặc xem xét nhiều khu vực địa lý để thực hiện các thay đổi hàng loạt (tăng hoặc giảm theo giá trị, tăng hoặc giảm theo phần trăm hoặc đặt giá trị).  

![Thiết lập chiến dịch duy trì.](https://github.com/Applifier/unity-ads/wiki/advertising/APPRetentionCampaign.png)

Để biết thêm thông tin, hãy xem phần [tối ưu hóa cho chiến dịch duy trì](#optimizing-for-retention). 

#### Chiến dịch doanh thu
Chỉ định **Mục tiêu trong 7 ngày** và giá chào bán **Tối đa** cho mỗi khu vực địa lý mà bạn muốn chọn làm mục tiêu. **Mục tiêu ROAS trong 7 ngày** là mức lợi nhuận thực tế trên mức chi tiêu cho quảng cáo (%) mà bạn muốn một người dùng mới đạt được sau 7 ngày chơi game của bạn, còn giá chào bán **Tối đa** là mức trần tuyệt đối mà bạn sẵn sàng chi trả để thu hút người dùng chất lượng cao. Bạn có thể chỉnh sửa từng giá trị hoặc xem xét nhiều khu vực địa lý để thực hiện các thay đổi hàng loạt (tăng hoặc giảm theo giá trị, tăng hoặc giảm theo phần trăm hoặc đặt giá trị).

![Thiết lập chiến dịch doanh thu.](https://github.com/Applifier/unity-ads/wiki/advertising/APPRevenueCampaign.png)

**Lời khuyên**: Hãy lấy con số tổng doanh thu làm cơ sở cho mục tiêu ROAS trong 7 ngày của bạn để đạt được hiệu suất RAS thực tế với Audience Pinpointer. 

Audience Pinpointer tính toán giá chào bán dựa trên giá trị người dùng ước tính và mục tiêu ROAS trong 7 ngày của bạn. Về phần báo cáo thì không có gì thay đổi cả vì bạn vẫn có được giá trị CPI trên mỗi người dùng cho mỗi lượt cài đặt. Bạn sẽ không trả tiền cho đến khi thao tác cài đặt xảy ra. 

#### Thiết lập các mục tiêu ROAS và CPI tối đa
Hãy quan sát ROAS trong 7 ngày mà bạn đã đạt được trong quá khứ với các chiến dịch CPI tĩnh tương tự. Mục tiêu của ROAS nên giống như những gì bạn đã quan sát cho tới hiện tại. Nếu bạn đặt mục tiêu quá cao, tiêu chí người dùng không thực tế có thể giới hạn quy mô và làm giảm lưu lượng. Nhìn chung, mục tiêu ROAS của bạn càng cao thì giá chào bán CPI của bạn càng thấp, vì vậy việc đặt ra các mục tiêu ROAS quá cao sẽ dẫn đến giá chào bán CPI rất thấp và có thể không thể giành được nhiều lượt xem. Tương tự như vậy, vì Audience Pinpointer xác định linh hoạt giá chào bán dựa trên giá trị dự đoán, việc đặt giá chào bán CPI tối đa thấp có thể khiến bạn bỏ lỡ những người dùng có giá trị cao. Mức trần CPI thấp thông thường sẽ cho ít lượt cài đặt hơn và các lượt cài đặt có giá trị thấp hơn.

Audience Pinpointer dự đoán mức duy trì và ROAS trong 7 ngày nên hãy áp dụng các hướng dẫn đã nêu trong ít nhất một hoặc hai tuần trọn vẹn để dữ liệu được hoàn thiện trước khi điều chỉnh mục tiêu tăng lên hoặc giảm xuống dựa trên hiệu suất của chiến dịch.

**Lưu ý**: Unity đã hạ thấp ngưỡng yêu cầu dữ liệu để tạo chiến dịch Audience Pinpointer. Mặc dù việc giảm các giới hạn dữ liệu này sẽ tạo điều kiện để bạn bắt đầu và mở rộng các chiến dịch này nhanh hơn, các chiến dịch mới và các khu vực địa lý mới vẫn đòi hỏi thời gian để hoàn thiện và thu thập thêm dữ liệu nhằm cải thiện độ chính xác của dự đoán. Đối với các chiến dịch mới hoặc các khu vực địa lý đủ điều kiện, Unity đề xuất bắt đầu với CPI tối đa thấp hơn và quan sát hiệu suất trước khi tăng lên.

Bạn cũng có thể xem các mục tiêu ROAS đề xuất trong 7 ngày dựa trên 30 ngày vừa qua từ tất cả các chiến dịch của storeID này. Cuối cùng, bạn sẽ có thể xem ROAS 7 ngày trong 30 ngày vừa qua, tức là ROAS 7 ngày theo từng KHU VỰC ĐỊA LÝ trong 30 ngày qua của chiến dịch này dưới góc nhìn chiến dịch.

### Danh sách cho phép và Danh sách chặn
Hãy lưu ý rằng Unity khuyên bạn nên xóa bất kỳ danh sách cho phép hoặc danh sách chặn nào cho các chiến dịch chủ động vì các chiến dịch này đơn thuần được tối ưu cho người dùng. Đây được xem là một phương pháp tốt, nhưng bạn có thể liên hệ với đại diện Unity của bạn nếu bạn muốn giữ những danh sách này cho (các) chiến dịch động của mình. Để biết thêm thông tin, xem mục [Định hướng ứng dụng](https://unityads.unity3d.com/help/advertising/configuring-campaigns#app-targeting). 

## Điều kiện của chiến dịch ROAS và Retention

Bạn không thể chọn ROAS hoặc RETENTION mà không đáp ứng điều kiện sau đây.

### Yêu cầu đối với chiến dịch Retention 

Cơ sở (tối thiểu): 

* Ít nhất 100 lượt cài đặt trong vòng 7 ngày tại mỗi quốc gia
* Tỷ lệ duy trì tối thiểu 1% tại mỗi quốc gia

Tối ưu:

* Ít nhất 200 lượt cài đặt trong vòng 7 ngày tại mỗi quốc gia
* Tỷ lệ duy trì tối thiểu 1% tại mỗi quốc gia

### Yêu cầu đối với chiến dịch ROAS

**Lưu ý: ** Người nạp tiền phải đến từ các lượt cài đặt mang thuộc tính Unity. 

Cơ sở (tối thiểu): 

* Huy động được ít nhất 10 người nạp tiền trong 30 ngày qua tại mỗi quốc gia

Tối ưu:

* Huy động được ít nhất 50 người nạp tiền trong 30 ngày qua tại mỗi quốc gia

