
## Các loại mạch ESP32

Có trên dưới 30 loại và chúng hầu như đều tương thích với NodeMCU-ESP32 gốc, ESP32 là dự án nguồn mở nên các nhà cung cấp có thể chỉnh sửa và cho ra các bản khác nhau
Để viết wiki này tôi sử dụng ESP32 WROOM32

## Sơ đồ các pin kết nối

![Pinoutinout](https://raw.githubusercontent.com/gojimmypi/ESP32/master/images/myESP32%20DevKitC%20pinout.png)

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
Serial.print("just print...");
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

```
include <WiFi.h>
```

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
```
#include <BluetoothSerial.h>
```

Khởi chạy bluetooth và cho phép các thiết bị kết nối tới ESP32:
```
BluetoothSerial BT;
BT.begin("My ESP Board")
```

Sử dụng như một cổng serial:
```
if (Serial.available())
Serial.print(Serial.read())
```

Để giao tiếp và thử nghiệm với bluetooth thì chỉ cần kết nối bluetooth tới 'My ESP Board' và mở terminal trên cổng COM/tty tương ứng.
Cũng có thể sử dụng ứng dụng cho Android: <https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal>
Đây là Bluetooth cổ điển với tốc độ truyền dữ liệu cao.
Bluetooth Low Energy cần phải ghép nối và chạy dạng server, mã ví du như sau:
```
```

## Hiển thị trên màn hình monochrome (u8g2)
```
#include <U8g2lib.h>
```
Cấu hình kết nối tới màn hình cho U8g2 khá là đơn giản, chỉ cần khai báo:
- Model màn hình
- Độ phân giải WxH
- Hãng sản xuất (để NONAME nếu không chắc)
- Số bit màu (1, 2)
- Chế độ kết nối (Software hoặc Hardware, Hardware thì cần <Wire.h>)
- Giao thức kết nối
- Pin nào kết nối vào màn hình
Màn hình SH1106 và SSD1306 thì cần 2 pin kết nối nguồn 3.3v, 2 pin kết nối tới pin có hỗ trợ I2C của mạch

VD:
- mạch điều khiển OLED SSD1306
- 128X64 pixels
- NONAME (mặc định)
- 1 (monochrome)
- HW (SW khá là chậm, chỉ dùng SW nếu mạch không hỗ trợ giao thức I2C của SSD1306)
- 22 (pin I2C SDA), 21 (pin I2C SCL) (địa chỉ 2 pin kết nối tới SSD1306)
```
U8G2_SSD1306_128X64_NONAME_1_HW_I2C u8g2(U8G2_R0, 22, 21);
void setup() {
    u8g2.begin();
}
// In ra 1 dòng chữ 'Hello World!'
void loop() {
    u8g2.firstPage();
    do {
        u8g2.setFont(u8x8_font_chroma48medium8_r);
        u8g2drawString(0,0,"Hello World!");
    } while(u8g2.nextPage());
}
```

## Sử dụng cảm biển cảm ứng tích hợp của ESP32 (internal touch sensor)

ESP32 có tích hợp 10 pin sử dụng cho cảm biến cảm ứng điện dung tích hợp trên mạch.
Chỉ cần chạm tay vào các pin này, hoặc chạm vào bề mặt cảm ứng nối với pin đó là có thể gửi tín hiệu cảm ứng tới mạch.

```
// T0 là GPIO04
// Đánh số từ T0 đến T9
byte val = touchRead(T0);
if ((50 - val) > 0)
  Serial.println("Touch detected");
```


-------------------------------------------------------------------------------------------------------
