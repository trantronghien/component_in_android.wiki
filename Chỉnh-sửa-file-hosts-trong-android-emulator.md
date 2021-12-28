# Với android emulator 
+ Đường dẫn thông thường: `%localappdata%\Android\Sdk\emulator`

## Các bước thực hiện
+ Bước 1: Mở máy ảo bằng lệnh  `emulator -avd <avd name> -writable-system`
  + Để lấy ds avd name đã đc cài đặt: `emulator -list-avds `
+ Bước 2: remount thực hiện các lệnh để remount lần lượt `adb root ` sau đó  `adb remount` output thành công sẽ như `remount succeeded`
+ Bước 3: push file host đã chỉnh sửa vào emulator: `adb push <hosts_file> /etc/hosts` hoặc dùng lệnh echo để add text vào file `adb shell 'echo '<ip> <host>' >> /etc/hosts'`.
+ Bước 4: kiểm tra `adb shell cat /etc/hosts` xem thử nôi dung đã được chỉnh sửa chưa.