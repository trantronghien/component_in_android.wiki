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

# Cài đặt System CA Certificate trên Android Emulator
+ Hướng dẫn cho mitmproxy, sau khi cài mitmproxy mở cmd 
### Yêu cầu:
+ file chứng chỉ cần cài đặt `.cer` `đã được đổi tên theo mã băm` -> [doc-mitmproxy](https://docs.mitmproxy.org/stable/howto-install-system-trusted-ca-android/#2-rename-certificate)
  + Trick để tạo ra file hash.0 cho android:
```
B1: khi cài proxy vào trang mitm.it --> cài đặt chứng chỉ người dùng CA user cho thiết bị lúc này hệ thống sẽ gen ra file <hash>.0 ở đường dẫn /data/misc/user/0/cacerts-added
Từ bước dưới trở đi chúng ta đã có file hash.0 như yêu cầu
B2: move /data/misc/user/0/cacerts-added/<hash>.0 vào /system/etc/security/cacerts/ lệnh mv hash.0 /system/etc/security/cacerts/
B3: cấp quyền như hướng dẫn bên dưới

====== CÁCH 2 =====
b1: openssl x509 -inform PEM -subject_hash_old -in mitmproxy-ca-cert.cer sau khi sử dụng lệnh sẽ thấy mã hash trên cùng gồm 8 chữ số
b2: đổi tên file: mitmproxy-ca-cert.cer -> c8750f0d.0
```

+ cài đặt biến môi trường android `adb `và có `platform-tools`
+ tạo emulator **không có chplay** nếu không sẽ không root được
Chú ý:
+ Đường dẫn adb:
 > + linux: `/home/<your_user_name>/Android/Sdk/platform-tools/adb`
 > + windows: `%localappdata%/Android/Sdk/platform-tools/adb`
+ Đường dẫn emulator:
 > + linux:` /home/<your_user_name>/Android/Sdk/platform-tools/emulator` 
 > + windows: `%localappdata%/Android/Sdk/platform-tools/emulator `
### Thực hiện: mục đích copy file chứng chỉ vào `/system/etc/security/cacerts/`

+ List your AVDs:` emulator -list-avds` (If this yields an empty list, create a new AVD in the Android Studio AVD Manager)
+ Start the desired AVD: `emulator -avd <avd_name_here> -writable-system` (add `-show-kernel` flag for kernel logs)
+ restart adb as root: `adb root`
+ disable secure boot verification (đối với sdk >= 29): `adb shell avbctl disable-verification`
perform remount of partitions as read-write: `adb remount`. (If adb tells you that you need to reboot, reboot again `adb reboot` and run `adb remount` again.)
+ push your renamed certificate from step 2: `adb push <path_to_certificate> /system/etc/security/cacerts`
+ set certificate permissions: `adb shell chmod 664 /system/etc/security/cacerts/<name_of_pushed_certificate>`
+ reboot device: `adb reboot`
+ **Lưu ý**: khi gặp lỗi `Read-only file system` thì sử dụng lệnh `adb root` sau đó là `adb remount` 