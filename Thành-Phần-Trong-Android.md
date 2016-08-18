# 1. Context là gì . 
Là một lớp cơ bản **chứa** hầu hết thông tin **về môi trường ứng dụng của android**, có nghĩa là mọi thao tác, tương tác với hệ điều hành điều phải qua lớp này.
Nó cung cấp cho những lớp khác các phương thức để tương tác với hệ thống Android.
Nó cho phép **truy cập tới các nguồn tài nguyên** (resources) đã được định nghĩa và các lớp khác. Ví dụ như nó có thể khởi tạo và chạy các activities, các broadcast và các intents,… Chúng ta coi như Context là một lớp ở mức ứng dụng (Application level- liên quan tới hệ thống).
### Context thuộc android.content (android.content.Context).
## why ?
* context giúp chúng ta dễ dàng truy cập và tương tác tới các tài nguyên của hệ thống, các thông tin, các dịch vụ (services), các thông số cấu hình, database, wallpaper, danh bạ, cuộc gọi, kết nối, chế độ rung (vibrator).
* Sở dĩ hầu hết các lớp có liên quan tới UI (layout, button, textview, imageview, listview,…) đều phải super tới Context vì bản thân nó đảm nhiệm việc truy cập resource (R.id, R.layout,….). Nếu chúng ta không tham chiếu tới Context class thì đương nhiên không thể dùng tới các resources mà chúng ta đã tạo ra.

### Mô phỏng 
![context](https://cloud.githubusercontent.com/assets/13708331/17592980/8fd5e6d0-600e-11e6-84ad-f6c85f0569ee.png)

# 2. Content Provider ?
* Một thành phần Content Provider cung cấp dữ liệu từ một ứng dụng tới các ứng dụng khác theo yêu cầu. Những yêu cầu này được xử lý bởi các phương thức của lớp ContentResolver. Một Content Provider có thể sử dụng các cách khác nhau để lưu giữ dữ liệu và dữ liệu có thể được lưu giữ trong một cơ sở dữ liệu, một file, hoặc có thể thông qua một mạng..
* Content Provider giúp bạn tập trung nội dung trong một vị trí và có nhiều các ứng dụng khác nhau có thể truy cập nó khi cần thiết. Một Content Provider vận hành khá giống một cơ sở dữ liệu, nơi mà bạn có thể truy vấn nó, sửa đổi nội dung, cũng như thêm hoặc xóa nội dung bởi sử dụng các phương thức insert(), update(), delete() và query(). Trong hầu hết tình huống, dữ liệu này được lưu trữ trong một SQlite database.
* Một Content Provider được triển khai như là một lớp con của lớp ContentProvider và phải triển khai một tập APIs chuẩn để cho phép các ứng dụng thực hiện các transaction

# 3. Intent là gì ?
* Intent là một cơ cấu cho phép **truyền thông điệp** giữa các thành phần của 1 ứng dụng và giữa các ứng dụng với nhau.

## why use ?

* dùng để tương tác và trao đổi dữ liệu giữa các thành phần trong ứng dụng hoặc là các ứng khác trong hệ thống.

## how ? 
### * Intent có 2 thuộc tính quan trọng là:
* action: là hành động được thực hiện,     vd : ACTION_VIEW, ACTION_MAIN.
* data: là dữ liệu sẽ được xử lý trong action, thường được diễn tả là một **Uri** 
vd : 
   `ACTION_VIEW content://contacts/people/1 - Hiển thị thông tin về người với mã danh 1`

### * Ngoài ra còn có 1 số thuộc tính mà ta có thể bổ sung vào Intent:

> * category: bổ sung thêm thông tin cho action của Intent. VD: CATEGORY_LAUNCHER thông báo sẽ thêm vào Launcher như là một ứng dụng top-level .

> * type: chỉ rõ kiểu của data. 

> * component: chỉ rõ thành phần sẽ nhận và xử lý intent. Khi thuộc tính này được xác định thì các thuộc tính khác sẽ trở thành thuộc tính phụ.

> * extras: mang theo đối tượng Bundle chứa các giá trị bổ sung.

### * Intent được chia làm 2 loại:

* Explicit Intents: intent đã được xác định thuộc tính component, nghĩa là đã chỉ rõ thành phần sẽ nhận và xử lý intent. Thông thường intent dạng này sẽ không bổ sung thêm các thuộc tính khác như action, data. Explicit Intent thường được sử dụng để khởi chạy các activity trong cùng 1 ứng dụng.

* Implicit Intents: Intent không chỉ rõ component xử lý, thay vào đó nó bổ sung thông tin trong các thuộc tính. Khi intent được gửi đi, hệ thống sẽ dựa vào những thông tin này để quyết định component nào thích hợp nhất để xử lý nó.

### * code demo về intent Gửi và Nhận

* Activity gửi 
```
// Sử dụng Bundle cách 1.
Intent mIntent = new Intent(this, GreetingActivity.class);
Bundle extras = mIntent.getExtras();
extras.putString("firstName", "<firstName>");
extras.putString("látName", "<lastName>");
 
// Sử dụng Bundle cách 2.
Intent mIntent2 = new Intent(this, GreetingActivity.class);
Bundle mBundle = new Bundle();
mBundle.putString("firstName", "<firstName>");
mBundle.putString("látName", "<lastName>");
mIntent2.putExtras(mBundle);
 
// Cách 3:
// Sử dụng putExtra(), phương thức gọi tắt của Intent.
Intent mIntent3 = new Intent(this, GreetingActivity.class);
mIntent3.putExtra("firstName", "<firstName>");
mIntent3.putExtra("látName", "<lastName>");

// (Không cần phản hồi từ Activity được gọi)
this.startActivity(mIntent);
// Yêu cầu start Activity và sẽ có phản hồi từ Activity được gọi.
this.startActivityForResult(intent, MY_REQUEST_CODE);
```

* Activity Nhận
```
Intent intent = this.getIntent();
String firstName= intent.getStringExtra("firstName");
String lastName = intent.getStringExtra("lastName");
// Hoặc
Bundle extras = this.getIntent().getExtras();
String firstName1 = extras.getString("firstName");
String lastName2  = extras.getString("lastName");
```
Liên quan tới intent là Bunble và Intent Filter .

# 4. Intent Filter là gì ?
Activity, Service và BroadCast Receiver sử dụng Intent Filter để thông báo cho hệ thống biết các dạng Intent không xác định mà nó có thể xử lý. Nói cách khác,**Intent Filter là bộ lọc Intent, chỉ cho những Intent được phép đi qua nó**

## Why ?

Intent Filter mô tả khả năng của component định nghĩa nó. Khi hệ thống bắt được 1 Implicit Intent (chỉ chứa 1 số thông tin chung chung về action, data và category...), nó sẽ sử dụng những thông tin trong Intent này, kiểm tra đối chiếu với Intent Filter của các component các ứng dụng, sau đó quyết định khởi chạy ứng dụng nào thích hợp nhất để xử lý Intent bắt được. Nếu có 2 hay nhiều hơn ứng dụng thích hợp, người dùng sẽ được lựa chọn ứng dụng mình muốn. **Nói lại Intent Filter lọc và đối chiếu sau đó khởi chạy ứng dụng nào thích hợp nhất**

## How ?

```
<activity android:name=".ExampleActivity" android:label="@string/activity_name">
            <intent-filter>
                <action android:name="android.intent.action.SENDTO" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="sms" />
            </intent-filter>
</activity>
```
_andoid:scheme_ Từ khóa này cho biết protocol (giao thức) để xử lý dữ liệu trong URI. Nói 1 cách đơn giản thì nó là kiểu của dữ liệu. 1 số kiểu khác như http, https, fpt, content...

# 5. Bundle là gì ?
Hiểu nôm na thì Bundle giống như kiện hàng bưu điện gồm có hàng và nhãn mác ghi thông tin bên ngoài. gói dữ liệu lại và gắn nhãn 
cái này thực hiện thông qua các phương thức putxxx(key, data );
khi nhận thì ta gọi lại Bundle với phương thức getxxx(key);

## Why ?
là 1 thành phần không thể thiếu trong Intent Thông thường thì bundle dùng để chuyển dữ liệu qua lại giữa các activity. nó cũng có liên quan đến [Parcelable](https://github.com/trantronghienit/Parcelable-Serializable-trong-Java-Androi)

+ hiểu nô na là nó có thể nén 1 đối tượng cho intent vận chuyển và nó cũng là thứ giải nén

## How ?
 
* bên gửi bundle giống như đóng vai trò là mã hóa nén.
 
* bên nhận giống như đóng vai trò lấy ra và giải nén. `Bundle b = getIntent().getExtras();`

### Mối quan hệ của Intent và Bundle .

![bundle and intent in android](https://cloud.githubusercontent.com/assets/13708331/17776276/fc1246d2-6585-11e6-8d30-71e2e9990d9d.png)

 [Parcelable](https://github.com/trantronghienit/Parcelable-Serializable-trong-Java-Androi)




