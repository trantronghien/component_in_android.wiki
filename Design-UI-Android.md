# Mục Lục
 + 1 . [lib Gui](https://github.com/trantronghien/component_in_android/wiki/Design-UI-Android#lib-gui-) </br>
 + 2 . [Full-Screen Mode](https://github.com/trantronghien/component_in_android/wiki/Android-IU#1-full-screen-mode) </br>
 + 3 . [ActionBar](https://github.com/trantronghien/component_in_android/wiki/Android-IU#2-custom-actionbar)
 + 4 . [SVG / vector drawables trong Android](https://github.com/trantronghien/component_in_android/wiki/Design-UI-Android#svg--vector-drawables-trong-android-)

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
# SVG / vector drawables trong Android </br>
+ Đồ họa vector đồ họa sử dụng hình dạng hình học **Nó tương tự như một tập tin SVG**  Trong Android Vector thể vẽ được tạo ra dưới dạng file XML
## Tại sao sử dụng ?
+ đối với ảnh bình thường thì cần phải tạo ra hình ảnh có kích thước khác nhau cho mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi thì giờ **Chỉ cần một tập tin vector cho nhiều thiết bị kích thước màn hình** 
+ đối với các phiên bản cũ của Android không hỗ trợ drawables vector, Vector Asset Studio có thể biến drawables vector của bạn thành các kích cỡ.

## Tạo VectorDrawable
+ để tạo VectorDrawable có 2 cách :
 
```
+@+ 1 là dùng mặc định từ Material Icons.

Bước 1. Click chuột phải vào thư mục drawable
Bước 2. Chọn New ⇒ Vector Asset

===============================================
+@+ 2 là dùng 1 file SVG --> thành xml và sử dụng.

Bước 1 Click chuột phải vào drawable
Bước 2. Chọn New ⇒ Vector Asset
Bước 3. Click vào radio button “Local File (SVG, PSD)”
Bước 4. Sau đó lựa chọn file
Bước 5. Xác minh hình ảnh xem trước và nhấn Next ⇒ Finish.
```
### Sử dụng VectorDrawable với xml

```
  <ImageView 
        android:id="@+id/ic_logo"
        android:layout_width="150dp"
        android:layout_height="150dp"
        app:srcCompat="@drawable/ic_light_bulb" />
===> app:srcCompat="@drawable/ic_light_bulb"  ==> ic_light_bulb.xml 
==================================================================
Drawable cùng với TextView
vd:  android:drawableLeft="@drawable/ic_flight_takeoff"
```

### Sử dụng VectorDrawable cùng với ImageView từ Java
```
MainActivity
...
static {
        AppCompatDelegate.setCompatVectorFromResourcesEnabled(true);
    }
...
 onCreate
    ...
    final AppCompatImageView icAndroid = (AppCompatImageView) findViewById(R.id.ic_android);
        icAndroid.setImageResource(R.drawable.ic_android);
    ...
...
```
### vectorDrawable để customise View(RadioButton)
```
radio_selector.xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android" >
    <item
        android:drawable="@drawable/ic_star"
        android:state_checked="true"
        android:state_pressed="true" />
    <item
        android:drawable="@drawable/ic_star"
        android:state_pressed="true" />
    <item
        android:drawable="@drawable/ic_star"
        android:state_checked="true" />
    <item
        android:drawable="@drawable/ic_star_border" />
</selector>
```

### Lib GUI [link](https://github.com/trantronghien/android_guides/wiki/Must-Have-Libraries)