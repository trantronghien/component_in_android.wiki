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
