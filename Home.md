# LayoutInflate là gì ?
LayoutInflate là một component căn bản trên Android. LayoutInflate làm công việc chuyển mã từ một file layout xml lên view.

## dùng như thế nào ?
* khởi tạo cho đối tượng view
vd:  + View v = inflater.inflate(R.layout.layout_id, parrent_view)
     + View v = inflater.inflate(R.layout.layout_id, parrent_view, is_attacth)
* Gọi trực tiếp từ context
LayoutInflater layoutInflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE)
*Gọi method static từ lớp LayoutInflate
LayoutInflater layoutInflater = LayoutInflater.from(context)
* 2 phương thức của layoutInflater 
1. inflate(int resource, ViewGroup root)
2. inflate(int resource, ViewGroup root, boolean attachToRoot)
Tham số đầu tiên resource trỏ đến layout muốn inflate vào view, Tham số thứ 2 là gốc của cả cây layout mà bạn muốn add view này vào. Khi attachToRoot được bật, view sẽ được gắn vào cây sau khi thực hiện inflate.
* why ?
Nếu view root null, ứng dụng bị crash.
Nếu view root chưa được attach, view con cũng sẽ không được attach vào root
Thuộc tính của cha không được quan tâm dẫn đến toàn bộ thuộc tính của root trong item con bị bỏ qua, layout bị dựng sai với mong muốn.
[link tham khảo](https://viblo.asia/cuasodayleo/posts/73KbvZnQvmWB)