# Decode 
### Flow Reverse
```
Decode và chỉnh sửa --> rebuild file apk --> Sign and verify app by keystore ---> zipalign --> install android device
```


### Tool sử dụng:
+ apktool 

### Decode
+ apktool Decode:  `apktool d <app_name>.apk -o <folder_name_output>`
+ với lệnh này code java, kotlin trong apk sẽ được dịch thành những file `.smali` và chúng ta sửa code `.smali` build thành file file apk

### Rebuild
+ apktool Rebuild: `apktool b -o <app_name_rebuild>.apk <folder_decode>`

### Sign file apk
+ Tạo keystore nếu chưa có
    `keytool -genkey -v -keystore <keystore_name>.keystore -alias <key_alias_name> -keyalg RSA -keysize 2048 -validity 10000`

+ Sign file apk
   `jarsigner -sigalg SHA1withRSA -digestalg SHA1 -keystore <keystore_name>.keystore -storepass <pass_keystore> <app_name>.apk <key_alias_name>`
 
+ verify  `jarsigner -verify <app_name>.apk`

+ zipalign:   Đường dẫn mặc định chứa zipalign:  `C:\Users\{user_name}\AppData\Local\Android\Sdk\build-tools\30.0.2>`
  + cmd:  `zipalign 4 <app_name>.apk <app_name_final>.apk`

# Sử dụng tool ApkStudio để Reverse apk
+ Download [link](https://github.com/vaibhavpandeyvpz/apkstudio/releases)
+ Cài đặt pluggin
![](https://github.com/trantronghien/component_in_android/blob/master/reverse_apk/apkstudio-install-pluggin.png)
+ decode
![](https://github.com/trantronghien/component_in_android/blob/master/reverse_apk/apkstudio-decode.png)
+ rebuild
![](https://github.com/trantronghien/component_in_android/blob/master/reverse_apk/apkstudio-rebuild.png)
+ sign the app
![](https://github.com/trantronghien/component_in_android/blob/master/reverse_apk/apkstudio-sign.png)

# tool APKRepatcher hỗ trợ Reverse view và edit java code