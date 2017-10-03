## Tại sao khái niệm Multidex ra đời?
+  chúng ta đã biết trong 1 file android chứa một bytecode thực thi có dạng Dalvik executable (dex). Tính kỹ thuật của file dex là nó giới hạn tối đa 65536 phương thức mà có thể được tham chiếu trong một file dex bao gồm các phương thức của Android framework, của thư viện bên thứ 3, và của mã nguồn chương trình, khi chúng ta vượt qua giới hạn này thì sẽ nhận được 1 output thông báo:
```
trouble writing output:
Too many field references: 131000; max is 65536.
You may try using --multi-dex option.
```
hoặc với phiên bản cũ hơn
```
Conversion to Dalvik format failed:
Unable to execute dex: method ID not in [0, 0xffff]: 65536
```

## Để Khắc phục vấn đề trên:
+ người ta nghĩ ra 1 hướng đi khắc phục là 1 file apk chứa nhiều file dex được chia ra của 1 project ==> khái niệm Multidex ra đời.
### Cấu hình multidex.
+ ___Đối với phiên bản từ 5.0(sdk 21) trở về trước.___
```
android {
    defaultConfig {
        ...
        minSdkVersion 21 
        targetSdkVersion 26
         // config here
        multiDexEnabled true
    }
    ...
}
// config here
dependencies {
  compile 'com.android.support:multidex:1.0.1'
}
```
+ ___Đối với phiên bản từ 5.0(sdk 21) trở về sau.(higher)___
```
Đối với phiên bản từ 5.0 thì đã được hỗ trợ ART nên chỉ cần config Enabled multiDex là ok.
android {
    defaultConfig {
        ...
        minSdkVersion 21 
        targetSdkVersion 26
        // config here
        multiDexEnabled true
    }
    ...
}
```