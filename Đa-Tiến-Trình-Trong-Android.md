# Menu 
 1. [AsyncTask](https://github.com/trantronghien/component_in_android/wiki/%C4%90a-Ti%E1%BA%BFn-Tr%C3%ACnh-Trong-Android#1-asynctask-)
 1. [Thread và Handle](https://github.com/trantronghien/component_in_android/wiki/%C4%90a-Ti%E1%BA%BFn-Tr%C3%ACnh-Trong-Android#1-asynctask-)

# Một số So Sánh Liên Quan Đến Thread

<table>
<thead>
<tr><th>Tiêu chí so sánh</th><th>Thread</th><th>Handler</th><th>Asyntask</th><th>Service</th><th>IntentService</th></tr>
</thead>
<tbody>
<tr><td>Mục đích</td><td>- Sử lý task lâu,chậm  + xử lý multtask</td><td>- Là thành phần giao tiếp giữa UI và backgroud thread</td><td>- Sinh ra với sứ mệnh thay thế cho Thread và Handler với các task nhỏ</td><td>Không cần UI  - Không nên thực hiện các task lớn mà nên thực hiện các task nhỏ nhưng thời gian thực hiện lâu</td><td>Xử lý long task mà không cần giao tiếp UI  - Nếu cần giao tiếp thì sử dụng thông qua Handler hoặc Broadcast Intent</td></tr>
<tr><td>Được gọi từ</td><td>Bất kỳ Thread nào</td><td>Mainthread</td><td>MainThread</td><td>Bất kỳ Thread nào</td><td>MainThread ( Intent được nhận trên mainthread  sau đó sẽ được thực hiện trên worder Thread)</td></tr>
<tr><td>Chạy trên</td><td>thread riêng</td><td>MainThread</td><td>WorkerThread ,có thể giao tiếp với UI qua các methods</td><td>Mainthread</td><td>thread riêng</td></tr>
<tr><td>Hàm gọi</td><td>Start()</td><td>thông qua Message</td><td>execute()</td><td>onStartService</td><td>Intent</td></tr>
<tr><td>Khả năng can thiệp, khó khăn gặp phải</td><td>Phải quản lý Thread, Code lằng nhằng,khó hiểu</td><td></td><td>Một instance chỉ được thực thi một lần , nên gọi và thực thi ở mainthread</td><td>có thể block UI</td><td>Không thể chạy song song, nếu nhiều Intent sẽ được đưa lên hàng đợi của Thread</td></tr>
</tbody>
</table>


# 1. AsyncTask ?
Trong AsyncTask<Params, Progress, Result>  có 3 đối số là các Generic Type
* lưu ý : Những đối số nào không sử dụng trong quá trình thực thi tiến trình thì ta thay bằng Void.
 * Params được truyền vào hàm doInBackground()
 * Progress : được truyền vào hàm onProgressUpdate().
 * Result: Là biến dùng để lưu trữ kết quả trả về sau khi tiến trình thực hiện xong thường được truyền vào hàm onPostExecute()

* Một Số hàm trong AsyncTask
 * onPreExecute() : Hàm này sẽ chạy đầu tiên khi AsyncTask này được gọi.
 * doInBackground() : Hàm được được hiện tiếp sau hàm onPreExecute(), thực hiện các tác vụ dưới nền gọi chạy ngầm ,Tuyệt đối k vẽ giao diện trong hàm này , có thể gọi hàm onProgressUpdate() bằng phương thức publishProgress(). 
 * onProgressUpdate() : Hàm thực hiện update giao diện khi có dữ liệu từ hàm doInBackground gửi xuống
 * onPostExecute() : Hàm này được thực hiện khi tiến trình kết thúc.
 * onCancelled() : được gọi khi đối tượng của asynctask này gọi phương thức cancel(true)
* ***Một Số Phương Thức public*** 
 * cancel(boolean): gọi hàm onCancelled()
 * isCancelled() : Trả về true nếu task này đã bị hủy bỏ trước khi nó hoàn thành như bình thường.
 * getStatus() : Trả về trạng thái hiện tại của task này
 * execute() : thực thi task với các thông số của task nhận vào 1 Runnable  void execute (Runnable runnable)
 * publishProgress() : gọi hàm onProgressUpdate() để cập nhật giao diện.
 * get()  : hàm này sẽ lấy dữ liệu sau khi tiến trình làm việc xong , nói nôm na là lấy kết quả từ hàm onPostExecute()

* Gọi execute() trong Fragment thì lưu ý gọi trong hàm onCreate() của fragment
```
...
...onCreate()
mTask = new MyAsyncTask();
mTask.execute();
...
...onCreateView()
myInfo = mTask.get();
super.onCreateView()

```

* Trong trường hợp muốn lấy dữ liệu Gián tiếp từ 1 tiến trình ta nên dùng interface callback để lấy dữ liệu
 * ví dụ:
```
AsyncResponse.class
public interface AsyncResponse {
    void processFinish(String output);
}
=================================================
DownloadJson.class
public class DownloadJson extends AsyncTask<String, Void, String> 
....
public AsyncResponse delegate;   
....
protected void onPostExecute(String json_result) {
     delegate.processFinish(json_result);        
 }
==================================================
MyFragments.class
public class MyFragments extends Fragment implements AsyncResponse
...
// contructor hoăc onCreate nếu là fragment
  downloadJson.delegate = this;
...       
// Overrite hàm này để lấy dữ liệu từ tham số 
 @Override
    public void processFinish(String output) {
        dataJson = output;   // lúc này đã có dữ liệu gián tiếp từ thead
    }
...
```
### [Code Demo](https://github.com/trantronghien/component_in_android/blob/master/ExampleAsynTask/AsyncTaskExample.java)


### mô phỏng 
![asytask](https://cloud.githubusercontent.com/assets/13708331/20203680/f93c008e-a7fb-11e6-99d9-4c0989a2d0fd.png)

============================================================================================

# 2. Handler  và Thread ?

## Thread ?
+ Cũng giống như trong các hệ điều hành khác, trong Android mỗi thread là một đơn vị thực thi song song

## Handler ?
+ Handler là 1 đối tượng **gắn với 1 instance message queue** của 1 thread nào đấy. Các thread implement message queue (Looper) của android thì nó sẽ là 1 vòng lặp vô hạn, get từng message và xử lí tương ứng. (Handler giống như người đưa thư trung gia giữa Thread này với Thread kia)

## Một Số lưu ý:
+ Khi một **tiến trình** được tạo cho một ứng dụng, **main thread** hay còn gọi là UI thread của tiến trình được dành **riêng** để chạy một **message** queue. Vì vậy ta có sẵn message queue này rồi. Nên khi ta post 1 runnable, send 1 message thì có nghĩa ta đã gắn 1 message vào queue của main thread. Khi main thread gặp message này thì sẽ xử lí tương ứng thôi khác với Thread do bạn định nghĩa.
+ Còn bạn muốn thread của bạn dùng được handler này giống như Main thread thì phải new Handler() ở giữa cặp câu lệnh.
```
run(){
    Looper.prepared();
    handler = new Handler();
    Looper.loop();
}
```
+ Còn khi này bạn chỉ cần sử dụng instance handler bằng các method như _handler.post(); handler.sendMesssage()_ thì nó sẽ chạy trên thread bạn tự định nghĩa chứ k phải main thread nữa
### Tại sao phải sử dụng Handle.
+ xếp lịch cho các message và runnable cần được thực thi vào thời điểm nào đó trong tương lai.
+ xếp hàng một action cần thực hiện tại một thread khác.

```
 Runnable runnable = new Runnable() {
            @Override
            public void run() {
                for (int i = 0; i <= 10; i++) {
                    final int value = i;
                     doFakeWork();
                    progress.post(new Runnable() {
                        @Override
                        public void run() {
                            text.setText("Updating");
                            progress.setProgress(value);
                        }
                    });
                }
            }
        };
        new Thread(runnable).start();
```
+ 1 thread nhờ Handler gửi qua thread kia nhận và ngược lại , 1 thread gửi và 1 thread nhận 

![handle](https://cloud.githubusercontent.com/assets/13708331/26630828/a23c7694-4632-11e7-8764-7f5d50d75ad8.png)
