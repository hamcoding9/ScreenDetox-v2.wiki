# FCM 초기 설정
### 1. Firebase SDK 추가
* 앱 수준 Gradle 파일에 Firebase 클라우드 메시징 Android 라이브러리 종속 항목 추가

```
implementation 'com.google.firebase:firebase-messaging-ktx'
implementation 'com.google.firebase:firebase-analytics-ktx'
```

### 2. FCM Service 생성
* `Manifest.xml`에 등록
```xml
<service
    android:name=".kotlin.MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

* Fcm Service.kt
```Kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        Log.d(TAG, "From: ${remoteMessage.from}")

        if (remoteMessage.data.isNotEmpty()) {
           // 메시지 수신 시 실행할 함수
        }
    }

    override fun onNewToken(token: String) {
        Log.d(TAG, "Refreshed token: $token")
        sendRegistrationToServer(token)
    }
```
### 3. 등록 토큰 엑세스
* 디바이스의 등록 토큰 가져오기

```Kotlin
FirebaseMessaging.getInstance().token.addOnCompleteListener(OnCompleteListener { task ->
    if (!task.isSuccessful) {
        Log.w("fcm", "Fetching FCM registration token failed", task.exception)
        return@OnCompleteListener
    }
    val token = task.result
    Log.d("fcm", "토큰 받아오기 성공 $token")
})
```

### 4. Firebase Console에서 테스트 메시지 보내기
* 이 부분은 해당 문서 참고: [백그라운드 앱에 테스트 메시지 보내기](https://firebase.google.com/docs/cloud-messaging/android/first-message?hl=ko#kotlin+ktx)
![image](https://user-images.githubusercontent.com/102295347/228724562-5da93889-3d05-4c03-a808-13401f574d68.png)

### 5. 개발 시작!
