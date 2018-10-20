## NTP server

Network Time Protocol là giao thức internet giúp đồng bộ thời gian từ các máy chủ thời gian thực được triển khai rộng dãi và được sử dụng trên hầu hết các hệ điều hành hiện đại.
Thư viện <Arduino.h> của ESP32 hỗ trợ sẵn hàm configTime đễ đồng bộ thời gian một cách đơn giản mỗi khi thiết bị lệch giờ so với giờ chuẩn.
Ưu điểm là độ chính xác cao nhưng lại có nhược điểm là cần kết nối internet (WiFi) và lúc khởi chạy khá chậm.

Tột số máy chủ phổ biến:
_- asia.pool.ntp.org_
_- time.nist.gov_
_- ..._

## DS1307

Là module đếm thời gian thực có tính năng tương tự như trên PC/Notebook, sử dụng thạch anh để đếm giờ và pin  CR2032 để tiếp tục đếm giờ khi thiết bị đã tắt.
DS1307 thường được cung cấp cùng 1 chip EEPROM để lưu một lượng nhỏ dữ liệu dạng NVRAM (Non-Volatile RAM), không bị mất đi khi thiết bị đã tắt.
DS1307 sử dụng kết nối I2C, cần 2 pin để truyền dữ liệu và 2 pin để cấp nguồn.

Sơ đồ:
_- GND_
_- VCC -> 3.3v_
_- SDA -> pin 16 (TX0 trên ESP32)_
_- SCL -> pin 17 (RX0 trên ESP32)_

![](https://i2.wp.com/hocarm.org/wp-content/uploads/2017/09/nodemcu-rtc.png?resize=707%2C360&ssl=1)

## DS3231

Là phiên bản nâng cấp có tính chuẩn xác cao hơn cũng sử dụng kết nối I2C của DS1307.

## Cấu hình thời gian sử dụng NTP server

Hàm configTime cần phải khai báo cả timezone, bởi vì ngày giờ trả lại từ NTP server là GMT+0

```
#include <Arduino.h>
#include <time.h>
void setup () {
//
configTime(7*3600, 0*3600, "asia.pool.ntp.org", "time.nist.gov");

}
```




