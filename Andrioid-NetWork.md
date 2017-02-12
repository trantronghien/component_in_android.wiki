# 1. Giao thức truyền thông HTTP
+ mô hình http  
 + GET và POST
![difference_between_get_and_post_method_http](https://cloud.githubusercontent.com/assets/13708331/20205466/b7cf4592-a80b-11e6-950e-9d6e36e83cbf.png)
Trong Android lập trình mạng gửi nhận dữ liệu . Về cơ bản có 2 API để làm việc với mạng:
+ **Apache HttpClient**:
  + Đây là một thư viện mã nguồn mở cung cấp bởi Apache.
+ **HttpURLConnection**:
   + Đây là một API chính thức của Android, nó bắt đầu được đưa vào từ phiên bản Android 2.3, trước đó Android sử dụng Apache HttpClient để làm việc với mạng.

### Apache HttpClient 
![http1-request-response](https://cloud.githubusercontent.com/assets/13708331/20205079/64dddbc6-a808-11e6-97fd-e9c8fdcdd229.png)
+ code demo
```
private String getXmlFromUrl(String urlString) {
        String xml = null;
        try {
            DefaultHttpClient httpClient = new DefaultHttpClient();
            HttpPost httpPost = new HttpPost(urlString);

            HttpResponse httpResponse = httpClient.execute(httpPost);
            // tạo 1 thực thể (Entity) để nhận Response về
            HttpEntity httpEntity = httpResponse.getEntity();
             // lấy toàn bộ dữ liệu trong http đổ vào 1 chuỗi String
            xml = EntityUtils.toString(httpEntity, HTTP.UTF_8);
            // set UTF-8 cho ra chữ unikey
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        } catch (ClientProtocolException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
        // return XML
        return xml;
    }
```
một số lỗi gặp phải
viện HttpClient không được support trong sdk 23

+ Nếu bạn dùng sdk 23 thì add thêm dòng này vào build.gradle:
  + cách 1: android { useLibrary 'org.apache.http.legacy' }
  + cách 2: tải  Apache jar files 4.5.zip file ở đây: [link down](https://hc.apache.org/downloads.cgi?Preferred=http%3A%2F%2Fapache.arvixe.com%2F)

======================================================================
### HttpURLConnection:
để khỏi phức tạp ta nên kiểm tra kết nối
```
private boolean checkInternetConnection() {
     ConnectivityManager connManager =
             (ConnectivityManager) this.getSystemService(Context.CONNECTIVITY_SERVICE);
     NetworkInfo networkInfo = connManager.getActiveNetworkInfo();
     if (networkInfo == null) {
         Toast.makeText(this, "No default network is currently active", Toast.LENGTH_LONG).show();
         return false;
     }
 
     if (!networkInfo.isConnected()) {
         Toast.makeText(this, "Network is not connected", Toast.LENGTH_LONG).show();
         return false;
     }
 
     if (!networkInfo.isAvailable()) {
         Toast.makeText(this, "Network not available", Toast.LENGTH_LONG).show();
         return false;
     }
     Toast.makeText(this, "Network OK", Toast.LENGTH_LONG).show();
     return true;
 }
```
Example: code class download hình

```
public class DownloadImageTask
       // AsyncTask<Params, Progress, Result>
       extends AsyncTask<String, Void, Bitmap> {
 
   private ImageView imageView;
 
   public DownloadImageTask(ImageView imageView)  {
       this.imageView= imageView;
   }
 
   @Override
   protected Bitmap doInBackground(String... params) {
       String imageUrl = params[0];
 
       InputStream in = null;
       try {
           URL url = new URL(imageUrl);
           HttpURLConnection httpConn = (HttpURLConnection) url.openConnection();
 
           httpConn.setAllowUserInteraction(false);
           httpConn.setInstanceFollowRedirects(true);
           httpConn.setRequestMethod("GET");
           httpConn.connect();
           int resCode = httpConn.getResponseCode();
 
           if (resCode == HttpURLConnection.HTTP_OK) {
               in = httpConn.getInputStream();
           } else {
               return null;
           }
 
           Bitmap bitmap = BitmapFactory.decodeStream(in);
           return bitmap;
       } catch (Exception e) {
           e.printStackTrace();
       } finally {
           IOUtils.closeQuietly(in);
       }
       return null;
   }
 
  
   // Khi nhiệm vụ hoàn thành, phương thức này sẽ được gọi.
   // Download thành công, update kết quả lên giao diện.
   @Override
   protected void onPostExecute(Bitmap result) {
       if(result  != null){
           this.imageView.setImageBitmap(result);
       } else{
           Log.e("MyMessage", "Failed to fetch data!");
       }
   }
}
```
===========================================================
## ngoài ra còn 1 số thư viện như 
[OkHttp 3](https://viblo.asia/ngo.duy.son/posts/l0rvmxmkGyqA) </br>

[Retrofit](https://viblo.asia/hungtdo/posts/AQrMJVojM40E)

# RTSP(Real Time Streaming Protocol)  
là giao thức mạng điều khiển quá trình streaming video hay streaming audio

## Nó Dùng Để Làm Gì ?
dùng để live stream video or audio từ client -> server 

## Cách thức hoạt động của nó thể nào 
+ b1: máy client sẻ gửi yêu cầu OPTIONS kèm với đường link trỏ tới file video cần xem tới máy server, để máy server chấp nhận đường link này.
+ b2: Sau khi máy client nhận được thông điệp đáp trả từ máy server sau yêu cầu DESCRIPTION thì máy client sẽ tiếp tục gửi tiếp yêu cầu SETUP tới máy server.
+ b3: Một yêu cầu SETUP sẽ chỉ ra cách mà một dòng dữ liệu ( single media stream ) bắt buộc phải được truyền đi như thế nào. Và yêu cầu SETUP bắt buộc phải được hoàn thành trước khi một yêu cầu PLAY được gửi từ máy client.
+ b4: Yêu cầu SETUP bao gồm một đường link tới file video cần streaming và một thông tin đặc tả cho phần giao vận. Đặc tả này bao gồm 2 cổng trong đó có một cổng cục bộ trên máy client dành cho việc nhận cac gói tin RTP (audio và video) và cổng còn lại dùng để nhận các gói tin RTCP ( meta information ).  Máy server sẽ đáp trả lại bằng các xác nhận các tham số đã được lựa chọn, và điền vào các phần còn thiếu ví dụ như máy server có thể chọn lại cổng của mình. Mỗi luồng dữ liệu sẽ được cấu hình cụ thể sau khi yêu cầu SETUP được hoàn tất trước khi máy client gửi yêu cầu PLAY.</br>
Sau khi hoàn tất yêu cầu SETUP, cấu hình được các luồng dữ liệu để chuẩn bị streaming, máy client sẽ gửi yêu cầu PLAY để thực hiện truyền các frame dữ liệu thật sự từ máy server tới máy client , và các frame dữ liệu này sẽ được lưu trong một bộ đệm của máy client, các frame này sẽ được giải mã ( decode ), rồi được hiển thị bởi trình chơi file video và âm thanh ( VLC). Yêu cầu PLAY bao gồm một đường dẫn trỏ tới file video cần phát giống như các yêu cầu trước đó. Đường link này có thể là đường tổng hợp ( để phát các luồng dữ liệu) hoặc là môt đường link đơn lẻ ( chỉ phát một luồng dữ liệu duy nhất ). Trong yêu cầu PLAY, máy client cũng sẽ chỉ ra một dải ( range) chỉ rõ một cách cụ thể số hiệu frame bắt đầu được gửi và số hiệu frame kết thúc, Nếu như không chỉ rõ tham số này, thì toàn bộ các frame sẽ được gửi tới máy client. Và nếu như luồng dữ liệu có bị tạm dừng ( pause) thì luồng dữ liệu này cũng sẽ được phục hồi ở frame mà nó tạm dừng truyền.</br>
Trong quá trình streaming video, nếu như người dùng muốn tạm dừng quá trình streaming thì sẽ gửi yêu cầu PAUSE tới máy server, yêu cầu này sẽ làm tạm dừng một hay nhiều luồng dữ liệu đang truyền các frame về máy client. Máy server sẽ tạm dừng gửi các frame dữ liệu tới máy client.</br>
Trong quá trình streaming video, nếu như người dùng muốn dừng hẳn quá trình streaming thì sẽ gửi yêu cầu TEARDOWN để dừng truyền và kết thúc một phiên giao dịch của giao thức RTSP. Máy server sẽ đáp trả lại thông điệp xác nhận cho yêu cầu TEARDOWN và sẽ dừng gửi các frame tới máy client. 

