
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
