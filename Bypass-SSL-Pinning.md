# Tại sao thiết bị đã root lại dễ dàng?

Câu hỏi của bạn chạm đúng vào bản chất của hệ điều hành Android. Để hiểu tại sao máy đã root lại "dễ dàng hơn trong mọi việc" (đặc biệt là trong công việc pentest, vọc vạch phần cứng, hay tùy biến sâu), chúng ta cần nhìn vào mô hình bảo mật gốc của Android.
Về cơ bản, Android được xây dựng trên nền tảng Linux. Khi chưa root, bạn chỉ là một **User (Người dùng)** bị giới hạn quyền. Khi đã root, bạn chính là **Superuser (Root/Administrator)** – vị vua tối cao của thiết bị.
Dưới đây là những lý do cụ thể giải thích tại sao quyền root lại tạo ra sự khác biệt một trời một vực:
### 1. Phá vỡ cơ chế Sandbox (Hộp cát) của Android
Ở trạng thái mặc định, Android áp dụng cơ chế Sandbox: Mỗi ứng dụng khi cài đặt sẽ được cấp một User ID riêng biệt và chạy trong một "chiếc hộp" độc lập.
 * **Khi chưa root:** Ứng dụng A không bao giờ có quyền đọc bộ nhớ, xem file cấu hình, hay can thiệp vào tiến trình (process) của ứng dụng B. Đây là lý do tại sao bạn không thể dùng Frida để hook vào ứng dụng khác, vì hệ điều hành sẽ chặn đứng hành vi này.
 * **Khi đã root:** Quyền root cho phép bạn đứng trên tất cả Sandbox. Bạn có thể tự do đi vào thư mục dữ liệu nhạy cảm của bất kỳ app nào (/data/data/ten_ứng_dụng/), đọc file cấu hình, chiếm quyền điều khiển tiến trình của app đó để test API một cách dễ dàng.
### 2. Tiêm code (Injection) trực tiếp vào bộ nhớ RAM
Đây chính là lý do tại sao dân pentest luôn cần máy root để chạy Frida.
 * **Khi chưa root:** Để Frida hoạt động, bạn phải "năn nỉ" ứng dụng tự load thư viện Frida bằng cách giải nén, chèn file .so, sửa code Smali rồi đóng gói lại (như quy trình repack ở câu trước). Việc này vừa tốn thời gian, vừa dễ làm lỗi app, lại vừa dễ bị cơ chế check Signature phát hiện.
 * **Khi đã root:** Bạn chỉ cần chạy một phần mềm gọi là frida-server dưới quyền root trên điện thoại. Khi bạn gõ lệnh trên máy tính, frida-server sẽ dùng quyền tối cao để **ép buộc (force inject)** đoạn script của bạn thẳng vào bộ nhớ RAM của ứng dụng đang chạy. Ứng dụng mục tiêu hoàn toàn bị động và không hề bị thay đổi file APK gốc, né được 100% các bộ lọc kiểm tra chữ ký (Signature Check).
### 3. Quản lý mạng và Chứng chỉ hệ thống (System Certificate)
Khi bạn muốn chặn bắt gói tin HTTPS (test API) của các ứng dụng từ Android 7.0 trở lên, hệ điều hành mặc định sẽ **không tin tưởng** chứng chỉ (Certificate) do người dùng tự cài (User Certificate) như của Burp Suite hay Charles Proxy.
 * **Khi chưa root:** Bạn phải sửa file cấu hình mạng (network_security_config.xml) bên trong APK rồi lại phải repack ứng dụng.
 * **Khi đã root:** Bạn có thể dùng quyền root để copy thẳng file chứng chỉ của Burp Suite vào thư mục chứng chỉ hệ thống (/system/etc/security/cacerts/). Lúc này, toàn bộ ứng dụng trên máy sẽ coi công cụ bắt gói tin của bạn là một cơ quan chứng thực hợp pháp và bạn có thể xem các dòng traffic API một cách mượt mà.
### 4. Kiểm soát phần cứng và can thiệp sâu vào nhân (Kernel)
Root máy mở ra khả năng can thiệp trực tiếp vào phần cứng mà các lập trình viên bình thường không bao giờ chạm tới được:
 * Thay đổi địa chỉ MAC của card Wifi để ẩn danh hoặc bypass các bộ lọc mạng.
 * Ép xung (Overclock) hoặc hạ xung (Underclock) CPU/GPU để phục vụ test hiệu năng.
 * Đọc trực tiếp các phân vùng nhớ (Partition) để backup toàn bộ dữ liệu ứng dụng dưới dạng file thô.
### Tóm lại bằng một hình ảnh ẩn dụ
>  * **Máy chưa root** giống như bạn đi thuê một căn hộ chung cư cao cấp. Bạn được ở, được trang trí phòng (thay hình nền, cài app), nhưng bạn không có quyền đập tường, không được xuống phòng bảo vệ để xem camera, và không được tự ý sửa đường điện nước.
>  * **Máy đã root** giống như bạn sở hữu trọn vẹn mảnh đất và tự xây nhà. Bạn thích đập tường, đào hầm, gắn camera ở đâu hay can thiệp vào bất cứ hệ thống nào cũng được – vì bạn là chủ.
> 
Dĩ nhiên, "quyền lực lớn đi kèm trách nhiệm lớn". Máy root dễ dàng cho bạn trong mọi việc, thì nó cũng dễ dàng cho phần mềm độc hại (Malware) phá hủy hệ thống hoặc đánh cắp dữ liệu của bạn nếu bạn lỡ cấp quyền root cho một ứng dụng độc hại. Đó là lý do các hãng sản xuất luôn tìm cách khóa nó lại để bảo vệ người dùng phổ thông.


---
# Một số phương pháp bypass SSL trên máy đã root
Khi thiết bị đã được root, việc lắng nghe (sniff/intercept) toàn bộ traffic (HTTP, HTTPS, TCP, UDP...) từ tất cả các ứng dụng trở nên rất dễ dàng. Bạn không còn bị giới hạn bởi cơ chế sandbox của từng ứng dụng nữa mà có thể can thiệp ở tầng hệ điều hành hoặc tầng mạng.
Dưới đây là các cách phổ biến và hiệu quả nhất để lắng nghe toàn bộ request trên máy root, chia theo từng hướng tiếp cận:
### Cách 1: Sử dụng các ứng dụng VPN nội bộ ngay trên điện thoại (Dễ nhất)
Các ứng dụng này sử dụng API VPN của Android để tạo ra một "đường ống" ảo ngay trong máy. Vì máy đã root, chúng có thể tự động cấu hình iptables để ép toàn bộ traffic của mọi app phải đi qua đường ống này mà bạn không cần cấu hình proxy thủ công.
 * **HttpCanary (Khuyến nghị):** Đây là công cụ mạnh mẽ nhất trên Android dành cho dân pentest.
   * **Cách hoạt động:** Khi có quyền root, HttpCanary có thể tự động cài chứng chỉ CA của nó vào phân vùng hệ thống (System Trusted Credentials). Nhờ đó, nó có thể giải mã và xem được nội dung các request HTTPS của gần như tất cả các app (trừ những app có SSL Pinning gắt).
   * **Ưu điểm:** Giao diện trực quan, lọc được theo từng app cụ thể, xem được body, header, hex, thậm chí hỗ trợ inject/sửa đổi request ngay trên điện thoại.
 * **PCAPdroid:** Một công cụ mã nguồn mở rất mạnh.
   * **Cách hoạt động:** Nó bắt các gói tin ở tầng mạng và xuất ra file .pcap (để đọc bằng Wireshark) hoặc hiển thị danh sách kết nối HTTP/HTTPS theo thời gian thực.
   * **Ưu điểm:** Cực kỳ nhẹ, không chứa quảng cáo, hỗ trợ dissect (phân tích) traffic rất sâu.
### Cách 2: Chuyển hướng traffic về máy tính qua iptables (Chuyên nghiệp nhất)
Nếu bạn muốn sử dụng các công cụ mạnh mẽ trên máy tính như **Burp Suite**, **Charles Proxy** hoặc **Fiddler** để phân tích, chỉnh sửa request nâng cao, cách tốt nhất là dùng lệnh iptables của máy root để điều hướng traffic.
#### Quy trình thực hiện (Ví dụ với Burp Suite):
 1. **Cài chứng chỉ hệ thống:** Xuất chứng chỉ CA từ Burp Suite, đổi tên theo mã hash hệ thống (dạng [hash].0) và đưa vào thư mục /system/etc/security/cacerts/ (hoặc dùng module Magisk MagiskTrustUserCerts để làm tự động).
 2. **Cấu hình Burp Suite:** Mở Burp Suite trên máy tính, thiết lập Proxy Listeners lắng nghe trên tất cả các cổng (All interfaces) tại một cổng cụ thể (ví dụ: 8080), và tích chọn **Support invisible proxying**.
 3. **Dùng lệnh iptables trên điện thoại:** Kết nối điện thoại với máy tính qua ADB, mở terminal dưới quyền root (su) và chạy lệnh để ép tất cả traffic cổng 80 (HTTP) và 443 (HTTPS) về IP máy tính của bạn:
   ```bash
   # Chuyển hướng traffic HTTP
   iptables -t nat -A OUTPUT -p tcp --dport 80 -j DNAT --to-destination [IP_MAY_TINH]:8080
   # Chuyển hướng traffic HTTPS
   iptables -t nat -A OUTPUT -p tcp --dport 443 -j DNAT --to-destination [IP_MAY_TINH]:8080
   
   ```
   *Mẹo:* Nếu không muốn gõ lệnh thủ công, bạn có thể cài ứng dụng **ProxyDroid** trên điện thoại. Ứng dụng này có giao diện UI, chỉ cần nhập IP máy tính và Port, nó sẽ tự quyền root để chạy các lệnh iptables ngầm cho bạn.
### Cách 3: Bắt gói tin tầng thấp bằng tcpdump (Dành cho Protocol không phải HTTP/HTTPS)
Nếu các ứng dụng của bạn không dùng giao thức Web (HTTP/HTTPS) mà dùng các giao thức tầng thấp khác như MQTT, WebSocket thô, TCP socket tùy biến, hoặc UDP (thường gặp trong game hoặc app IoT), thì các proxy như Burp Suite sẽ không bắt được. Bạn cần dùng tcpdump.
tcpdump là một công cụ dòng lệnh huyền thoại trên Linux để bắt các gói tin thô (raw packets) trực tiếp từ card mạng của điện thoại.
#### Các bước thực hiện:
 1. Tải file chạy tcpdump biên dịch riêng cho Android (ARM).
 2. Đẩy file vào điện thoại qua ADB và cấp quyền chạy:
   ```bash
   adb push tcpdump /data/local/tmp/
   adb shell "su -c 'chmod 755 /data/local/tmp/tcpdump'"
   
   ```
 3. Chạy lệnh để bắt đầu ghi lại toàn bộ lưu lượng mạng trên thiết bị và lưu thành file .pcap:
   ```bash
   adb shell "su -c '/data/local/tmp/tcpdump -i any -p -s 0 -w /sdcard/capture.pcap'"
   
   ```
 4. Thực hiện các thao tác trên ứng dụng, sau đó nhấn Ctrl + C để dừng.
 5. Kéo file capture.pcap về máy tính và mở bằng **Wireshark** để phân tích chi tiết từng byte dữ liệu.
### Cách 4: Kết hợp LSPosed + Module để "Sniff" ở tầng Code
Nếu mục đích của bạn là muốn biết app gửi gì lên server mà không muốn đối đầu với SSL Pinning hay mã hóa traffic (vì nhiều app mã hóa thêm 1 lớp AES trước khi gửi qua HTTPS), bạn có thể chặn ngay từ khi dữ liệu còn là chuỗi chữ thô (Plaintext) trong code.
 * **Sử dụng Inspeckage (Module Xposed):** Đây là một công cụ phân tích động tuyệt vời. Nó sẽ hook thẳng vào các thư viện mã hóa (Crypto), thư viện mạng (HTTP client), các hàm đọc/ghi file của hệ thống. Bạn chỉ cần mở giao diện Web của Inspeckage trên máy tính là có thể thấy toàn bộ dữ liệu thô mà các app chuẩn bị gửi đi, bất chấp app đó có dùng SSL Pinning hay không.
### Tóm lại, bạn nên chọn cách nào?
 * Nếu muốn **nhanh, gọn, xem ngay trên điện thoại**: Chọn **HttpCanary**.
 * Nếu muốn **Pentest chuyên nghiệp, sửa đổi request nâng cao**: Chọn **ProxyDroid / iptables + Burp Suite**.
 * Nếu app dùng **giao thức lạ (Game, IoT, UDP)**: Chọn **tcpdump + Wireshark**.
 * Nếu dữ liệu bị **mã hóa thêm tầng ứng dụng hoặc SSL Pinning quá khó**: Chọn **LSPosed + Inspeckage**.

---
# Vậy một số ứng dụng có (check frida , xposed và ứng dụng có chứng chỉ riêng) thì làm sao
Khi một ứng dụng (thường là các app ngân hàng, ví điện tử, hoặc game bảo mật cao) sở hữu **đồng thời cả 3 lớp phòng thủ**:
 1. **Anti-Root / Anti-Frida / Anti-Xposed** (Phát hiện môi trường kiểm thử).
 2. **Custom SSL Pinning / Certificate Pinning** (Hardcode chứng chỉ hoặc public key của server vào sâu trong mã nguồn, không dùng TrustManager mặc định của Android).
 3. **Cơ chế chống chỉnh sửa mã nguồn** (Check chữ ký gốc như bạn đề cập ở câu đầu tiên).
Đây được coi là kịch bản "Hardcore" nhất trong Pentest Mobile. Tuy nhiên, về mặt kỹ thuật, **vẫn có cách để bypass**, nhưng quy trình sẽ phức tạp hơn và đòi hỏi sự kết hợp của nhiều tầng kỹ thuật. Dưới đây là chiến lược xử lý từng bước:
### Bước 1: Trốn tìm với cơ chế Anti-Frida / Anti-Xposed (Ẩn môi trường)
Nếu bạn không ẩn được Frida/Xposed, ứng dụng sẽ sập ngay khi vừa mở, bạn không thể thực hiện bất kỳ bước hook nào tiếp theo.
 * **Sử dụng Zygisk + Shamiko (Magisk):** Thay vì dùng Magisk thông thường, hãy bật tính năng **Zygisk**. Sau đó cài đặt module **Shamiko** (hoặc **Zygisk Assistant**). Công cụ này sẽ ẩn hoàn toàn trạng thái Root, các file liên quan đến Xposed/LSPosed khỏi bộ lọc của ứng dụng target (thông qua cơ chế giấu các phân vùng mount).
 * **Sử dụng Frida phiên bản tùy chỉnh (Custom Frida):** * Các cơ chế Anti-Frida thường quét các dấu hiệu đặc trưng như: tên tiến trình frida-server, cổng mặc định 27042, hoặc các chuỗi ký tự "frida", "gum-js", "pool-frida" trong bộ nhớ RAM.
   * **Giải pháp:** Bạn phải tự biên dịch lại Frida (hoặc tìm các bản build sẵn trên GitHub gọi là **HLU-Frida** hoặc **StrongRFrida**). Các bản này đã được đổi tên toàn bộ các chuỗi nhận diện nhạy cảm và thay đổi cách thức tạo luồng (thread) để qua mặt các giải pháp Anti-Cheat/Anti-Debugging như Promon, GuardSquare.
 * **Thay đổi Port và Tên:** Khi chạy Frida-server trên điện thoại, hãy đổi tên file thành một cái tên ngẫu nhiên (ví dụ: asdfg) và chạy trên một port lạ:
   ```bash
   /data/local/tmp/asdfg -l 0.0.0.0:12345 &
   
   ```
   Khi kết nối từ máy tính, bạn gọi: frida -H 127.0.0.1:12345 -f tên_app
### Bước 2: Vượt qua Custom SSL Pinning (Bẻ gãy chứng chỉ bên trong)
Khi ứng dụng không dùng thư viện mạng tiêu chuẩn của Android mà tự đóng gói chứng chỉ dạng .crt / .p12 vào thư mục /assets hoặc /res/raw, hoặc hardcode chuỗi mã hóa SHA-256 (Public Key Pinning) vào thẳng file .so (C/C++), các script Frida thông thường sẽ **bất lực**.
 * **Tìm kiếm và thay thế file chứng chỉ thô (Nếu app để trong Assets):**
   Nếu ứng dụng đọc file chứng chỉ từ thư mục assets để cấu hình cho hàm SSLContext, bạn có thể dùng Frida để hook vào hàm mở file của hệ thống (AssetManager.open()). Khi ứng dụng yêu cầu đọc file chứng chỉ gốc của nó, bạn dùng Frida ép nó đọc file chứng chỉ của **Burp Suite** mà bạn đã nhét sẵn vào máy.
 * **Hook vào tầng mã hóa thấp hơn (Native Hooking):**
   Nếu ứng dụng viết cơ chế SSL Pinning bằng mã C/C++ (Native Code) thông qua thư viện như OpenSSL hoặc BoringSSL (như cách Flutter hay React Native hay làm):
   * Bạn không thể hook bằng các hàm Java thông thường.
   * Bạn cần dùng Frida để hook vào các hàm Native như SSL_read, SSL_write, hoặc hàm kiểm tra chứng chỉ ssl_verify_cert_chain trong thư viện libcrypto.so / libssl.so. Ép hàm kiểm tra này luôn trả về giá trị 1 (Hợp lệ).
     *(Có sẵn các script Frida chuyên dụng cho Flutter/Nativescript trên Frida Codeshare để làm việc này).*
### Bước 3: Đánh lừa bằng Reverse Proxy / Kỹ thuật "Man-in-the-Middle" không cần Hook
Nếu các bước trên quá khó hoặc app bảo mật quá gắt ở tầng ứng dụng, các pentester sẽ đổi hướng sang **đánh lừa ở tầng mạng và tầng hệ điều hành**:
#### Giải pháp 1: Hook hàm khởi tạo Network Security của Android
Dù app có check gì đi nữa, cuối cùng nó vẫn phải gửi dữ liệu qua các hàm Socket hoặc thư viện mạng của hệ thống. Bạn có thể dùng một công cụ có tên là **Reflutter** (nếu là app Flutter) hoặc script Frida để hook thẳng vào hàm cert_verifier.cc ở tầng nhân của ứng dụng để tắt tính năng kiểm tra thiết lập nâng cao.
#### Giải pháp 2: Sử dụng giải pháp EBPF hoặc VPN nội bộ (Không can thiệp App)
Bạn có thể thiết lập một mạng VPN giả lập trên chính điện thoại (bằng các app như **ProxyDroid** hoặc **An evil twin AP** trên máy tính).
 * Cấu hình để toàn bộ traffic của điện thoại buộc phải đi qua máy tính Pentest.
 * Nếu app check chứng chỉ quá ngặt nghèo trên thiết bị, bạn có thể thử kỹ thuật **Downgrade Attack** (ép ứng dụng kết nối bằng giao thức thấp hơn nếu server có hỗ trợ) hoặc nếu bạn có quyền kiểm soát thiết bị, bạn dùng các công cụ như iptables dưới quyền root để chuyển hướng traffic ở tầng thấp nhất (Network Layer), khiến các hàm check của app bị đánh lừa.
### Tóm tắt quy trình thực hiện tối ưu nhất cho bạn:
 1. Cài **Magisk** -> Bật **Zygisk** -> Cài **Shamiko** -> Cho app mục tiêu vào **DenyList** (nhưng không tích chọn Enforce DenyList) để ẩn Root.
 2. Tải bản **StrongR-Frida-Server**, đổi tên, chạy trên **Port khác mặc định**.
 3. Sử dụng lệnh frida kết nối qua Port mới, kết hợp với các script **Bypass SSL Pinning nâng cao (Advanced/Universal Script)** hoặc script chuyên biệt cho Framework của app đó (ví dụ: Flutter bypass script nếu app làm bằng Flutter).
Nếu ứng dụng có check Signature (như câu hỏi đầu tiên), việc kết hợp **Frida chạy dưới quyền Root (đã ẩn)** sẽ giúp bạn không cần sửa APK, từ đó bypass hoàn toàn cơ chế check Signature mà vẫn bypass được SSL Pinning.
