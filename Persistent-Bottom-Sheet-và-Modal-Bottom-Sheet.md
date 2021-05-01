## Persistent Bottom Sheet
### what?
+ Hiển thị nội dung trong ứng dụng, nó sẽ hiển thị ở dưới màn hình, biểu diễn 1 số thông tin. Khi được mở ra, nó sẽ hiển thị toàn bộ thông tin cần thiết
 ![](https://github.com/trantronghien/component_in_android/raw/master/resource/PersistentBottomSheet.png)
### How?
```
BottomSheetBehavior sheetBehavior = BottomSheetBehavior.from(layoutContentBottomSheet);
// lắng nghe một số sự kiện tác động như mở rộng , kéo thả... nh
// BottomSheetBehavior.STATE_COLLAPSED , BottomSheetBehavior.STATE_EXPANDED, BottomSheetBehavior.STATE_DRAGGING
sheetBehavior.addBottomSheetCallback();
```

## Modal Bottom Sheet
### what?
+ có elevation cao hơn app, thường được dùng thay thế cho menu hay dialog
![](https://github.com/trantronghien/component_in_android/raw/master/resource/ModalBottomSheet.png)