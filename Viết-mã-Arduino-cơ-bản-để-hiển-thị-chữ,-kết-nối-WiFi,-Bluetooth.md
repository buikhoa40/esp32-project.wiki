
## Các loại mạch ESP32

Có trên dưới 30 loại và chúng hầu như đều tương thích với NodeMCU-ESP32 gốc, ESP32 là dự án nguồn mở nên các nhà cung cấp có thể chỉnh sửa và cho ra các bản khác nhau
Để viết wiki này tôi sử dụng ESP32 WROOM32

## Kết nối ESP32

1.
Nếu dùng bo mạch ESP32 gốc dạng module thì cần bộ chuyển USB serial và hàn vào các chân kết nối VIN (3.3v) và GND để cấp nguồn, TXD và RXD để lập nạp chương trình và giám sát, RTS để reset.
Nếu sử dụng bo mạch phát triển thì chỉ cần cắm cáp micro-USB to USB-A.

2. 
Thiết bị sẽ xuất hiện trên Linux ở đường dẫn /dev/ttyUSBx (x là thứ tự của thiết bị bắt đầu từ 0).
Nếu bị lỗi permission denied thì thêm người dùng hiện tại vào nhóm dialout:
> _sudo usermod -a -G dialout user_

Hoặc cấp quyền cho mọi người dùng:
> _sudo chmod 0666 /dev/ttyUSB*_

Nếu trên Windows sẽ hiện với tên là COMx
Nếu trên Windows sẽ hiện với dạng /dev/tty.usbserial.XXXXXXXX

3. 
Chọn loại bo mạch là Firebeetle-ESP32 trong mục 'Tools' _->_ 'Board'

Chọn Port tương ứng trong 'Tools' _->_ 'Port'

4.
Để tránh một số trường hợp dữ liệu ghi lên chip nhớ bị lỗi, ta gỉam mục 'Tools' _->_ 'Upload speed' về  115200 hoặc 460800

5. 
Nhấp 'Tools' _->_ 'Get Board Info' để xác nhập là mạch đã kết nối và tên, ID nhập dạng của mạch

6.
Nhấp 'Tools' _->_ 'Serial Monitor' (Ctrl+Shift+M hoặc Cmd+Shift+M) và chọn Baudrate tương ứng với rate đã chọn trong lệnh 'Serial.begin()' đã nạp vào mạch. Bấm reset trên mạch đễ xem output và chi tiết trong khi mạch khởi động.

7.
'Sketch' _->_ 'Compile' (Ctrl+R)    - biên dịch chương trình thành mã máy
'Sketch' _->_ 'Upload' (Ctrl+U)     - tải mã máy này lên mạch

## Cấu trúc 1 sketch (chương trình chạy trên Arduino)

Để lập trình trên Arduino IDE thì ta cần biết C/C++, nhưng các thư viện trên Arduino lại không được viết dạng hướng đối tượng và không hoàn toàn đầy đủ các chức năng như một hệ điều hành.
Arduino cũng hỗ trợ một số thứ bậc cao nhưng kiểu dữ liệu String gần giống trong Java, giúp ta ghép nối các chuỗi dễ dàng.
Một sketch chỉ bao gồm 1 file duy nhất nhưng ta vẫn có thể viết các file mã nguồn .c và .h rồi include trong sketch.
Các mạnh Arduino thường không thể chạy một hệ điều hành, chương trình từ sketch là chương trình duy nhất chạy trên CPU củ mạch và thường chạy trên 1 lõi, không có khả năng đa nhiệm.

>
```
include <Arduino.h>
/* gọi các thư viện, sử dụng nhiều các thư viện làm tăng kích thước chương trình và có thể vượt quá mức cho phép của ESP32 là 1.2Mbytes */

void cac_ham_khac () {
/* hàm tự tạo phục vụ quá trình chạy */
}

void setup() {
/* mã trong hàm được chạy sau khi mạch được cấp nguồn hoặc bấm nút reset */
}

void loop() {
/* hàm này được gọi liên tục sau khi hàm setup() kết thúc */
}
```

## In thông in ra cổng Serial

Cổng serial dùng để lập trình cũng được dùng để xem output, nhập ký tự
Tùy bo mạch Arduino mà có thể có nhiều cổng serial phụ, sử dụng các cổng này qua các biến Serial1, Serial2, Serial3, Serialx..

Trước khi sử dụng, cần khởi động, 115200 ở đây là baud rate, đơn vị là kbits:
```
Serial.begin(115200);
```

In thông tin ra cổng serial
```
Serial.println("without newline...")
Serial.printf("", ...)
```

Đọc một các ký tự từ Serial, hàm read sẽ trả lại ngay kết quả vì nó không chờ input:
```
char a;
if (Serial.available())
a = Serial.read()
```

## Kết nối WiFi

Bắt đầu kết nối WiFi:
```
WiFi.begin("SSID", "password");
```

Chờ đến khi WiFi kết nối thành công:
```
while (WiFi.status() != WL_CONNECTED) {
delay(1);
}
```

In ra cổng serial địa chỉ IP hiện đã được gán:
```
Serial.println(WiFi.localIP());
```

Ngắt kết nối và tắt WiFi:
```
WiFi.disconnect(true);
WiFi.mode(WIFI_OFF);
```

Hàm delay giống sleep trong chương trình C bình thường nhưng sẽ chiếm trọn CPU, mạch không thể phản hồi trong thời gian delay chạy.

## Ghép nối Bluetooth

