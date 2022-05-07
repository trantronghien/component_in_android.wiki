# Coroutine là gì?
+ giống như light-weight thread
+ không **phải là thread** và **chạy được ở bất kỳ thread** nào
+ Có thể chạy **nhiều coroutine trong 1 thread**.

![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/what-is-Coroutine.jpg)

# Coroutines Context
+ một context gồm: **job, Dispatcher, CoroutineExceptionHandler, CoroutineName, NonCancellable**
+ mỗi Coroutines đều **có 1 Coroutines Context tương ứng** và

![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/Coroutines-Context.png)
### Job
+ nắm giữ thông tin về lifecycle của coroutine <br>
+ lifecycle coroutine: <br>
![](https://raw.githubusercontent.com/trantronghien85/component_in_android/master/Coroutine/Coroutines-Lifecycle.png)
+ một số hàm của job:
  - **cancel()**: hủy tiến trình hiện tại
  - **join()**:  Khi gọi hàm join() này thì tiến trình phải đợi coroutine này chạy xong task của mình rồi mới chạy tiếp, rất hữu ích khi cần chạy đồng bộ với các task coroutine ở các thread khác nhau 

+ Có những loại job nào
  - **SupervisorJob** : coroutine con **xảy ra Exception** thì các coroutine khác **vẫn tiếp tục chạy **
  - **Job** : coroutine con **xảy ra Exception** thì các coroutine con khác **bị stop**

### Dispatcher
+ Quyết định thread nào mà coroutine sẽ chạy trên đó.
  -  **Dispatchers.Main**: chạy trên main UI thread
  -  **Dispatchers.Unconfined**:  bắt đầu một coroutine trong thread được gọi, nhưng sẽ phụ thuộc thread ở suspend fun tiếp theo
  -  **Dispatchers.IO**: chạy trên background thread của thread pool. Thường được dùng khi Read, write files, Database, Networking
  -  **Dispatchers.Default**: chạy trên background thread của thread pool. Thường được dùng khi sorting a list, parse Json, DiffUtils
  -  **newSingleThreadContext("name_thread")**: chạy trên một thread do mình đặt tên
  -  **newFixedThreadPoolContext(3, "name_thread")**: sử dụng 3 threads trong shared background thread pool

### CoroutineExceptionHandler (xử lý lỗi trong Coroutine)

### Một số coroutine builder extention funtion của CoroutineScope
+ **launch { }**: trả về 1 job
+ **async { }**: trả về Deferred

### Một số coroutine builder hữu ích
> #### withContext{}
 + sử dụng khi muốn chuyển sang context với thread khác như sau
```
GlobalScope.launch(Dispatchers.IO) {
    // do background task
    withContext(Dispatchers.Main) {
	// update UI
   }
}
```

> #### supervisorScope {} 
 + khi không sử dụng SupervisorJob() nhưng muốn các coroutine thực hiện theo cơ chế job này có thể đọc thêm SupervisorJob() 
> #### runBlocking{} 
 + trong trường hợp bạn muốn coroutine chạy blocking thread (chạy tuần tự) thì dùng nó là phù hợp
> #### launch{} 
 + Tạo ra coroutine scopce block

### CoroutineName
 + dùng đặt tên cho một Coroutine

### NonCancellable
+ không thể cancel kể cả khi đã gọi method cancel coroutine

### Tổng hợp
![](https://github.com/trantronghien85/component_in_android/raw/master/Coroutine/Coroutines-Branch.png)
