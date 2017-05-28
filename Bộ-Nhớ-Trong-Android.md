# Có 3 vùng nhớ để lưu trữ file dữ liệu trong android
## 1. Internal Storage

## 2. External Storage

## 3. Saving Cache Files
Cơ Chế Lưu Cache trong android Android Sử dụng hai loại cơ chế
### LRU Cache(sử dụng trong  memory của ứng dụng và Store)
 #### Cache internal:
```
```

 #### Cache External:
```
```
### LruCache(một đối tượng được android hỗ trợ để lưu cache thường được lưu cache image)
    ``` 
   int cacheSize = 4 * 1024 * 1024; // 4MiB
   LruCache<String, Bitmap> bitmapCache = new LruCache<String, Bitmap>(cacheSize) {
       protected int sizeOf(String key, Bitmap value) {
           return value.getByteCount();
       }
   }

// đồng bộ luồng nếu cache rỗng thì lưu data vào
 synchronized (cache) {
     if (cache.get(key) == null) {
         cache.put(key, value);
     }
   }
   ```
Cơ chế làm việc của LruCache theo cấu trúc Hàng đợi,LruCache lưu các đối tượng theo dạng Key – Value, nên thật dễ ràng để lấy ra đối tượng đã được cache . dung lượng cache đã đầy rồi thì lúc đó đối tượng ở cuối hàng đợi sẽ được giải phóng, android có thể coi nó như vùng nhớ rác và có thể bị loại bỏ 

+ Disk Cache(sử dụng bộ nhớ trong sdcard)
  + Disk Cache code được lấy từ hệ thống android ,giới hạn vùng nhớ này sẽ phụ thuộc và dung lương của sdcard , khi thêm dữ liệu vượt quá thì dữ liệu cũ sẽ được xóa và data mới sẽ được ghi vào . ex: Facebook Android uses Disk Cache . đối loại cache này người dùng có thể xóa bằng cách vào Settings>Manage Applications>App Name.

[cache cho ảnh](https://viblo.asia/jollyjoker992/posts/DZrGNYyzvVB)