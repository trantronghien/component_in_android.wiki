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

