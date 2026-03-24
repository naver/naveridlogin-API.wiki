# SDK 가이드

네이버 아이디로 로그인은 Android, iOS, JavaScript 환경에서 사용할 수 있는 SDK를 제공합니다.

공식 SDK 문서: https://developers.naver.com/docs/login/sdks/sdks.md

---

## SDK 종류

| SDK | 지원 환경 | 특징 |
|-----|-----------|------|
| Android SDK | Android 5.0 (API 21) 이상 | 네이버 앱 연동 로그인 지원 |
| iOS SDK | iOS 13 이상 | 네이버 앱 연동 로그인 지원 |
| JavaScript SDK | 웹 브라우저 | 팝업 / 리다이렉트 방식 지원 |

---

## Android SDK

### 설치 (Gradle)

```gradle
// build.gradle (Module)
implementation 'com.navercorp.nid:oauth:5.9.1'
```

### 초기화

```kotlin
NaverIdLoginSDK.initialize(
    context,
    clientId     = "YOUR_CLIENT_ID",
    clientSecret = "YOUR_CLIENT_SECRET",
    clientName   = "YOUR_APP_NAME"
)
```

### 로그인 요청

```kotlin
val launcher = registerForActivityResult(
    NidOAuthLoginContract()
) { result ->
    when (result) {
        NidOAuthLoginResult.Success -> {
            val accessToken = NaverIdLoginSDK.getAccessToken()
        }
        is NidOAuthLoginResult.Failure -> {
            val errorCode = result.errorCode
        }
    }
}

OAuthLoginButton.setOauthLoginCallback(object : OAuthLoginCallback {
    override fun onSuccess() { }
    override fun onFailure(httpStatus: Int, message: String) { }
    override fun onError(errorCode: Int, message: String) { }
})
```

### 참고 링크

- [Android SDK GitHub](https://github.com/naver/naveridlogin-sdk-android)
- [Android SDK 개발 가이드](https://developers.naver.com/docs/login/android/android.md)

---

## iOS SDK

### 설치 (Swift Package Manager)

Xcode → File → Add Packages → 아래 URL 입력:

```
https://github.com/naver/naveridlogin-sdk-ios
```

### 초기화 (Info.plist)

```xml
<key>naverServiceAppUrlScheme</key>
<string>YOUR_URL_SCHEME</string>
```

### 초기화 (AppDelegate)

```swift
NaverThirdPartyLoginConnection.getSharedInstance()?.isNaverAppOauthEnable = true
NaverThirdPartyLoginConnection.getSharedInstance()?.isInAppOauthEnable = true
NaverThirdPartyLoginConnection.getSharedInstance()?.serviceUrlScheme = "YOUR_URL_SCHEME"
NaverThirdPartyLoginConnection.getSharedInstance()?.consumerKey = "YOUR_CLIENT_ID"
NaverThirdPartyLoginConnection.getSharedInstance()?.consumerSecret = "YOUR_CLIENT_SECRET"
NaverThirdPartyLoginConnection.getSharedInstance()?.appName = "YOUR_APP_NAME"
```

### 참고 링크

- [iOS SDK GitHub](https://github.com/naver/naveridlogin-sdk-ios)
- [iOS SDK 개발 가이드](https://developers.naver.com/docs/login/ios/ios.md)

---

## JavaScript SDK

### 스크립트 로드

```html
<script type="text/javascript" src="https://static.nid.naver.com/js/naveridlogin_js_sdk_2.0.2.js"
        charset="utf-8"></script>
```

### 초기화

```javascript
var naverLogin = new naver.LoginWithNaverId({
    clientId: "YOUR_CLIENT_ID",
    callbackUrl: "YOUR_CALLBACK_URL",
    isPopup: false,
    loginButton: {
        color: "green",   // green | white
        type: 3,          // 1 | 2 | 3 | 4
        height: 60
    }
});
naverLogin.init();
```

### 콜백 처리 (Callback 페이지)

```javascript
naverLogin.getLoginStatus(function(status) {
    if (status) {
        var userId = naverLogin.user.getId();
        var email  = naverLogin.user.getEmail();
        var name   = naverLogin.user.getName();
    }
});
```

### 참고 링크

- [JavaScript SDK 개발 가이드](https://developers.naver.com/docs/login/web/web.md)

---

## 공통 주의사항

- Client Secret은 서버 사이드에서만 사용하고 클라이언트 코드에 노출하지 마세요.
- Access Token 만료 시 Refresh Token으로 갱신하세요.
- 사용자 정보 조회 API는 Access Token을 Authorization 헤더에 포함해 호출합니다.

```
GET https://openapi.naver.com/v1/nid/me
Authorization: Bearer {access_token}
```
