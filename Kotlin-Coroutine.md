# Coroutine là gì?
+ giống như light-weight thread
+ không **phải là thread** và **chạy được ở bất kỳ thread** nào
+ Có thể chạy **nhiều coroutine trong 1 thread**.

![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/what-is-Coroutine.jpg)

# Coroutines Context
+ một context gồm: **job, Dispatcher, CoroutineExceptionHandler ,CoroutineName, NonCancellable**
+ mỗi Coroutines đều **có 1 Coroutines Context tương ứng** và

![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/Coroutines-Context.png)
### Job
+ nắm giữ thông tin về lifecycle của coroutine <br>
+ lifecycle coroutine: <br>
![](https://raw.githubusercontent.com/trantronghien85/component_in_android/master/Coroutine/Coroutines-Lifecycle.png)

+ Có những loại job nào

### Dispatcher
+ Quyết định thread nào mà coroutine sẽ chạy trên đó.
  -  **Dispatchers.Main**: chạy trên main UI thread
  -  **Dispatchers.Unconfined**:  bắt đầu một coroutine trong thread được gọi, nhưng sẽ phụ thuộc thread ở suspend fun tiếp theo
  - **Dispatchers.IO**: chạy trên background thread của thread pool. Thường được dùng khi Read, write files, Database, Networking
  - **Dispatchers.Default**: chạy trên background thread của thread pool. Thường được dùng khi sorting a list, parse Json, DiffUtils
 -  **newSingleThreadContext("name_thread")**: chạy trên một thread do mình đặt tên
 - **newFixedThreadPoolContext(3, "name_thread")**: sử dụng 3 threads trong shared background thread pool

### Một số extention

### Tổng hợp
![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/Coroutines-Branch.png)
