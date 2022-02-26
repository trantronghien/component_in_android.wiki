# Đối với các thiết bị root

## Dùng SSLUnpinning để bypass ssl
### Yêu cầu:
+ thiết bị android rooded
+ XposedInstaller --> [download](https://forum.xda-developers.com/attachments/xposedinstaller_3-1-5-apk.4393082/)
+ Ứng dụng quản lý quyền Root ví dụ như **magisk manager**, Superuser
+ Trình bắt gói tín qua proxy:  **Burn suide**

### Các bước thực hiện
#### Config proxy qua ứng dụng Burn suide:
+ chọn proxy -> options --> bấm add -> điền port bypasss (8889) tùy --> chọn ip máy pc lắng nghe
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/proxy.png)

#### Export Chứng chỉ chứng thực:
+ **Burn suide** bấm import / export CA certificate
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/export_ssl.png)

#### Cài đặt SSLUnpinning Modude
+ vào ứng dụng XposedInstaller --> download -> tìm kiếm -> SSLUnpinning và bấm cài đặt
![](https://raw.githubusercontent.com/trantronghien/component_in_android/master/bypass_ssl/download_SSLU.png)

#### Cài đặt proxy trên android
+ vào setting wifi -> Modifi network -> điền proxy hostname là ip máy proxy lắng nghe (chọn ở Burn suide) -> proxy port (port điền ở Burn suide) -> save
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/install_ssl.png)

#### Cài đặt Chứng chỉ đã export từ Burn suide vào android
+ install from SD card -> chọn chứng chỉ đã được export từ burp suite và cài đặt vào
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/install_certificate.png)
+ kiểm tra CA certificate đã được cài đặt
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/check_installed_certificate.png)

#### Chọn ứng dụng muốn debug
+ Vào XposedInstaller -> module -> chọn SSLUnpinning Modude -> ở đây chọn ứng dụng cần debug
![](https://github.com/trantronghien/component_in_android/raw/master/bypass_ssl/select_app_debug.png)

## Dùng Httpcanary
+ vì là bản APK nền cài đặt trực tiếp trên máy, đối với máy root chỉ cấp quyền cho ứng dụng sẽ bypass ssl bất kỳ ứng dụng nào nhé. link cài đăt [link](https://apkpure.com/vn/httpcanary-%E2%80%94-http-sniffer-capture-analysis/com.guoshi.httpcanary)

# Đối với các thiết bị không root

## Các bước thực hiện

### Reversing app

### Điều chỉnh debug cho file APK

### Build file apk đã điều chỉnh

### Cài đặt proxy và burn chứng chỉ charles

### charles lắng nghe gói tin

