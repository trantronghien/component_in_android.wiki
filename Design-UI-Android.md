# Mục Lục
 + 1 . [lib Gui](https://github.com/trantronghien/component_in_android/wiki/Design-UI-Android#lib-gui-) </br>
 + 2 . [Full-Screen Mode](https://github.com/trantronghien/component_in_android/wiki/Android-IU#1-full-screen-mode) </br>
 + 3 . [ActionBar](https://github.com/trantronghien/component_in_android/wiki/Android-IU#2-custom-actionbar)

======================================================================================================
# 1. Full-Screen Mode

![Full-Screen Mode](https://cloud.githubusercontent.com/assets/13708331/20296576/487bbb86-ab3e-11e6-9047-a6a20ed7eeae.png)

styles : default là mode 4 Sticky flag
```
 <!--làm trong suốt nofication bar và navigation bar-->
    <style name="Theme.HomeScreen" parent="android:Theme.Holo.NoActionBar.TranslucentDecor" tools:targetApi="kitkat">
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:windowNoTitle">true</item>
    </style>
```

### 1. Non-immersive mode:
### 2. Reminder bubble:
```
code :
   public void toggleHideyBar() {

        // The UI options currently enabled are represented by a bitfield.
        // getSystemUiVisibility() gives us that bitfield.
        int uiOptions = this.getWindow().getDecorView().getSystemUiVisibility();
        int newUiOptions = uiOptions;
        boolean isImmersiveModeEnabled =
                ((uiOptions | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY) == uiOptions);

        if (isImmersiveModeEnabled) {
            Toast.makeText(this, "Turning immersive mode mode off", Toast.LENGTH_SHORT).show();
        } else {
            Toast.makeText(this, "Turning immersive mode mode on", Toast.LENGTH_SHORT).show();
        }

        // Navigation bar hiding:  Backwards compatible to ICS.
        if (Build.VERSION.SDK_INT >= 14) {
            newUiOptions ^= View.SYSTEM_UI_FLAG_HIDE_NAVIGATION;
        }

        // Status bar hiding: Backwards compatible to Jellybean
        if (Build.VERSION.SDK_INT >= 16) {
            newUiOptions ^= View.SYSTEM_UI_FLAG_FULLSCREEN;
        }

        if (Build.VERSION.SDK_INT >= 18) {
            newUiOptions ^= View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY;
        }

        this.getWindow().getDecorView().setSystemUiVisibility(newUiOptions);
    }
```
### 3. Immersive mode:
```
code :
     View decorView = this.getWindow().getDecorView();
     decorView.setSystemUiVisibility(
                        View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY
                                | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
                                | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION
                                | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
                                | View.SYSTEM_UI_FLAG_FULLSCREEN
                                | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY);
```
### 4. Sticky flag
> Use theme với activity muốn sử dụng set theme => 
```
 <activity android:name=".MainActivity" android:theme="@style/AppTheme.ActionBar.Transparent">
```

# 2. Custom ActionBar 

![transparent](https://cloud.githubusercontent.com/assets/13708331/20300237/cbb27460-ab50-11e6-8f39-3b9fd7daa11b.PNG)

### 1. set màu cho ActionBar 
 tạo 1 styles
```
```
### 2. transparent ActionBar (làm trong suốt)
```
set styles 
<!--làm trong suốt nofication bar và navigation bar-->
    <style name="Theme.HomeScreen" parent="android:Theme.Holo.NoActionBar.TranslucentDecor" tools:targetApi="kitkat">
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:windowNoTitle">true</item>
    </style>
```

### Lib GUI [link](https://github.com/trantronghien/android_guides/wiki/Must-Have-Libraries)