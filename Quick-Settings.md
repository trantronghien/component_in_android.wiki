
## Quick Settings
+ các phiên bản Android N trở đi sẽ chúng ta có thể icon setting trên thanh thông báo để setting hoặc xử lý gì đó gì click icon trên thanh icon Notification.
+ example: 
![](https://github.com/trantronghien/component_in_android/blob/master/resource/add-your-own-quick-settings-tiles-android-nougat.w1456.jpg?raw=true)

## Cài đặt thế nào 
+ khai báo trong AndroidManifest.xml
```<service
    android:name=".QuickSettingsService"
    android:icon="@drawable/ic_android_black_24dp"
    android:label="@string/tile_label"
    android:permission="android.permission.BIND_QUICK_SETTINGS_TILE">
    <intent-filter>
        <action 
            android:name="android.service.quicksettings.action.QS_TILE" />
    </intent-filter>
</service>```

*  Ở class `QuickSettingsService` sẽ extend `TileService`