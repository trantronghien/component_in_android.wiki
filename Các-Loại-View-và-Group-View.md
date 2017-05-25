# Mục Lục
* [1. LayoutInflate là gì ?](https://github.com/trantronghien/component_in_android/wiki/C%C3%A1c-Lo%E1%BA%A1i-View-v%C3%A0-Group-View#1--layoutinflate-l%C3%A0-g%C3%AC-)
 * [dùng như thế nào ?](https://github.com/trantronghien/component_in_android/wiki/C%C3%A1c-Lo%E1%BA%A1i-View-v%C3%A0-Group-View#d%C3%B9ng-nh%C6%B0-th%E1%BA%BF-n%C3%A0o-)

* [2. View và Group View là gì ?](https://github.com/trantronghien/component_in_android/wiki/C%C3%A1c-Lo%E1%BA%A1i-View-v%C3%A0-Group-View#2-view-v%C3%A0-group-view-l%C3%A0-g%C3%AC-)
* [Một Số UI khác :](https://github.com/trantronghien/component_in_android/wiki/C%C3%A1c-Lo%E1%BA%A1i-View-v%C3%A0-Group-View#m%E1%BB%99t-s%E1%BB%91-ui-kh%C3%A1c-)
 * [Fragment là gì ?](https://github.com/trantronghien/component_in_android/wiki/C%C3%A1c-Lo%E1%BA%A1i-View-v%C3%A0-Group-View#fragment-l%C3%A0-g%C3%AC-)


# 1.  LayoutInflate là gì ?
LayoutInflate là một component căn bản trên Android. LayoutInflate làm công việc chuyển mã từ một file layout xml lên view.
* Có nhiều cách để gọi ra một thể hiện của LayoutInflate
 * Gọi trực tiếp từ context ```LayoutInflater layoutInflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE)```
 * Gọi method static từ lớp LayoutInflate ```ayoutInflater layoutInflater = LayoutInflater.from(context)```

## cách thức LayoutInflate  hoạt động ?
* LayoutInflater tiêu tốn thời gian vào các việc 
***Đọc một xml view -> Tạo java object -> Set các thuộc tính (attributes) cho view -> Làm tương tự cho đến lớp con cuối cùng của view được inflate***

## dùng như thế nào ?
* khởi tạo cho đối tượng view
vd:
```
View v = inflater.inflate(R.layout.layout_id, parrent_view)
View v = inflater.inflate(R.layout.layout_id, parrent_view, is_attacth)
```

* Gọi trực tiếp từ context
LayoutInflater layoutInflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE)
*Gọi method static từ lớp LayoutInflate
LayoutInflater layoutInflater = LayoutInflater.from(context)

### Sai lầm phổ biến với LayoutInflate

* 2 phương thức của layoutInflater 
 * 1. inflate(int resource, ViewGroup root)
 * 2. inflate(int resource, ViewGroup root, boolean attachToRoot)
   + Tham số đầu tiên resource trỏ đến layout muốn inflate vào view.
    + Tham số thứ 2 là gốc của cả cây layout mà bạn muốn add view này vào. 
     + Khi attachToRoot được bật, view sẽ được gắn vào cây sau khi thực hiện inflate.

* Hai tham số cuối dễ dẫn đến lỗi. Hệ thống sẽ tự động thêm view vào trong cây layout như một nốt cuối tuy nhiên trước tiên, nó sẽ phải kiểm tra root: xem có khác null không, được gắn chưa, kiểu layout là gì...
nếu giải xử bank viết lệnh như  thế này ```1* inflater.inflater(R.layout.my_layout, null)``` nghĩa là cho phép view được tự động thêm vào trực tiếp mà bỏ qua bước quan trọng trên.
* Lỗi xảy ra:
 + Nếu view root null, ứng dụng bị crash.
 + Nếu view root chưa được attach, view con cũng sẽ không được gắn vào root. Thuộc tính của cha không được quan tâm dẫn đến toàn bộ thuộc tính của root trong item con bị bỏ qua, layout bị dựng sai với mong muốn.</br>

[link tham khảo](https://viblo.asia/cuasodayleo/posts/73KbvZnQvmWB)

# 2. View và Group View là gì ?
**view là** các thành phần giao diện khác như nút bấm, các nhãn, các ô nhập liệu, checkbox, radio button .
 view nhóm lại với nhau thành một **ViewGroup** , mỗi group view cũng đc coi là 1 View </br>

## **Một số loại Group View**

* LinearLayout
* AbsoluteLayout
* TableLayout
* RelativeLayout
* FrameLayout
* ScrollView

### Mô phỏng View

![view](https://cloud.githubusercontent.com/assets/13708331/19880871/85b4d192-a033-11e6-8c15-b0a878db0c7f.png)

![classview](https://cloud.githubusercontent.com/assets/13708331/17592985/91bb64ac-600e-11e6-8e11-8a0e2268f5e4.png)

==============================================================================
# Một Số UI khác : 

## Fragment là gì ?

Ta hiểu thế này Activity giống như 1 tấm bảng và Fragment giống như những miếng dán trên tấm bảng Activity đó , có thể dán nhiều miếng dán trên tấm bảng đó hoặc cho chúng dán chồng lên nhau 
chuyển dữ liệu từ 1 fragment qua 1 fragment 
[xem trong Bundle how ](https://github.com/trantronghien/component_in_android/wiki/Th%C3%A0nh-Ph%E1%BA%A7n-Trong-Android#how--2) 

### Một số vấn đề liên quan đến fragment 
***Fragment Nested(Fragment lồng nhau)***
+ về bản chất fragment được thiết kế không dành cho mục đích lồng nhau.vấn đề ở đây là liệu 
  + Gọi onActivityResult trong Nested Fragment được không ? 
    + về bản chất thì không nhưng ta tự quản lý thì tất nhiên được [tham khảo ở đây](https://viblo.asia/ducdx/posts/AeJ1vOWVvkby)</br>
===> từ khi Google đã update thư viện support v4, cho phép nested fragment có thể nhận trực tiếp callback từ onRequestPermissionResult() và onActivityResult

***Làm Gửi Dữ liệu từ activity sang cho fragment***
+ Cách 1:
```
Activity:
Bundle bundle = new Bundle();
        String myMessage = "dũ liệu cần gửi";
        bundle.putString("message", myMessage );
        FragmentClass fragInfo = new FragmentClass();
        fragInfo.setArguments(bundle);
        transaction.replace(R.id.fragment_single, fragInfo);
        transaction.commit(); 

Fragment:

 @Override 
        public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        Bundle bundle = this.getArguments();
        String myValue = bundle.getString("message");
        // or
        String myValue = this.getArguments().getString("message");
        ... 
        ... 
        ... 
        } 
```

***Callback từ Activity cho fragment***
+ b1: lấy ra thực thể của fragment cần đặt callback từ activity quản lý fragment đó ==> getFragmentById() or getFragmentByTag()

+ b2: ép kiểu đúng fragment cần callback 

+ b3: gọi hàm(callback) cần callback bên fragment.

***Sử dụng interface để callback từ actitity khi quay lại với fragment***
```
Activity:

DataReceivedListener listener; 
public void setDataReceivedListener(DataReceivedListener listener){ 
     this.listener=listener; 
} 
public interface DataReceivedListener{ 
    void onReceived(int requestCode, int resultCode, Intent data)
} 

Fragment Class:

public class fragment extends Fragments extends yourActivityClassName.DataReceivedListener{ 
    @override 
    void onReceived(int requestCode, int resultCode, Intent data){
 
    } 
} 
  onViewCreated(...){ 
      ((yourActivityName)getActivity()).setDataReceivedListener(this); 
  }

in Acitivity class:

  @Override 
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
          super.onActivityResult(requestCode, resultCode, data);
          if(listener!=null){ 
          listener.onActivityResult(requestCode,resultCode,data);
    }   
```
 