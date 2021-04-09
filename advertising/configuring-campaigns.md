/ \*  
Tiêu đề: Cấu hình chiến dịch   
Phân loại: 2  
\* /

LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu Bảng điều khiển Hợp nhất tập trung mới. Tham khảo [Hướng dẫn sử dụng Bảng điều khiển Mới] (https://unityads.unity3d.com/help/The-New-Dashboard)để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới. 

## Tổng quan
Bài viết này cung cấp một cái nhìn toàn diện về từng cài đặt cho chiến dịch của bạn. Truy cập vào chiến dịch thông qua [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com).

* [Gói quảng cáo](#creative-packs) 
* [Giá thầu](#bids)
* [Ngân sách](#budgets)
* [Lên lịch trình](#scheduling)
* [Nhắm mục tiêu theo ứng dụng](#app-targeting)
* [Nhắm mục tiêu theo thiết bị](#device-targeting)
* [Liên kết phân bổ](#attribution-links)

## Gói quảng cáo
Các gói quảng cáo là nội dung chiến dịch quảng cáo của bạn. Để được hướng dẫn toàn diện về cách quản lý quảng cáo của bạn, bao gồm việc tạo, chỉ định và xóa các quảng cáo này, hãy tham khảo [gói quảng cáo](https://unityads.unity3d.com/help/advertising/campaign-design-guide#managing-creative-packs). 

**Lưu ý**: Tất cả các gói quảng cáo mới đều trải qua quy trình kiểm duyệt do con người thực hiện trước khi các chiến dịch liên kết của chúng đi vào hoạt động lần đầu tiên. Mỗi chiến dịch cần có ít nhất một gói quảng cáo được chỉ định và được chấp thuận mới có thể đi vào hoạt động. Để biết thêm thông tin, xem phần   [kiểm duyệt](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation).

## Giá thầu
Unity Ads là một nền tảng đấu thầu. Phạm vi hiển thị của chiến dịch quảng cáo của bạn phụ thuộc vào eCPM (chi phí hiệu dụng cho một nghìn lượt xem) của chiến dịch đó, được xác định bởi CVR (tỷ lệ chuyển đổi video từ lượt xem thành lượt cài đặt) và CPI (chi phí cho mỗi lượt cài đặt) của chiến dịch của bạn. Chỉ số eCPM của chiến dịch càng cao, phạm vi hiển thị càng rộng. 

### Thêm giá thầu mới
Để thêm giá thầu, hãy kéo đến mục **Giá thầu** và chọn **THÊM**.

![Thêm giá thầu vào chiến dịch của bạn.](https://github.com/Applifier/unity-ads/wiki/advertising/NewBid.png)

Sử dụng công cụ **Tìm kiếm** để định vị một quốc gia hoặc mở rộng một khu vực từ danh sách thả xuống để chỉ định giá thầu mong muốn tại mỗi quốc gia ở khu vực đó. Việc chọn một khu vực sẽ thêm các giá trị mặc định cho từng quốc gia trong khu vực đó (bạn có thể điều chỉnh hoặc loại trừ các lựa chọn này sau nếu cần). 

**Lưu ý:** Unity cung cấp giá trị mặc định dưới vai trò đường cơ sở, sử dụng giá trị giá thầu trung bình cho từng khu vực. Bạn có thể sẽ muốn sửa đổi các giá trị này để phù hợp với nhu cầu cá nhân, loại ứng dụng và chiến lược tiếp thị của mình.

![Chỉ định giá trị giá thầu theo khu vực và quốc gia.](https://github.com/Applifier/unity-ads/wiki/advertising/CountryBidSelect.png)

### Chỉnh sửa giá thầu
Để chỉnh sửa giá thầu hiện có, hãy chọn **CHỈNH SỬA**, sau đó chọn (các) giá thầu cần sửa lại. 

![Chỉnh sửa giá thầu.](https://github.com/Applifier/unity-ads/wiki/advertising/EditBid.png)

Di chuột đến giá trị giá thầu đến khi biểu tượng chỉnh sửa hiện lên (xem hình minh họa bên dưới). Chọn biểu tượng chỉnh sửa để nhập giá trị giá thầu mới theo cách thủ công.

![Chỉnh sửa giá trị giá thầu theo cách thủ công.](https://github.com/Applifier/unity-ads/wiki/advertising/SelectBid.png)

Tiến hành chỉnh sửa hàng loạt bằng cách chọn quốc gia hoặc khu vực cần điều chỉnh, sau đó chọn **Tăng Theo Tỷ lệ phần trăm** thả xuống để chọn từ các thao tác sau:

* **Tăng Theo Tỷ lệ phần trăm**: Tăng tất cả giá thầu đã chọn theo % được chỉ định (ví dụ: nếu giá trị là 25%, giá thầu 4 đô la trở thành 5 đô la). 
* **Giảm Theo Tỷ lệ phần trăm**: Giảm tất cả giá thầu đã chọn theo % được chỉ định (ví dụ: nếu giá trị là 25%, giá thầu 4 đô la trở thành 3 đô la).
* **Tăng Theo Giá trị**: Tăng tất cả giá thầu đã chọn theo giá trị đô la được chỉ định (ví dụ: nếu giá trị là 1, giá thầu 4 đô la trở thành 5 đô la).
* **Giảm Theo Giá trị**: Giảm tất cả giá thầu đã chọn theo giá trị đô la được chỉ định (ví dụ: nếu giá trị là 1, giá thầu 4 đô la trở thành 3 đô la).
* **Thay đổi thành Giá trị**: Đặt tất cả giá thầu đã chọn thành giá trị đô la được chỉ định (ví dụ: nếu giá trị là 1, giá thầu 4 đô la trở thành 1 đô la).

Nhập giá trị mới và chọn **ÁP DỤNG** để thao tác có hiệu lực đối với tất cả các giá thầu đã chọn.

![Chỉnh sửa hàng loạt giá thầu theo tỷ lệ phần trăm.](https://github.com/Applifier/unity-ads/wiki/advertising/BulkBidEdit.png)
![
](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBidSelect.png)Chọn **LƯU** để áp dụng các thay đổi.

### Xóa giá thầu
Để xóa giá thầu hiện có, hãy chọn **XÓA**, sau đó chọn (các) giá thầu cần xóa. Chọn giá thầu bằng công cụ **Tìm kiếm**, theo quốc gia hoặc chọn hàng loạt theo khu vực. 

![Xóa giá thầu.](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBid.png)

Giá thầu bị ảnh hưởng sẽ hiện phông chữ gạch ngang. Chọn **XÓA** để xác nhận xóa các giá thầu này.

![Chỉ định giá thầu cần xóa.](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBidSelect.png)

### Đấu thầu Nguồn 
Sử dụng Đấu thầu nguồn để nhắm mục tiêu và định giá các ứng dụng (nguồn) trong chiến dịch quảng cáo của bạn một cách chi tiết, từ đó, bạn có thể đặt giá thầu cao hơn hoặc thấp hơn trên các nguồn riêng lẻ theo vùng địa lý.

Đấu thầu nguồn trao cho bạn các công cụ tự phục vụ để đặt giá thầu chi tiết dựa trên các ID ứng dụng nguồn trên cơ sở từng quốc gia. Mỗi ứng dụng nguồn có giá trị khác nhau dựa trên vị trí địa lý và chất lượng người dùng. Khả năng đặt giá thầu phù hợp trên nhiều nguồn thay vì chỉ đặt một giá thầu duy nhất trên tất cả các nguồn trong một vùng địa lý nhất định sẽ đem lại hiệu quả cao hơn trong phạm vi chi tiêu quảng cáo của bạn.

* **Tối ưu hóa chi tiết**: Thay vì áp dụng cùng một mức giá trên tất cả các nguồn trong danh sách nhắm mục tiêu ứng dụng theo một vùng địa lý hoặc khu vực lớn hơn, hãy thực hiện tối ưu hóa thông minh bằng giá thầu chi tiết cho các nguồn riêng lẻ trong từng vùng địa lý.
* **Linh hoạt và kiểm soát việc nhắm mục tiêu**: Tăng cường kiểm soát mức chi tiêu của bạn cho mỗi nguồn và có sự linh hoạt khi thực hiện các thay đổi.
* **Tự phục vụ**: Dễ dàng thiết lập và tối ưu hóa các chiến dịch trên bảng điều khiển mà không cần hỗ trợ chuyên môn. 

#### Cách thức hoạt động 
Mỗi ứng dụng nguồn có một ID ứng dụng nguồn được liên kết. Đấu thầu nguồn cho phép bạn đặt giá thầu dựa trên các ID ứng dụng nguồn bạn muốn nhắm mục tiêu, theo từng quốc gia, bằng cách sửa đổi và tải lên bảng tính trong [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com/).

#### Chiến lược giá thầu nguồn 
Để xác định nguồn nào cần tách biệt và nhắm mục tiêu, Unity đề xuất bạn bắt đầu với các chiến dịch CPI tĩnh. Sử dụng dữ liệu từ các chiến dịch ban đầu này để phân tích các nguồn thúc đẩy lưu lượng truy cập khác nhau và xác định nhiều giá thầu chi tiết hơn dựa trên các mục tiêu về lợi nhuận trên chi tiêu quảng cáo (ROAS) và giá trị lâu dài (LTV) của chính bạn.

Sử dụng đấu thầu nguồn như một chiến lược độc lập để triển khai chiến dịch hoặc một chiến thuật nhắm mục tiêu bổ sung, song song với các giá thầu tiêu chuẩn. Nếu các mục **Giá thầu Nguồn** và **Quốc gia & Giá thầu** cùng nhắm mục tiêu đến (một hoặc nhiều) ID Ứng dụng Nguồn giống nhau, giá thầu ứng dụng nguồn sẽ được ưu tiên. Bạn cũng có thể nhắm mục tiêu các vùng địa lý trong **Giá thầu Nguồn** không thuộc mục tiêu của **Quốc gia & Giá thầu**.

#### Tạo giá thầu nguồn
Để bắt đầu sử dụng giá thầu nguồn, hãy làm theo các bước sau:

1. Đăng nhập vào [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com/).
2. Tìm ứng dụng có chiến dịch bạn muốn sửa đổi rồi chọn ứng dụng đó.

![Menu ứng dụng.](https://github.com/Applifier/unity-ads/wiki/advertising/managingcreativepacks1.png)

3. Trang chiến dịch dành cho ứng dụng này sẽ xuất hiện.

![Menu ứng dụng.](https://github.com/Applifier/unity-ads/wiki/advertising/managingcreativepacks2.png)

4. Nhấp chọn **Tên Chiến dịch** bạn muốn sửa đổi hoặc [tạo chiến dịch mới](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns).
5. Tại trang chiến dịch, di chuyển đến mục **Giá thầu nguồn** rồi nhấp chọn **Xuất mẫu**.
6. Sau khi xuất mẫu, hãy điền vào bảng tính như được mô tả trong [mục tiếp theo](#source-bid-templates).
7. Quay lại mục **Giá thầu nguồn** trong menu chiến dịch rồi chọn **Nhập** để tải lên bảng tính đã sửa đổi của bạn.

**Lưu ý:** `source_app_ID` là một chuỗi 12 ký tự chữ số, **phân biệt chữ thường và chữ hoa**. 

![Nhập mẫu giá thầu nguồn.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsImport.png)

Sau khi nhập cấu hình thành công, mục **Giá thầu nguồn** sẽ hiển thị chế độ xem danh sách gồm các quốc gia bạn đang nhắm mục tiêu và số tiền giá thầu được nhập từ bảng tính của bạn. Biểu tượng màu xanh lá cây cho biết rằng đấu thầu nguồn đã được bật và đang hoạt động.

![Mẫu được nhập thành công.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsEnabled.png) 

Chọn **Xóa tất cả** để xóa bất kỳ giá thầu đã nhập nào và tắt đấu thầu nguồn cho chiến dịch. Ngoài ra, bạn có thể [tạm dừng hoặc ngừng chiến dịch](https://unityads.unity3d.com/help/advertising/getting-started#campaign-status).

**Lưu ý**: Nếu mục này vẫn bị tắt sau khi bạn tải bảng tính lên, hãy tham khảo mục (lỗi #errors)[] bên dưới. 

#### Các mẫu giá thầu nguồn
Để chỉ định giá thầu nguồn của bạn, hãy mở mẫu đã xuất và điền các trường theo hướng dẫn sau: 

| **Cột** | **Mô tả** | **Giá trị mẫu** |
| ---------- | --------------- | ------------------ |
|`Country code` | [Mã quốc gia ISO] (https://www.nationsonline.org/oneworld/country_code_list.htm)gồm hai chữ cái (Alpha 2) đại diện cho vùng địa lý của nguồn.<br><br>**Lưu ý**: Sử dụng mã quốc gia gồm ba chữ cái sẽ gây ra lỗi. | <ul><li>`US`</li><li>`CA`</li><li>`KR`</li></ul> |
|`Source ID` | Mã định danh Unity Ads dành cho ứng dụng nguồn, source_app_id. <br><br>**Lưu ý**: Đây là một giá trị gồm 12 ký tự chữ số, **phân biệt chữ thường và chữ hoa**.| `9g74cAw7WM1L` |
|`Bid` | Số tiền bạn sẵn sàng chi trả, tính bằng đơn vị tiền tệ Hoa Kỳ. Trường này hỗ trợ tối đa hai số thập phân.<br><br>**Lưu ý**: Các giá trị có từ ba số thập phân trở lên sẽ gây ra lỗi.  | <ul><li>`5`</li><li>`5.1`</li><li>`5.12`</li></ul> |

**Quan trọng**: Hãy nhớ lưu mẫu dưới dạng tệp `xlsx`.

**Lưu ý**: Nếu bạn đã nhập giá thầu tiêu chuẩn trong mục **Quốc gia & Giá thầu**, thì các giá thầu này sẽ đóng vai trò là giá thầu mặc định cho bất kỳ nguồn nào không được xác định rõ ràng trong bảng tính của bạn. Bạn cũng có thể chạy một chiến dịch chỉ bao gồm giá thầu nguồn. 

#### Lỗi
Tất cả các lỗi xảy ra khi bạn nhập bảng tính đều được trình bày chi tiết trong mục **Giá thầu nguồn** của menu chiến dịch.

![Ví dụ về lỗi nhập.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsError.png) 

Một số ví dụ về các lỗi có thể xảy ra bao gồm:

* Thiếu tiêu đề cột
* Giá trị trống
* Giá trị không chính xác (chẳng hạn như mã quốc gia gồm ba ký tự hoặc giá thầu có số lượng số thập phân không đúng)
* Các trường chưa được điền từ một hàng
* Định dạng không khớp. Ví dụ: `source_app_ID` là một chuỗi gồm 12 ký tự chữ số, **phân biệt chữ thường và chữ hoa**.

Nếu có nhiều lỗi cùng lúc, bạn sẽ nhìn thấy một bảng giải thích chi tiết về các lỗi đó:

![Ví dụ về nhiều lỗi nhập cùng lúc.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsErrors.png) 

Hãy khắc phục các vấn đề trong bảng tính của bạn và nhập lại tệp một lần nữa.

#### Cập nhật giá thầu nguồn
Để cập nhật giá thầu nguồn, hãy sửa lại bảng tính của bạn và nhập lại lần nữa. Để kiểm tra việc xác thực, các giá thầu trước đó của bạn sẽ bị gạch bỏ. 

![Mẫu giá thầu nguồn được nhập lại.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsNewBids.png) 
 
Để xác thực thêm, một biển cảnh báo sẽ xuất hiện nếu có thay đổi đáng kể về giá thầu.

![Ví dụ về giá thầu mới có sự thay đổi đáng kể.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsChangeWarning.png) 

#### Nhắm mục tiêu theo ứng dụng và đấu thầu nguồn 
[Danh sách được phép](#allowlisting) và đấu thầu nguồn là các chiến thuật nhắm mục tiêu chiến dịch riêng biệt. Bạn phải xóa bất kỳ ứng dụng nào có trong danh sách được phép khỏi chiến dịch để sử dụng giá thầu nguồn trong chiến dịch đó. Bạn vẫn có thể sử dụng tính năng chặn ứng dụng ([danh sách bị chặn](#blocklisting)) song song với đấu thầu nguồn.

**Lưu ý:** `source_app_ID`****có phân biệt chữ thường và chữ hoa. 

## Chi tiết chiến dịch
Chỉnh sửa **Tên** chiến dịch và **Loại giá thầu**. Hiện tại, loại giá thầu duy nhất được hỗ trợ là **CPI** (chi phí cho mỗi lượt cài đặt). 

## Ngân sách
Ngân sách chiến dịch của bạn quyết định số tiền mà chiến dịch có thể chi tiêu cho việc tiếp thị. Giá trị mặc định là **không giới hạn**. Để vạch ra giới hạn ngân sách, chọn biểu tượng chỉnh sửa, rồi đánh dấu chọn **Giới hạn ngân sách chiến dịch**. Bạn có thể chọn ngân sách hiện có hoặc tạo ngân sách mới.

### Tạo ngân sách mới
Chọn danh sách **Chọn ngân sách** thả xuống, rồi chọn **THÊM NGÂN SÁCH**.

![Tạo ngân sách mới.](https://github.com/Applifier/unity-ads/wiki/advertising/NewBudget.png)

Tiếp theo, nhập **Tên ngân sách** và tổng **Giới hạn Ngân sách**. Nếu bạn muốn giới hạn mức chi tiêu theo ngày, đánh dấu chọn **Giới hạn ngân sách hàng ngày** và nhập số tiền mong muốn. 

### Chỉnh sửa Ngân sách
Chọn biểu tượng chỉnh sửa, rồi chọn ngân sách cần chỉnh sửa từ danh sách **Chọn ngân sách** thả xuống. Chọn **CHỈNH SỬA NGÂN SÁCH** để hiển thị giao diện chỉnh sửa ngân sách.

![Chỉnh sửa ngân sách hiện có.](https://github.com/Applifier/unity-ads/wiki/advertising/EditBudgetDetails.png)

Chọn **Tăng ngân sách theo** hoặc **Giảm ngân sách theo** giá trị đô la đã nhập. Kết quả ngân sách còn lại sẽ xuất hiện khi bạn nhập một giá trị. Chọn **LƯU NGÂN SÁCH** để áp dụng các thay đổi của bạn.

**Lưu ý:** Vì nhiều chiến dịch có thể trích tiền từ cùng một nguồn ngân sách, hãy nhớ rằng những thay đổi của bạn có thể ảnh hưởng đến các chiến dịch khác.

## Lên lịch trình
Chỉ định tham số ngày bắt đầu và ngày kết thúc để chạy chiến dịch của bạn. Tất cả các ngày bắt đầu từ nửa đêm giờ UTC.

### Chạy từ 
Xác định ngày bắt đầu của chiến dịch. Giá trị mặc định là ngày hiện tại. Chọn biểu tượng chỉnh sửa để chỉ định một ngày khác.

**Lưu ý:** Bất kể ngày được chọn, chiến dịch phải được đưa vào hoạt động và đáp ứng các tiêu chí cần thiết mới có thể chạy. 

### Chạy đến 
Xác định ngày kết thúc của chiến dịch. Giá trị mặc định là Not set (chiến dịch sẽ chạy vô thời hạn hoặc cho đến khi hết ngân sách hay bị tạm dừng). Chọn biểu tượng chỉnh sửa để chỉ định một ngày khác.

![Lên lịch chạy cho chiến dịch.](https://github.com/Applifier/unity-ads/wiki/advertising/Scheduling.png)

## Nhắm mục tiêu theo Ứng dụng
Sử dụng ID Ứng dụng Nguồn để cho phép hoặc chặn ứng dụng đặt giá thầu. Để biết thêm thông tin về cách lấy ID Ứng dụng Nguồn, hãy xem mục [ tạo giá thầu nguồn](#creating-source-bids).

**Lưu ý:** `source_app_ID` có **phân biệt chữ thường và chữ hoa**. 

### Danh sách được phép
Thêm ID Ứng dụng Nguồn vào danh sách được phép của bạn sẽ hạn chế khả năng đấu thầu đối với các ứng dụng được chỉ định đó. Lưu ý rằng giới hạn các nguồn cũng sẽ giới hạn quy mô chiến dịch của bạn, vì vậy việc hạn chế danh sách được phép quá mức có thể tác động không tốt đến hiệu suất của chiến dịch.

### Danh sách bị chặn
Thêm ID Ứng dụng Nguồn vào danh sách bị chặn của bạn sẽ loại các ứng dụng được chỉ định đó khỏi việc nhận giá thầu.

## Nhắm mục tiêu theo Thiết bị
Sử dụng mục này để tinh chỉnh các thiết bị được nhắm mục tiêu của bạn. Bạn chỉ đặt giá thầu cho những người dùng phù hợp với tiêu chí được chỉ định.

### Kết nối Internet
Chọn biểu tượng chỉnh sửa, rồi đánh dấu vào tất cả các tùy chọn mong muốn (**wifi** hoặc **mạng di động**). Chúng tôi khuyên bạn nên chọn cả hai để mở rộng phạm vi tiếp cận cho chiến dịch của mình. Chọn **LƯU** để áp dụng các tùy chọn của bạn. 

### Hệ Điều hành
Chọn biểu tượng chỉnh sửa, rồi chọn **Phiên bản HĐH tối thiểu** và **Phiên bản HĐH tối đa** từ danh sách thả xuống để xác định phạm vi HĐH (lưu ý rằng nền tảng được liên kết với URL cửa hàng của ứng dụng của bạn sẽ quyết định danh sách các HĐH). Chọn **LƯU** để áp dụng các tùy chọn của bạn.

![Chọn tham số hệ điều hành cho việc nhắm mục tiêu theo đối tượng.](https://github.com/Applifier/unity-ads/wiki/advertising/OSTargeting.png)

### Thiết bị (chỉ dành cho Apple)
Chọn biểu tượng chỉnh sửa, rồi đánh dấu chọn tất cả các thiết bị iOS mong muốn. Chọn **LƯU** để áp dụng các tùy chọn của bạn.

### Theo dõi quảng cáo giới hạn 
Người chơi sử dụng thiết bị iOS hoặc Android có thể bật cài đặt Theo dõi Quảng cáo Giới hạn (LAT) trên thiết bị của họ để chọn bỏ qua quảng cáo dựa trên sở thích. Sử dụng cài đặt nhắm mục tiêu LAT trong bảng điều khiển để tinh chỉnh việc đấu thầu cho chiến dịch của bạn dựa trên cài đặt LAT của thiết bị. Điều này cho phép bạn tạo các chiến dịch và giá thầu riêng biệt nhắm mục tiêu vào người dùng có bật hoặc tắt LAT nếu bạn đánh giá các đối tượng người dùng này khác nhau.

Để biết thêm thông tin về cài đặt LAT, tham khảo [tài liệu của Apple] (https://support.apple.com/en-us/HT202074)hoặc [tài liệu của Google](https://support.google.com/ads/answer/2662856?co=GENIE.Platform%3DAndroid&hl=en).

#### Đối tác phân bổ và LAT

*Quan trọng*: Để sử dụng cài đặt Theo dõi quảng cáo giới hạn, bạn phải cung cấp liên kết phân bổ nhận được từ nhà cung cấp có hỗ trợ LAT. Nếu không phát hiện liên kết phân bổ hợp lệ, cài đặt sẽ bị vô hiệu hóa. 

Sau đây là các nhà cung cấp phân bổ hỗ trợ tính năng này:

- [Adjust](https://www.adjust.com/glossary/fingerprinting/)
- [Appsflyer](https://www.appsflyer.com/mobile-attribution-glossary/fingerprinting/)
- [Kochava](https://www.kochava.com/configurable-attribution-2-fingerprinting/)
- [Branch.io](https://branch.io/glossary/fingerprinting/)
- [Singular](https://support.singular.net/hc/en-us/articles/360002290752-Device-Fingerprinting-Methodology-)
- [Tenjin](https://docs.tenjin.com/en/tracking/test.html)
 
Để biết thêm thông tin về đối tác phân bổ và làm việc với liên kết phân bổ, hãy xem tài liệu về [theo dõi lượt cài đặt từ máy chủ đến máy chủ] (https://unityads.unity3d.com/help/advertising/s2s-install-tracking)và [liên kết theo dõi phân bổ](#tracking-links). 
 
Nếu bạn đang sử dụng một nhà cung cấp ưu tiên nhưng vẫn thấy thông báo lỗi trên phần cài đặt Theo dõi quảng cáo giới hạn, vui lòng [liên hệ bộ phận hỗ trợ](mailto:unityads-support@unity3d.com)

#### Cấu hình nhắm mục tiêu theo thiết bị cho LAT

Theo mặc định, cả hai phân đoạn LAT-được-bật và LAT-bị-tắt đều xuất hiện trong chiến dịch, nghĩa là bạn sẽ đặt giá thầu trên cả hai phân đoạn LAT này như nhau. Nếu bạn đánh giá hai phân đoạn này khác nhau, hãy tạo chiến dịch được nhắm mục tiêu bằng cách thực hiện theo các bước sau:

1. Từ [Bảng điều khiển Thu hút](https://acquire.dashboard.unity3d.com), chọn ứng dụng, rồi nhấp vào ứng dụng đó. Trang chiến dịch sẽ xuất hiện. Chọn tên chiến dịch bạn muốn sửa đổi.
2. Đảm bảo rằng bạn nhập liên kết theo dõi phân bổ hợp lệ từ một nhà cung cấp có hỗ trợ LAT (xem [danh sách] (#Attribution-partners-and-LAT)ở trên. 
3. Kéo đến **Cài đặt Thiết bị > Theo dõi quảng cáo giới hạn** và nhấp chọn biểu tượng chỉnh sửa.
4. Bỏ đánh dấu phân đoạn bạn muốn chiến dịch này bỏ qua. Ví dụ: 
<br><ul><li> Để nhắm mục tiêu các thiết bị có bật LAT (không thể nhận quảng cáo dựa trên sở thích), chỉ đánh dấu chọn Thiết bị có bật LAT. <br>![Theo dõi quảng cáo giới hạn đặt thành bật.](https://github.com/Applifier/unity-ads/wiki/advertising/LATon.png)</li><li>Để nhắm mục tiêu các thiết bị đã tắt LAT (có thể nhận quảng cáo dựa trên sở thích), chỉ đánh dấu chọn Thiết bị đã tắt LAT.</li></ul>

#### Khắc phục sự cố 
Nếu bạn thấy thông báo khi kéo đến phần cài đặt Theo dõi quảng cáo giới hạn, hãy tham khảo bảng sau: 


| Thông báo  | Nguyên nhân | Giải pháp |
| ------------- | ------------- | ------------- |
|`Use an attribution provider that supports LAT.` | [Liên kết theo dõi phân bổ] (#attribution-links)cho chiến dịch này không hỗ trợ LAT. |Chuyển sang [đối tác phân bổ] (#attribution-partners-and-LAT)có hỗ trợ LAT. |
|`Add a supported tracking link.` | Không có liên kết theo dõi phân bổ nào được liệt kê.| Thêm [liên kết theo dõi] (#attribution-links)vào chiến dịch, sử dụng [đối tác phân bổ] (#attribution-partners-and-LAT)có hỗ trợ LAT.|


### Kích thước Màn hình (chỉ dành cho Google)
Chọn biểu tượng chỉnh sửa, rồi đánh dấu vào tất cả các tùy chọn mong muốn:

* **nhỏ** (tối thiểu 426 x 320 pixel)
* **trung bình** (tối thiểu 470 x 320 pixel)
* **lớn** (tối thiểu 640 x 480 pixel)
* **rất lớn** (tối thiểu 960 x 720 pixel)

Chọn **LƯU** để áp dụng các tùy chọn của bạn.

### Mật độ Màn hình (chỉ dành cho Google)
Chọn biểu tượng chỉnh sửa, rồi đánh dấu vào tất cả các tùy chọn mong muốn:

* **Ldpi** (120dpi)
* **mdpi** (160dpi)
* **hdpi** (240dpi)
* **xhdpi** (320dpi)
* **xxhdpi** (480dpi)
* **xxxhdpi** (640dpi)
 
Chọn **LƯU** để áp dụng các tùy chọn của bạn.

## Liên kết phân bổ
Ba sự kiện có thể đo lường mức độ tương tác của người dùng với chiến dịch quảng cáo video của bạn:

* Lượt bắt đầu (số lần hiển thị)
* Lượt xem hoàn chỉnh
* Lượt nhấp

Để báo cáo chính xác các sự kiện này, bạn phải [có được liên kết theo dõi phân bổ] (https://unityads.unity3d.com/help/advertising/s2s-install-tracking)từ dịch vụ phân bổ nội bộ hoặc của bên thứ ba. Mục này giải thích cách sử dụng Bảng điều khiển thu hút để gắn các liên kết này vào chiến dịch.

### Tôi lấy liên kết theo dõi phân bổ ở đâu?

Tham khảo [Theo dõi lượt cài đặt từ máy chủ đến máy chủ] (https://unityads.unity3d.com/help/advertising/s2s-install-tracking) để biết nơi lấy liên kết bạn cần cho bước này. 

**Lưu ý:** Nếu bạn muốn phân biệt các chiến dịch dựa trên cài đặt *Theo dõi quảng cáo giới hạn*   (LAT) của thiết bị iOS, hãy nhớ chọn [đối tác phân bổ có hỗ trợ LAT](#attribution-partners-and-LAT).

### Thiết lập liên kết 

Khi bạn đã có được liên kết:

1. Di chuyển đến [Bảng điều khiển thu hút](https://acquire.dashboard.unity3d.com)
2. Nhấp chọn ứng dụng bạn muốn, rồi chọn tên chiến dịch bạn muốn theo dõi.
3. Kéo đến **Liên kết phân bổ**.
4. Nhấp chọn biểu tượng chỉnh sửa, rồi sao chép các URL phù hợp vào các trường phù hợp tương ứng.


| **Cài đặt** | **Mô tả** | **Yêu cầu** |
| ----------- | --------------- | ------------ |
| `Start (Impression)` | Kích hoạt khi người chơi bắt đầu xem video. Liên kết bắt đầu sẽ thực thi ngay trước khi quảng cáo bắt đầu phát, giúp bạn đo lường phạm vi tiếp cận. |  Đề xuất sử dụng |
| `Completed view` |Kích hoạt khi người chơi xem xong video.<br><br>**Lưu ý**: Trường này bị ẩn theo mặc định. Để hiển thị, nhấp chọn **Hiển thị nâng cao**.| Không bắt buộc |
| `Click` | Kích hoạt khi người chơi nhấp chọn nút tải xuống. | Bắt buộc |

**Lưu ý:** Các chiến dịch yêu cầu một liên kết phân bổ **Lượt nhấp**. Tuy nhiên, chúng tôi đề xuất chỉ định cả liên kết phân bổ **Lượt bắt đầu (Số lần hiển thị)** và **Lượt xem hoàn chỉnh**. Thu thập các cài đặt này giúp bạn so sánh các chiến dịch hiệu quả hơn. 

**Lưu ý:** Nếu bạn muốn phân biệt các chiến dịch dựa trên cài đặt Theo dõi quảng cáo giới hạn (LAT), hãy nhớ chọn [đối tác phân bổ] (#attribution-partners-and-LAT)có hỗ trợ LAT.

### Yêu cầu định dạng URL

**QUAN TRỌNG:** Hãy đảm bảo TẤT CẢ liên kết tuân thủ các yêu cầu sau đây.  Nếu không, quá trình phân bổ sẽ không hoạt động chính xác.

* URL và hoạt động chuyển hướng đều sử dụng HTTPS.
* URL chứa ít nhất mã thông báo tùy chỉnh động `{ifa}`.
* Hoạt động chuyển hướng HTTP phải được thực hiện thông qua mã HTTP 3XX chứ không phải qua HTML/Javascript.
* URL không thể chuyển hướng đến Cửa hàng Ứng dụng Apple hoặc cửa hàng Google Play.

Khi bạn lưu liên kết phân bổ, bảng điều khiển sẽ kiểm tra lỗi để xác thực rằng URL đã đúng cú pháp. 

### Khắc phục sự cố
#### Triệu chứng
Bạn thấy tỷ lệ chuyển đổi bằng không vì Unity ngừng phân phối chiến dịch hoặc báo cáo từ đối tác phân bổ không hiển thị lượt bắt đầu, lượt xem hoặc lượt cài đặt.

#### Nguyên nhân 
Kể cả khi đã vượt qua quá trình xác thực, URL vẫn có thể không chính xác do lỗi đánh máy hoặc vấn đề khác. 

#### Giải pháp
Hãy thử những cách sau:

* Kiểm tra kỹ liên kết phân bổ và sửa lỗi đánh máy.
* Đảm bảo rằng liên kết phân bổ tuân thủ các quy tắc định dạng URL được liệt kê ở trên. 
* Chắc chắn rằng liên kết phân bổ phù hợp được đặt ở trường phù hợp. (Ví dụ: không đặt liên kết **Lượt xem hoàn chỉnh** vào trường **Lượt nhấp**.)

#### Tìm hiểu thêm ở đâu
Để tìm hiểu thêm về liên kết phân bổ, hãy tham khảo [Theo dõi lượt cài đặt từ máy chủ đến máy chủ](https://unityads.unity3d.com/help/advertising/s2s-install-tracking).

 