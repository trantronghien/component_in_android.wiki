# Frida Framework
+ Frida là một framework giúp bạn thực thi (hooking) đoạn mã vào một ứng dụng đang được cài trên thiết bị, giúp bạn có thể nắm được các luồng hoạt động của ứng dụng làm cho việc pentest trở nên dễ dàng hơn rất nhiều.

# Cách thức hoạt động
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/frida-working.jpg?raw=true)

# Cài đặt frida trên PC:
  + B1: cài đặt python
  + B2: cài đặt frida với lệnh: `pip install Frida`, `pip install objection`, `pip install frida-tools`

# Cài đặt frida trên Android:
+ kiểm tra kiến trúc thiết bị để download frida-server  [link download](https://github.com/frida/frida/releases)
  + cách kiểm tra kiến trúc cpu trên thiết bị để download đúng phiên bản frida. `adb shell getprop ro.product.cpu.abi`

## Cài trên thiết bị Non Root 
+ trên thiết bị không root thì chúng ta chỉ có cách inject `frida-gadget` vào ứng dụng cần debug sau đó khởi chạy ứng dụng và lúc này server-frida chỉ khởi chạy và hoạt động độc lập trên ứng dụng cần debug.

### **Flow thực hiện**:
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/injection-frida-gadget-apk.png)

### **Các bước thực hiện**:
 - Download: Tìm kiếm đúng với từ **frida-gadget** theo kiến trúc của máy android và giải nén và rename `libfrida-gadget.so`
 - Decode [tham khảo](https://github.com/trantronghien/component_in_android/wiki/Reverse-%E1%BB%A9ng-d%E1%BB%A5ng-android)
 - inject vào file apk copy vào folder <folder_decode>/lib/<kiến trúc của máy>/libfrida-gadget.so sau đó load file `libfrida-gadget.so` bằng cách sửa file `.smali` chúng ta phải xác định rằng activity nào được chạy đầu tiên ví ở đây là LoginActivity
 ```
.method constructor <init>(Lcom/some/packet/activity/LoginActivity;)V
    .locals 0
    ....

    # Thêm 2 dòng này ở đây
    const-string v0, "frida-gadget"
    invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V

    return-void
.end method
 ```
+ Rebuild APK: [tham khảo](https://github.com/trantronghien/component_in_android/wiki/Reverse-%E1%BB%A9ng-d%E1%BB%A5ng-android)
+ Cài đặt ứng dụng đã Rebuild khởi chạy 
+ Thử nghiệm với một số lênh ở Frida Client (PC)
```
frida-ls-devices   --> check frida-server đã start chưa và kiểm tra devices kết nối 
frida-trace -i "open" -U -f <package_name_app_start_frida>  --> tracking open 
frida -U -f <package_name_app_start_frida>   ---> Với thông số -U là kết nối USB
```
## Cài trên thiết bị Android Root
+ download Frida Server -> [https://github.com/frida/frida/releases](link). Tìm kiếm đúng với từ **frida-server** theo kiến trúc của máy android download về PC
+ giải nén file download sửa lại tên `frida-server`
+ copy vào android `adb push frida-server /data/local/tmp`
+ cấp quyền: `adb shell chmod 777 /data/local/tmp/frida-server`
+ start server-frida: `adb shell -> su -> /data/local/tmp/frida-server &`
+ check trên PC kiểm tra proccess running: `frida-ps -U`
+ kiểm tra frida-server đã được start trên android chưa `netstat -tunlp`
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/net-frida.png)
__
+ Tắt **frida-server**: `adb shell su ->  kill -9 {PID}`

## Một số lỗi có thể gặp phải
### Unable to load SELinux policy from the kernel: Failed to open file
+ SELinux bị vô hiệu hóa hoặc không thể truy cập trên thiết bị
+ khắc phục: tắt SELinux để có thể thực thi các lệnh
```
adb shell getenforce --> kt nếu là Enforcing là đang được kích hoạt, Permissive là bị tắt
adb shell su setenforce 0 --> disable SELinux
```

+ lỗi dừng "Waiting For Debugger" khắc phục: `adb shell am clear-debug-app`

# hooking frida code từ client (PC)
+ inject debug code vào frida-server tôi sử dụng 1 file python loader tạo 1 file `loader.py` -> load và exec file `script.js`
```
import frida, sys
import os

def on_message(message, data):
    if message['type'] == 'send':
        print("[*] {0}".format(message['payload']))
    else:
        print(message)
scriptFile = "script.js"  # file name scrip hooking
if os.path.isfile(scriptFile) != True:
    print('=== File scrip not exists === ') 

jscode = open(scriptFile).read()

# process package name attach and connect by usb
device = frida.get_usb_device()
process = device.attach('rad.fpt.opennet')  
script = process.create_script(jscode)
script.on('message', on_message)
print('[*] Running CTF')
script.load()
sys.stdin.read()
``` 

+ và một file javascript (nội dụng script dưới là toast lên 1 đoạn text `This is works!`)
```
Java.perform(function () { 
    var context = Java.use('android.app.ActivityThread').currentApplication().getApplicationContext();

    Java.scheduleOnMainThread(function() {
            var toast = Java.use("android.widget.Toast");
            toast.makeText(Java.use("android.app.ActivityThread").currentApplication().getApplicationContext(), Java.use("java.lang.String").$new("This is works!"), 1).show();
    });
});
```

+ sau đó run python loader bằng cmd `python loader.py`

+ **Hoặc hooking trực tiếp file javacript** như ví dụ ở đây:

![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/frida-example-cmd.jpg?raw=true)

# Một số toolkit trong frida
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/frida-toolkit.jpg)