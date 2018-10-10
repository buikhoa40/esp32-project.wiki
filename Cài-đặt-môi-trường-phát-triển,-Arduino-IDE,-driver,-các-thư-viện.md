## Cài đặt Arduino IDE
Cần có Java Runtime Environment để sử dụng:
* Với Windows & Mac: https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html
& Với Ubuntu:         apt install default-jre  (OpenJDK)
Tải về:
* https://www.arduino.cc/en/Main/Software

![Arduino IDE](https://hackster.imgix.net/uploads/image/file/128502/arduinoide_freertos.png?auto=compress%2Cformat&w=1280&h=960&fit=max)

## Cài đặt driver USB serial (chỉ Windows & Mac)
* CP2102:  https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* CH340G:  https://sparks.gogo.co.nz/ch340.html
* FTDI:    https://www.ftdichip.com/FTDrivers.htm

## Cài đặt plugin cho các bo mạch ESP32 bằng Boards Manager:
Thêm 'https://dl.espressif.com/dl/package_esp32_index.json' vô 'Additional Board Manager URLs' trong cửa sổ 'Preferences' của Arduino IDE
Trong mục 'Tools' _->_ 'Board' _->_ 'Boards Manager', tìm ESP32 và nhấp 'Install'

## Cài đặt thư viện U8g2 (để kết nối và hiển thị trên các màn hình dạng monochrome):
Đơn giản chỉ cần nhấp vô mục 'Sketch' _->_ 'Include Library' _->_ 'Manage Libraries', tìm u8g2 và nhấp 'Install'

##

