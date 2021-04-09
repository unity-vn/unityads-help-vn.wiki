/*
Tiêu đề: Bảo mật dữ liệu
Mô tả: Thông tin về tuân thủ quyền riêng tư của dữ liệu
Phân loại: 5
*/

## Các lớp bảo mật 
Các lớp đối tượng sau chứa cờ (https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act)tuân thủ [COPPA] của ứng dụng yêu cầu, cờ (https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)tuân thủ [GDPR], cờ (https://oag.ca.gov/privacy/ccpa)tuân thủ [CCPA] và cờ chấp thuận của người dùng. 
 
* Để biết thêm thông tin về phương pháp tiếp cận COPPA của Unity, hãy xem tài [liệu COPPA] của Phân tích Unity(https://docs.unity3d.com/2019.1/Documentation/Manual/UnityAnalyticsCOPPA.html).
* Để biết thêm thông tin về phương pháp tiếp cận GDPR của Unity, hãy xem [tài liệu pháp lý về GDPR](https://unity3d.com/legal/gdpr). 

Để nhập và thực hiện các yêu cầu giá thầu dựa trên GDPR, COPPA, CCPA và trạng thái đồng ý của người dùng, Đấu giá thống nhất cung cấp các thông số kỹ thuật OpenRTB được cập nhật để phản ánh các thay đổi liên quan đối với các trường yêu cầu giá thầu: 

### đối tượng và phần mở rộng regs 
Một lớp đối tượng chứa cờ tuân thủ COPPA, GDPR và CCPA của ứng dụng yêu cầu. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `regs.coppa` | int | <pre>"regs": {<br>&nbsp;&nbsp;&quot;coppa&quot;: 1<br>}</pre> | Cờ cho biết yêu cầu đấu thầu có tuân theo các quy định COPPA do FTC Hoa Kỳ thiết lập hay không. <br><br><ul><li>`0`chỉ ra là không.</li><li>`1`chỉ ra là có. Thuộc tính này luôn được chuyển giao khi được đặt là `1`. |
| `regs.ext.gdpr` | int | <pre>"regs": {<br>&nbsp;&nbsp;&quot;ext&quot;: {<br>&nbsp;&nbsp;&nbsp;&nbsp;&quot;gdpr&quot;: 1<br>&nbsp;&nbsp;}<br>}</pre> | Sau khi xác nhận từ chối từ một người dùng bị ảnh hưởng bởi GDPR, cấu trúc yêu cầu cho thiết bị của người dùng đó sẽ gửi một cờ trong `regs.ext` đối tượng có giá trị số nguyê`1`n.<br><br>Unity cũng loại bỏ tất cả thông tin nhận dạng cá nhân (IDFA, AAID, địa chỉ  IP, v.v.) khỏi yêu cầu.<br><br>Thuộc tính này luôn được chuyển khi ứng dụng đến các vùng bị ảnh hưởng. Để biết thêm thông tin về thông số kỹ thuật, vui lòng liên hệ với người quản lý tài khoản Unity của bạn. |
| `regs.ext.us_privacy` | string | <pre>"regs": {<br>&nbsp;&nbsp;&quot;ext&quot;: {<br>&nbsp;&nbsp;&nbsp;&nbsp;&quot;us_privacy&quot;:&quot;1YN-&quot;<br>&nbsp;&nbsp;}<br>}</pre> | Cờ biểu thị sự đồng ý đối với các yêu cầu tuân theo [quy định của CCPA](https://oag.ca.gov/privacy/ccpa). Định dạng chuỗi phải tuân theo [đặc điểm chuỗi bảo mật của IAB tại Hoa Kỳ](https://iabtechlab.com/wp-content/uploads/2019/11/U.S.-Privacy-String-v1.0-IAB-Tech-Lab.pdf) .<br><br>Thuộc tính này luôn được chuyển khi áp dụng cho các vùng bị ảnh hưởng. |

### phần mở rộng đối tượng người dùng 
Một lớp đối tượng chứa cờ yêu cầu sự đồng ý của người dùng để thu thập dữ liệu. 

| **Thuộc tính** | **Kiểu** | **Ví dụ** | **Mô tả** |
|:---|:---|:---|:---| 
| `user.ext.consent` | string | <pre>"user": {<br>&nbsp;&nbsp;&quot;ext&quot;: {<br>&nbsp;&nbsp;&nbsp;&nbsp;&quot;consent&quot;: &quot;1&quot;<br>&nbsp;&nbsp;}<br>}</pre> | Cờ cho biết liệu người dùng cuối có đồng ý với việc thu thập dữ liệu hay không.<br><br><ul><li>`"0"`chỉ ra là không.</li><li>`"1"`chỉ ra là có.</li></ul> |

## Xóa điểm cuối cho người dùng chọn từ chối 
Để tiếp tục nhận được yêu cầu của người dùng tuân theo GDPR, Unity yêu cầu đối tác sẵn sàng tuân thủ để xử lý các yêu cầu từ chối/xóa thông qua một điểm cuối. Unity cũng phải xác nhận việc nhận thông qua thông báo 200 OK (xem phần **Giao thức** bên dưới).  

Khi nhận được yêu cầu từ chối/xóa, đối tác phải hoàn tất việc xóa dữ liệu của người dùng đã nhận được từ Unity Ads. Việc xóa này sẽ ảnh hưởng đến tất cả các hệ thống và hệ thống con trong hệ sinh thái của đối tác. Lưu ý rằng Phụ lục Xử lý dữ liệu của bạn sẽ yêu cầu biện pháp tuân thủ này. 

### Giao thức 
Giao thức yêu cầu xóa quyền chọn từ chối được mô tả như sau: 

* Unity và đối tác giao tiếp thông qua HTTP và do đó đối tác phải thiết lập một điểm cuối HTTP có thể truy cập được. 
* Unity gửi yêu cầu từ chối/xóa trong ```POST```các yêu cầu HTTP. 
* `POST`Nội dung tuân theo cấu trúc này:<br><br><pre>{<br>&nbsp;&nbsp;&quot;id&quot;: &quot;xxx&quot;, // uuid phiên bản 1 xác định yêu cầu<br>&nbsp;&nbsp;&quot;idfa&quot;: &quot;xxxxxx&quot;, // IDFA của người dùng<br>&nbsp;&nbsp;&quot;opt-out&quot;: true, // cờ boolean cho biết người dùng chọn không tham gia<br>&nbsp;&nbsp;&quot;ts&quot;: &quot;1524785925&quot; // dấu thời gian unix<br>}</pre>
* `200` Phản hồi mã trạng thái HTTP cho biết rằng đối tác đã nhận được yêu cầu và sẽ xóa dữ liệu người dùng với IDFA được cung cấp. 
* Nếu đối tác chưa thấy IDFA, họ vẫn phải trả lời bằng mã trạng thái ```200``` HTTP để xác nhận đã nhận được thông báo và ý định xóa dữ liệu.  
* Nếu Unity nhận được mã trạng thái không phải `200` HTTP, nó sẽ thử lại yêu cầu cho đến khi nhận được xác nhận.  
* Bất kỳ trường hợp nào trong thời gian dài không trả lại mã trạng thái `200` HTTP sẽ dẫn đến việc đối tác bị chỉ định là không tuân thủ, tại thời điểm đó Unity sẽ ngừng truyền bất kỳ dữ liệu nào tuân theo GDPR. 

Mọi hành vi không tuân thủ yêu cầu này sẽ dẫn đến việc đối tác không nhận được bất kỳ lưu lượng truy cập nào theo GDPR. Những ngoại lệ từ các đối tác sử dụng giải pháp điểm cuối sẽ chỉ được thực hiện theo từng trường hợp cụ thể. 

### Ví dụ về sự đồng ý được bày tỏ 
```
{ 
    "user": { 
        "ext": { 
            "consent": "1" 
        } 
    }, 
    "regs": { 
        "ext": { 
            "gdpr": 1 
        } 
    } 
} 
```
### Ví dụ về việc chọn từ chối của người dùng 
```
{ 
    "user": { 
        "ext": { 
            "consent": "0" 
        } 
    },
    "regs": { 
        "ext": { 
            "gdpr": 1,
            "us_privacy":"1YN-"  
        } 
    } 
}
```
# Hỗ trợ iOS 14

Vui lòng xem (hướng dẫn) này [https://unityads.unity3d.com/help/programmatic/ios14Support] để biết hướng dẫn về bản phát hành iOS 15 sắp tới.

