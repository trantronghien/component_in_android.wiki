# Menu:
+ I. [String](https://github.com/trantronghien/component_in_android/wiki/Res-Value-Trong-Android#strings) 
+ II. [Color](https://github.com/trantronghien/component_in_android/wiki/Res-Value-Trong-Android#color)
+ III. [Style](https://github.com/trantronghien/component_in_android/wiki/Res-Value-Trong-Android#style)
+ IV. [Dimens](https://github.com/trantronghien/component_in_android/wiki/Res-Value-Trong-Android#dimens)
+ V. [Other](https://github.com/trantronghien/component_in_android/wiki/Res-Value-Trong-Android#other)
# I. Strings
## Định dạng
```
<string name="login_welcome_back"> з поверненням %s</string>

sau đó code:
String username = "John Doe";
String result = getString(R.string.login_welcome_back,username);
====================================================================
các định dạng vd:  %1$.1f, %2$.1f, %3$d 
<string name="title_tab_lamps">Thiết Bị (%1$d)</string>
int pramater =  5;
getString(R.string.title_tab_lamps,pramater );
```
## Định Dạng Với số nhiều
+ Không bao giờ giải quyết số nhiều trong code java , bởi vì các ngôn ngữ khác nhau có quy tắc khác nhau cho qui định về ngữ pháp với số lượng.
```
<plurals name="minutes">
        <item quantity="one">minute</item>
        <item quantity="other">minutes</item>
</plurals>

int minute = Calendar.getInstance().get(Calendar.MINUTE);
String text = getResource().getQuantityString(R.plurals.minutes,minutes)
```
## Định Dạng HTML trong String
+ Nếu bạn muốn thay đổi màu sắc của một số từ trong TextView - ForegroundColorSpan không phải lúc nào cũng là sự lựa chọn tốt, bởi vì nếu nối bật thông qua các indexes, nó không an toàn trong các ứng dụng đa ngôn ngữ. Tốt hơn nên sử dụng Html font color tags bên trong file strings.xml</br>
code vd:
```
<string name="html_text" formatted="false">
    <![CDATA[
    <font color=\'#28b5f5\'>Discover</font> and <font color=\'#28b5f5\'>play</font> game.]]>
</string>

TextView textView = (TextView) findViewById(R.id.tv);
textView.setText(Html.fromHtml(getString(R.string.html_text)));
```
# Color

# Style

# Dimens

# Other