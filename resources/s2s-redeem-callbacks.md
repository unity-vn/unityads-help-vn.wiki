/*
Tiêu đề: Lệnh gọi lại đổi từ máy chủ sang máy chủ  
Phân loại: 4
*/

![Minh họa lệnh gọi lại S2S](https://github.com/Applifier/unity-ads/wiki/resources/s2sIllustration.png)

Lệnh gọi lại từ máy chủ đến máy chủ được gửi đến máy chủ của bạn khi người dùng đã xem quảng cáo. Bạn có thể sử dụng các lệnh gọi lại này để thưởng cho người chơi bằng hàng hóa ảo và một số ví dụ như phát hiện và ngăn chặn gian lận.

Lưu ý: Theo mặc định, lệnh gọi lại đổi từ máy chủ sang máy chủ không khả dụng. Nếu muốn kích hoạt chúng cho trò chơi của mình, vui lòng [liên hệ với bộ phận hỗ trợ của chúng tôi](mailto:unityads-support@unity3d.com). Cung cấp (các) ID trò chơi của bạn và (các) URL gọi lại tương ứng của chúng trong tin nhắn. Sau đó, chúng tôi sẽ gửi cho bạn một mã băm bí mật được sử dụng để ký và xác thực các lệnh gọi lại.

Sau khi người chơi xem xong video của bạn, máy chủ Unity Ads sẽ gửi một lệnh gọi lại đã ký đến URL do bạn chỉ định. Việc này được thực hiện trước khi thực sự kết thúc video, để có thể hoàn thành chu kỳ tặng thưởng trước khi người dùng trở lại trò chơi. Hiển thị thông báo phần thưởng sau khi xem quảng cáo xong. Điều này nhằm tránh người dùng bị phân tâm cho đến khi video thực sự kết thúc.

Tùy thuộc vào lưu lượng truy cập, có thể mất một khoảng thời gian để các lệnh gọi lại đến nơi. Để đảm bảo trải nghiệm chơi trò chơi mượt mà, hãy thưởng ngay cho người chơi và sử dụng lệnh gọi lại S2S để kiểm tra tính đúng đắn chống lại gian lận.

Để sử dụng lệnh gọi lại S2S, bạn cần đặt ID máy chủ (sid) trước khi hiển thị quảng cáo.

Ví dụ về Unity:

```
using UnityEngine;
using System.Collections;
using UnityEngine.Advertisements;

public class UnityAdsManager : MonoBehaviour
{
    public string gameId;
    public string placement = "rewardedVideo"

    // Call this function when Advertisement.IsReady == true.
    public void ShowAd() {

        ShowOptions options = new ShowOptions();

        // setting the server ID
        options.gamerSid = "your-side-id";

        Advertisement.Show(placementID, options);
    }
}
```

Trong các SDK Unity Ads gốc, điều này được thực hiện với ```PlayerMetaData``` lớp API.

Ví dụ về Android:
```
    if(UnityAds.isReady()) {
        PlayerMetaData playerMetaData = new PlayerMetaData(context);
        playerMetaData.setServerId("example");
        playerMetaData.commit();

        UnityAds.show(activity);
    }
```

Ví dụ về iOS:

```
    if([UnityAds isReady]) {
        id playerMetaData = [[UADSPlayerMetaData alloc] init];
        [playerMetaData setServerId:@"example"];
        [playerMetaData commit];

        [UnityAds show:self];
    }
```

#### Nguồn gốc lệnh gọi lại
Lệnh gọi lại sẽ đến từ các địa chỉ IP/mạng được liệt kê trong [https://static.applifier.com/public_ips.json](https://static.applifier.com/public_ips.json). Danh sách sẽ được cập nhật vào ngày đầu tiên của mỗi tháng. Đơn vị phát hành có thể bỏ qua hoặc chặn các lệnh gọi lại một cách an toàn từ mọi nơi.

#### Định dạng URL gọi lại
Yêu cầu là ```GET```yêu cầu HTTP/1.1 tới một URL có định dạng sau:
>
> [CALLBACK_URL][SEPARATOR1]sid=[SID][SEPARATOR]oid=[OID][SEPARATOR]hmac=[SIGNATURE]
>

trong đó các tham số và nội dung có thể được giải thích như sau.

|Tham số|Nội dung|
|---------|-------|
|CALLBACK_URL|URL nền tảng của URL gọi lại, ví dụ:`https://developer.example.com/award.php?productid=1234`. Để định cấu hình điều này, hãy liên hệ với unityads-support@unity3d.com |
|DẤU PHÂN CÁCH1|`&` hoặc`?`: Nếu `?`chưa tồn tại trong URL, `?`được sử dụng, nếu không `&s`ẽ được sử dụng.|
|SID|ID người dùng hoặc bất kỳ dữ liệu tùy chỉnh nào bạn muốn gửi đến điểm cuối của mình. Ví dụ trên minh họa việc đặt ID máy chủ trên các nền tảng khác nhau. Ví dụ `1234567890`|
|DẤU PHÂN CÁCH|`&`|
|OID|Ví dụ: ID Ưu đãi duy nhất do máy chủ Unity Ads tạo ra`0987654321`|
|DẤU PHÂN CÁCH|`&`|
|CHỮ KÝ|ví dụ: mã băm HDMAC-MD5 của một chuỗi tham số, như được mô tả bên dưới `106ed4300f91145aff6378a355fced73`|

Ví dụ:
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73

### Ký URL gọi lại
Yêu cầu URL gọi lại sẽ có chữ ký đính kèm với các tham số URL. Chữ ký là mã băm HDMAC-MD5 của chuỗi tham số được tạo bằng cách nối tất cả các tham số URL ở dạng key = value ngoại trừ hmac, theo thứ tự bảng chữ cái được phân tách bằng dấu phẩy.

Ví dụ: một URL gọi lại với SID và OID của `https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321`sẽ có chuỗi tham số '`xyzKEY`' được băm bằng khóa băm bí mật '`oid=0987654321,productid=1234,sid=1234567890`' (bạn sẽ nhận được mã băm bí mật từ một trong những kỹ sư hỗ trợ của chúng tôi khi họ bật lệnh gọi lại cho bạn) sẽ cho mã băm của '`106ed4300f91145aff6378a355fced73`'. Do đó, lệnh gọi lại giải thưởng sẽ được kích hoạt đến một URL:

```
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73
```

**Lưu ý:** Tất cả các tham số có trong url gọi lại phải được bao gồm trong tính toán chữ ký theo thứ tự bảng chữ cái. Nếu không các chữ ký sẽ không khớp.

#### Phản hồi lệnh gọi lại
Nếu yêu cầu vượt qua tất cả các bước kiểm tra và người dùng được trao tặng vật phẩm, thì URL phải phản hồi bằng HTTP/1.1 200 OK và bao gồm ký tự “```1```″ trong phần nội dung của yêu cầu HTTP:

```
HTTP/1.1 200 OK
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 8

1
```
Nếu có lỗi, máy chủ sẽ trả về lỗi HTTP trong phạm vi 400 hoặc 500 với lỗi con người có thể đọc được (ví dụ: khi OID đã được sử dụng hoặc chữ ký không khớp hoặc bất kỳ lỗi nào khác khi người dùng cuối cùng không có mặt hàng đã hứa):

```
HTTP/1.1 400 ERROR
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 12

Duplicate order
```

#### Ví dụ về cuộc gọi lại trong```node.js```
Ví dụ sau cho thấy cách xác minh chữ ký bằng ```node.js```+ diễn tả:

```
// NODE.js S2S callback endpoint sample implementation
// Unity Ads

var express = require('express');
var crypto = require('crypto')
var app = express();


app.listen(process.env.PORT || 3412);

function getHMAC(parameters, secret) {
	var sortedParameterString = sortParams(parameters);
	return crypto.createHmac('md5', secret).update(sortedParameterString).digest('hex');
}

function sortParams(parameters) {
	var params = parameters || {};
	return Object.keys(params)
		.filter(key => key !== 'hmac')
		.sort()
		.map(key => params[key] === null ? `${key}=` : `${key}=${params[key]}`)
		.join(',');
}

app.get('/', function (req, res) {

	var sid = req.query.sid;
	var oid = req.query.oid;
	var hmac = req.query.hmac;

	// Save the secret as an environment variable. If none is set, default to xyzKEY
	var secret = process.env.UNITYADSSECRET || 'xyzKEY';

	var newHmac = getHMAC(req.query, secret);

	if (hmac === newHmac) {
		// Signatures match

		// Check for duplicate oid here (player already received reward) and return 403 if it exists

		// If there's no duplicate - give virtual goods to player. Return 500 if it fails.

		// Save the oid for duplicate checking. Return 500 if it fails.

		// Callback passed, return 200 and include '1' in the message body
		res.status(200).send('1');

	} else {
		// no match
		res.sendStatus(403);
	}

});
```

#### Ví dụ về cuộc gọi lại trong PHP
Ví dụ sau cho thấy cách xác minh chữ ký trong PHP:

```
<?php
function generate_hash($params, $secret) {
   ksort($params); // All parameters are always checked in alphabetical order
   $s = '';
   foreach ($params as $key => $value) {
     $s .= "$key=$value,";
   }
   $s = substr($s, 0, -1);
   $hash = hash_hmac('md5', $s, $secret);
   return $hash;
}

$hash = $_GET['hmac'];
unset($_GET['hmac']);
$signature = generate_hash($_GET, 'xyzKEY'); // insert here the secret hash key you received from Unity Ads support
error_log("req hmac".$hash);
error_log("sig hmac".$signature);

// check signature
if($hash != $signature) { header('HTTP/1.1 403 Forbidden'); echo "Signature did not match"; exit; }

// check duplicate orders
if(check_duplicate_orders($_GET['oid']) { header('HTTP/1.1 403 Forbidden'); echo "Duplicate order"; exit; }

// if not then give the player the item and check that it succeeds.
if(!give_item_to_player($_GET['sid'], $_GET['product']) { header('HTTP/1.1 500 Internal Server Error'); echo "Failed to give item to the player"; exit; }

// save the order ID for duplicate checking
if(save_order_number($_GET['oid']) { header('HTTP/1.1 500 Internal Server Error'); echo "Order ID saving failed, user granted item"; exit; }

// everything OK, return "1"
header('HTTP/1.1 200 OK');
echo "1";
?>
```

[1000]: https://blogs.unity3d.com/2016/08/22/unity-ads-platform-update-integration-tutorials/
