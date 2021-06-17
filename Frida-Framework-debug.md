# 
+ Frida là một framework giúp bạn chèn được các đoạn mã vào một ứng dụng đang được cài trên thiết bị, giúp bạn có thể nắm được các luồng hoạt động của ứng dụng làm cho việc pentest trở nên dễ dàng hơn rất nhiều.

## Cách thức hoạt động
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/frida-working.jpg?raw=true)

## Cài đặt frida trên PC:
  + B1: cài đặt python
  + B2: cài đặt frida với lệnh: `python -m pip install Frida python -m pip install objection python -m pip install frida-tools`

## Cài đặt frida trên Android:
kiểm tra kiến trúc thiết bị để download frida-server
```adb shell getprop ro.product.cpu.abi``` kiểm tra kiến trúc thiết bị để download đúng phiên bản frida [https://github.com/frida/frida/releases](link)
### Cài trên thiết bị Non Root 
+ trên thiết bị không root thì chúng ta chỉ có cách inject `frida-gadget` vào ứng dụng sau đó khởi chạy ứng dụng và lúc này server-frida chỉ hoạt động độc lập trên ứng dụng cần debug.
+ flow:
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/injection-frida-gadget-apk.png)

### Cài trên thiết bị Android Root
+ download Frida Server -> [https://github.com/frida/frida/releases](link). Tìm kiếm đúng với từ frida-server theo kiến trúc của máy android download về PC
+ giải nén file download sửa lại tên `frida-server`
+ copy vào android `adb push frida-server /data/local/tmp`
+ cấp quyền: adb shell chmod 777 /data/local/tmp/frida-server
+ start server-frida: adb shell /data/local/tmp/frida-server &
+ check trên PC kiểm tra proccess running: frida-ps -U

### Một số cmd của frida
![](https://github.com/trantronghien/component_in_android/blob/master/frida_src/frida-example-cmd.jpg)