
# Một số hướng phát sử dụng App Link trong thực tế
+ 1. request app --> trình duyệt --> callback về app (Oauth2)
+ 2. appB request -->  appA --> appA trả dữ liệu cho appB 
+ 3. mở ứng dụng từ trang web, email, sms, ...
+ 4. mở ứng dụng khác từ ứng dụng hiện tại

# cấu trúc Link
+ **format**: `<scheme>://<host>[<path>][?<query>]`
+ ví dụ 1: `com.example://oauth2redirect/callback?code=1234`
  - giải thích:
  - Scheme → com.example
  - Host → oauth2redirect
  - Path → /callback
  - Query params → ?code=1234

+ ví dụ 2: `com.example:/anything`
  - Scheme → com.example
  - Host → null
  - Path → /anything


# ví dụ: request app --> trình duyệt
```
Bước 1: Cấu hình Custom URL Scheme cho App
trong file AndroidManifest.xml
<activity
    android:name=".AuthActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <!-- Cấu hình custom URL scheme cho App A -->
        <!-- app sẽ nhận với uri là appa://auth/callback -->
        <data
            android:scheme="appa"
             android:path="/callback"
            android:host="auth" />
    </intent-filter>
</activity>

Bước 2: Xử lý uri trong App khi trình duyệt callback về
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Nhận Uri từ Intent được gửi đến khi trình duyệt điều hướng về App A sau khi xác thực
        // giả sử url callback là appa://auth/callback?token=123
        val uri: Uri? = intent?.data
        if (uri != null && uri.scheme == "appa" && uri.host == "auth" && uri.path == "/callback") {
            // Lấy access token từ Uri sau khi xác thực thành công
            val accessToken = uri.getQueryParameter("token")

            if (accessToken != null) {
                // Xử lý token (ví dụ: lưu trữ hoặc gửi về App B)
                Log.d("AuthActivity", "Access Token: $accessToken") // 123
            } else {
                // Xử lý trường hợp xác thực thất bại
                Log.e("AuthActivity", "Xác thực thất bại hoặc không có token")
            }
        }
}

Bước 3: Mở trình duyệt để thực hiện xác thực OAuth
val authUrl = "https://example.com/oauth/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=appa://auth/callback&response_type=token"
val browserIntent = Intent(Intent.ACTION_VIEW, Uri.parse(authUrl))
startActivity(browserIntent)
```

# ví dụ: request appB --> appA --> appB
```
Bước 1: AndroidManifest.xml của App A
<activity
    android:name=".AuthActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <!-- Cấu hình custom URL scheme cho App A -->
        <data
            android:scheme="appa"
            android:host="auth" />
    </intent-filter>
</activity>

Bước 2: Xử lý liên kết request từ App B trong App A
class AuthActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Nhận Uri từ Intent được gửi đến khi mở App A từ URL tùy chỉnh
        val uri: Uri? = intent?.data
        if (uri != null && uri.scheme == "appa" && uri.host == "auth") {
            // Thực hiện xác thực, giả sử xác thực thành công và lấy access token
            val accessToken = "abc123"  // Token giả sử đã nhận được sau khi xác thực thành công

            // Sau khi xác thực xong, điều hướng lại về App B cùng với token
            val returnIntent = Intent(Intent.ACTION_VIEW, Uri.parse("appb://auth/callback?token=$accessToken"))
            startActivity(returnIntent)

            // Đóng App A sau khi hoàn tất xác thực
            finish()
        }
    }
}

Bước 3: AndroidManifest.xml của App B
<activity
    android:name=".CallbackActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <!-- Cấu hình custom URL scheme cho App B để nhận callback -->
        <data
            android:scheme="appb"
            android:host="auth"
            android:path="/callback" />
    </intent-filter>
</activity>

Bước 4: Xử lý callback từ App A trong App B
class CallbackActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val uri: Uri? = intent?.data
        if (uri != null && uri.scheme == "appb" && uri.host == "auth" && uri.path == "/callback") {
            val accessToken = uri.getQueryParameter("token")
            // Xử lý token (ví dụ: lưu trữ hoặc sử dụng để gọi API)
            Log.d("CallbackActivity", "Access Token: $accessToken")
        }
        finish()
    }
}

Bước 5: Gửi yêu cầu xác thực đến App A
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("appa://auth"))
startActivity(intent)

```
