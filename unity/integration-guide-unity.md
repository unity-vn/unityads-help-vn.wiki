/*  
Tiêu đề: Hướng dẫn tích hợp cho Unity
Mô tả: Hướng dẫn tích hợp Unity Ads trong Unity (C#)  
Phân loại: 1 
*/

LƯU Ý: Tài liệu này đang trong quá trình cập nhật nhằm mô tả thiết kế mẫu bảng điều khiển tập trung hợp nhất mới. Tham khảo [Hướng dẫn sử dụng bảng điều khiển mới] (https://unityads.unity3d.com/help/The-New-Dashboard)để tìm hiểu về các điểm nổi bật và cách sử dụng bảng điều khiển mới. 

## Tổng quan
Hướng dẫn này bao gồm việc tích hợp triển khai Unity Ads trong trò chơi được tạo với Unity của bạn.

* Nếu bạn là nhà phát triển iOS sử dụng Objective-C, [hãy nhấp vào đây](https://unityads.unity3d.com/help/ios/integration-guide-ios). 
* Nếu bạn là nhà phát triển Android sử dụng Java, hãy [nhấp vào đây](https://unityads.unity3d.com/help/android/integration-guide-android). 
* [Nhấp vào đây](https://unityads.unity3d.com/help/unity/api-unity) để tham khảo về Unity (C#) API.

#### Trong hướng dẫn này:
* [Triển khai quảng cáo cơ bản](#basic-ads-implementation)
* [Quảng cáo có thưởng](#rewarded-video-ads)
* [Banner quảng cáo](#banner-ads)
* [Tích hợp cho các Vị trí Cá nhân hóa](#integration-for-personalized-placements)
* [Kiểm tra việc triển khai của bạn](#testing)

## Triển khai quảng cáo cơ bản
### Định cấu hình Dự án của bạn
#### Đặt mục tiêu dựng
Sử dụng cửa sổ [ Thiết lập xây dựng] để định cấu hình Dự án của bạn cho một nền tảng được hỗ trợ(https://docs.unity3d.com/Manual/BuildSettings.html). Đặt nền tảng thành **iOS** hoặc **Android**, sau đó nhấp vào **Chuyển đổi nền tảng**.

![Đặt mục tiêu xây dựng trong Unity Editor](https://github.com/Applifier/unity-ads/wiki/unity/BuildTargets.png)

### Cài đặt Unity Ads
Để đảm bảo có phiên bản Unity Ads mới nhất, hãy tải xuống thông qua cửa hàng Tài sản hoặc Trình quản lý gói Unity trong Trình chỉnh sửa.

**Quan trọng**: Bạn phải chọn Tài sản hoặc gói. Cài đặt cả hai có thể dẫn đến lỗi trong quá trình dựng.

#### Sử dụng gói Tài sản
[Tải] (https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)xuống phiên bản mới nhất của Unity Ads từ cửa hàng Tài sản. Để biết thông tin về cách tải xuống và cài đặt gói Tài sản, hãy tham khảo [tài liệu về gói Tài sản](https://docs.unity3d.com/2018.1/Documentation/Manual/AssetPackages.html). 

#### Sử dụng Trình quản lý gói
Cài đặt phiên bản Unity Ads mới nhất thông qua [Trình quản lý gói Unity bằng cách thực hiện](https://docs.unity3d.com/Manual/upm-ui.html) theo các bước sau:

1. Trong Unity Editor, hãy chọn **Cửa sổ** > **Trình quản lý gói** để mở Trình quản lý gói.
2. Chọn gói **Quảng cáo** từ danh sách, sau đó chọn phiên bản được xác minh gần đây nhất.
3. Nhấp vào nút **Cài đặt** hoặc **Cập nhật**.

### Tạo một Vị trí
[Vị trí] (https://unityads.unity3d.com/help/monetization/placements)là các sự kiện được kích hoạt trong trò chơi của bạn, hiển thị nội dung kiếm tiền. Quản lý Vị trí từ tab **Hoạt động** của [Bảng điều khiển dành cho nhà phát triển] (https://operate.dashboard.unity3d.com/)bằng cách chọn Dự án của bạn, sau đó từ thanh điều hướng bên trái, chọn **Kiếm tiền**> **Vị trí**.

Nhấp vào nút **ADD PLACEMENT** để hiển thị dấu nhắc Tạo Vị trí. Đặt tên cho Vị trí quảng cáo của bạn và chọn loại của nó:

* Chọn **Non-rewarded ** để hiển thị quảng cáo xen kẽ cơ bản hoặc nội dung khuyến mại. Vị trí quảng cáo không tặng thưởng cho phép người chơi bỏ qua quảng cáo sau một khoảng thời gian nhất định.
* Chọn **Rewarded** cho phép người chơi chọn tham gia xem quảng cáo để đổi lấy các ưu đãi. Vị trí quảng cáo có thưởng không cho phép người chơi bỏ qua quảng cáo.
* Lựa chọn **Banner** để tạo Vị trí đặt Banner quảng cáo chuyên dụng. 

Theo mặc định, mọi dự án hỗ trợ Unity Ads đều có Vị trí '`video`' (không tặng thưởng) và '`rewardedVideo`' (có tặng thưởng). Vui lòng sử dụng một trong những yếu tố này cho lần triển khai đầu tiên nếu chúng phù hợp với nhu cầu của bạn hoặc tạo ra một phiên bản của riêng bạn.

### Khởi tạo SDK
Để khởi tạo SDK, bạn phải tham chiếu ID Trò chơi của Dự án lên nền tảng thích hợp. Bạn có thể xác định vị trí ID trên tab **Hoạt động** của [Bảng điều khiển dành cho nhà phát triển](https://operate.dashboard.unity3d.com/) bằng cách chọn Dự án, sau đó từ thanh điều hướng bên trái, chọn **Cài đặt **> **Cài đặt dự án** (xem phần [hướng dẫn Bảng điều khiển](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings) trên **Cài đặt dự án** để biết thêm chi tiết). 

Trong tiêu đề tập lệnh trò chơi của bạn, hãy bao gồm không gian tên \[`UnityEngine.Advertisements`\] (#kiếm tiền). Khởi tạo SDK sớm trong vòng đời thời gian vận hành của trò chơi, tốt nhất là khi khởi chạy, sử dụng hàm \[\] `Initialize`(#khởi tạo). Ví dụ:

```
using UnityEngine;
using UnityEngine.Advertisements;

public class InitializeAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    void Start () {
        Advertisement.Initialize (gameId, testMode);
    }
}
```

### Quảng cáo hiển thị xen kẽ
Để hiển thị quảng cáo xen kẽ toàn màn hình bằng \[`Advertisements`API\] (https://unityads.unity3d.com/help/unity/api-unity#advertisements), chỉ cần khởi chạy SDK và sử dụng `Show`chức năng.

#### Ví dụ về quảng cáo xen kẽ
```
using UnityEngine;
using UnityEngine.Advertisements;

public class InterstitialAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    void Start () {
        // Initialize the Ads service:
        Advertisement.Initialize(gameId, testMode);
    }
    
    public void ShowInterstitialAd() {
        // Check if UnityAds ready before calling Show method:
        if (Advertisement.IsReady()) {
        	Advertisement.Show();
        } 
        else {
        	Debug.Log("Interstitial ad not ready at the moment! Please try again later!");
        }
    }
}
```

### Quảng cáo video có tặng thưởng
Thưởng cho người chơi khi xem quảng cáo giúp tăng mức độ tương tác của người dùng, dẫn đến doanh thu cao hơn. Ví dụ: người chơi có thể được thưởng tiền trong trò chơi, vật phẩm tiêu hao, lượt chơi bổ sung hoặc hệ số kinh nghiệm. Để tìm hiểu thêm về cách thiết kế quảng cáo có tặng thưởng sao cho hiệu quả, tham khảo tài liệu về [Các phương pháp quảng cáo hay nhất](https://unityads.unity3d.com/help/resources/best-practices).

Để tặng thưởng cho người chơi vì đã xem toàn bộ video quảng cáo, hãy triển khai phương pháp gọi lại bằng cách sử dụng \[ `ShowResult`result\] (https://unityads.unity3d.com/help/unity/api-unity#showresult) để kiểm tra xem người dùng đã hoàn thành quảng cáo hay chưa và có được thưởng hay không.

#### Ví dụ về video có tặng thưởng
```
using UnityEngine;
using UnityEngine.Advertisements;

public class RewardedAdsScript : MonoBehaviour, IUnityAdsListener { 

    string gameId = "1234567";
    string myPlacementId = "rewardedVideo";
    bool testMode = true;

    // Initialize the Ads listener and service:
    void Start () {
        Advertisement.AddListener (this);
        Advertisement.Initialize (gameId, testMode);
    }

    public void ShowRewardedVideo() {
        // Check if UnityAds ready before calling Show method:
        if (Advertisement.IsReady(myPlacementId)) {
        	Advertisement.Show(myPlacementId);
        } 
        else {
        	Debug.Log("Rewarded video is not ready at the moment! Please try again later!");
        }
    }
    
    // Implement IUnityAdsListener interface methods:
    public void OnUnityAdsDidFinish (string placementId, ShowResult showResult) {
        // Define conditional logic for each ad completion status:
        if (showResult == ShowResult.Finished) {
            // Reward the user for watching the ad to completion.
        } else if (showResult == ShowResult.Skipped) {
            // Do not reward the user for skipping the ad.
        } else if (showResult == ShowResult.Failed) {
            Debug.LogWarning ("The ad did not finish due to an error.");
        }
    }
    
    public void OnUnityAdsReady (string placementId) {
        // If the ready Placement is rewarded, show the ad:
        if (placementId == myPlacementId) {
            // Optional actions to take when the placement becomes ready(For example, enable the rewarded ads button)
        }
    }

    public void OnUnityAdsDidError (string message) {
        // Log the error.
    }

    public void OnUnityAdsDidStart (string placementId) {
        // Optional actions to take when the end-users triggers an ad.
    } 

    // When the object that subscribes to ad events is destroyed, remove the listener:
    public void OnDestroy() {
        Advertisement.RemoveListener(this);
    }
}
```

### Các nút quảng cáo video có tặng thưởng
Sử dụng nút để cho phép người chơi chọn xem quảng cáo là cách triển khai phổ biến đối với quảng cáo video có tặng thưởng. Sử dụng mã ví dụ bên dưới để tạo nút quảng cáo có tặng thưởng. Quảng cáo sẽ hiển thị khi nút quảng cáo được nhấn, miễn là có sẵn quảng cáo. Để định cấu hình nút trong Unity Editor:

1. Lựa chọn **Đối tượng trò chơi** > **Giao diện người dùng** > **Nút** để thêm một nút vào Cảnh của bạn.
2. Chọn nút bạn đã thêm vào Cảnh của mình, sau đó thêm thành phần tập lệnh vào đó bằng Trình kiểm tra (**Thêm thành phần**> **Tập lệnh mới**). Đặt tên tập lệnh để `RewardedAdsButton`khớp với tên lớp.
3. Mở tập lệnh và thêm mã sau:

``` 
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Advertisements;

[RequireComponent (typeof (Button))]
public class RewardedAdsButton : MonoBehaviour, IUnityAdsListener {
    
    #if UNITY_IOS
    private string gameId = "1486551";
    #elif UNITY_ANDROID
    private string gameId = "1486550";
    #endif
    
    Button myButton;
    public string myPlacementId = "rewardedVideo";

    void Start () {   
        myButton = GetComponent <Button> ();

        // Set interactivity to be dependent on the Placement’s status:
        myButton.interactable = Advertisement.IsReady (myPlacementId); 
        
        // Map the ShowRewardedVideo function to the button’s click listener:
        if (myButton) myButton.onClick.AddListener (ShowRewardedVideo);
        
        // Initialize the Ads listener and service:
        Advertisement.AddListener (this);
        Advertisement.Initialize (gameId, true);
    }

    // Implement a function for showing a rewarded video ad:
    void ShowRewardedVideo () {
        Advertisement.Show (myPlacementId);
    }

    // Implement IUnityAdsListener interface methods:
    public void OnUnityAdsReady (string placementId) {
        // If the ready Placement is rewarded, activate the button: 
        if (placementId == myPlacementId) {        
            myButton.interactable = true;
        }
    }

    public void OnUnityAdsDidFinish (string placementId, ShowResult showResult) {
        // Define conditional logic for each ad completion status:
        if (showResult == ShowResult.Finished) {
            // Reward the user for watching the ad to completion.
        } else if (showResult == ShowResult.Skipped) {
            // Do not reward the user for skipping the ad.
        } else if (showResult == ShowResult.Failed) {
            Debug.LogWarning (“The ad did not finish due to an error.”);
        }
    }

    public void OnUnityAdsDidError (string message) {
        // Log the error.
    }

    public void OnUnityAdsDidStart (string placementId) {
        // Optional actions to take when the end-users triggers an ad.
    } 
}
```

## Banner quảng cáo
### Cấu hình vị trí
Quảng cáo banner yêu cầu một loại Vị trí đặt banner chuyên dụng cụ thể. 

![Ví dụ về quảng cáo banner trong trò chơi](https://github.com/Applifier/unity-ads/wiki/unity/BannerExample.png)

### Triển khai tập lệnh
Trong tiêu đề tập lệnh Vị trí của bạn, khai báo `UnityEngine.Advertisements`vùng tên chứa `Banner`lớp. Tiếp theo, khởi tạo SDK và sử dụng để `Banner.Show`hiển thị quảng cáo biểu ngữ. 

#### Ví dụ về quảng cáo banner

```
using System.Collections;
using UnityEngine;
using UnityEngine.Advertisements;

public class BannerAdScript : MonoBehaviour {

    public string gameId = "1234567";
    public string placementId = "bannerPlacement";
    public bool testMode = true;

    void Start () {
        Advertisement.Initialize(gameId, testMode);
        StartCoroutine(ShowBannerWhenInitialized());
    }

    IEnumerator ShowBannerWhenInitialized () {
        while (!Advertisement.isInitialized) {
            yield return new WaitForSeconds(0.5f);
        }
        Advertisement.Banner.Show (placementId);
    }
}
```

**Quan trọng**! `Banner`Lớp này là một phần của \[`Advertisements`API\] (https://unityads.unity3d.com/help/unity/api-unity#advertisements). Khi sử dụng quảng cáo banner cùng với \[`Monetization`API\] (https://unityads.unity3d.com/help/unity/api-unity#monetization) (xem phần **Tích hợp cho Vị trí Cá nhân hóa** phía dưới), bạn phải khởi chạy SDK Kiếm tiền trước khi truy cập bất kỳ lớp hoặc thành viên nào của `Advertisements`API. Việc truy cập `Advertisements`API trước khi khởi chạy SDK kiếm tiền sẽ khiến việc truy xuất nội dung không thành công.

#### Vị trí banner
Theo mặc định, quảng cáo banner hiển thị cố định ở chính giữa dưới cùng màn hình, hỗ trợ độ phân giải 320 x 50 hoặc 728 x 90 pixel. Để chỉ định vị trí đặt banner, sử dụng \[`Banner.SetPosition`\](https://unityads.unity3d.com/help/unity/api-unity#set-position) API. Ví dụ:

```
Advertisement.Banner.SetPosition (BannerPosition.TOP_CENTER);
```

## Thử nghiệm
Trước khi xuất bản trò chơi, hãy bật chế độ thử nghiệm bằng cách làm theo các bước sau: 

1. Từ tab **Hoạt động trong** Bảng điều khiển dành cho [nhà phát triển](https://operate.dashboard.unity3d.com/), hãy chọn Dự án của bạn.
2. Từ thanh điều hướng bên trái, chọn **Cài đặt **> **Cài đặt dự án**.
3. Kéo xuống phần **Chế độ thử nghiệm** và nhấp vào nút chỉnh sửa trên một nền tảng (*Apple App Store* hoặc *Google Play Store*), đánh dấu vào ô **Ghi đè chế độ kiểm tra máy khách**, sau đó chọn **nút Buộc chế độ kiểm tra BẬT**.

Trong Unity Editor, hãy nhấp vào nút phát để chạy Dự án và kiểm tra việc triển khai quảng cáo của bạn.

**Lưu ý**: Bạn phải bật chế độ thử nghiệm trước khi thử nghiệm tích hợp quảng cáo, để tránh bị gắn cờ gian lận.