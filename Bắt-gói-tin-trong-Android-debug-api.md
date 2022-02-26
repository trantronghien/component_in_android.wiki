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

## Dùng frida framework

***

# Đối với các thiết bị không root

## Reversing app
### decompile app [hướng dẫn](https://github.com/trantronghien85/component_in_android/wiki/Reversing-%E1%BB%A9ng-d%E1%BB%A5ng-android)

### Điều chỉnh debug network cho file APK
+ file `manifest`
```
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <application android:networkSecurityConfig="@xml/network_security_config"
                    ... >
        ...
    </application>
</manifest>
```
+ file `network_security_config`

```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />
        </trust-anchors>
    </base-config>
</network-security-config>
```


### Build file apk đã điều chỉnh [hướng dẫn](https://github.com/trantronghien85/component_in_android/wiki/Reversing-%E1%BB%A9ng-d%E1%BB%A5ng-android)

### Cài đặt proxy và burn chứng chỉ của các phần mềm proxy để bắt gói tin ví dụ như (charles, mitmproxy)
+ cài đặt proxy trên android [link](https://github.com/trantronghien85/component_in_android/wiki/B%E1%BA%AFt-g%C3%B3i-tin-trong-Android-debug-api/_edit#c%C3%A0i-%C4%91%E1%BA%B7t-proxy-tr%C3%AAn-android)
+ download và cài đặt chứng chỉ của từng phần mềm proxy sử dụng để bắt gói tin ví dụ sau khi cài đặt proxy thì vào link tương ứng dưới đây để download và cài đặt proxy:
  + charles: http://chls.pro/ssl
  + mitmproxy : http://mitm.it/
### mở phần mềm proxy lắng nghe gói tin

