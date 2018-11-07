Học máy với SciKit Learn và Python và nghiên cứu dự án khoa học Human Activity Recognition của Đại học UCI
-----------------------
## Học máy

   Là việc sử dụng các thuật toán phân tích dữ liệu để tạo một mô hình phân tích giúp xử lý dữ liệu tự động mà không cần sự can thiệp của con người, ý tưởng là từ các phần mềm logic ta có thể học hỏi, xác định mẫu từ các dữ liệu phức tạp được nạp vào

## Python

   Là ngôn ngữ lập trình được sử dụng phổ biến trong khoa học dữ liệu.

## SciKit Learn

  Một thư viện Python chứa các công cụ đơn giản và hiệu quả để khai thác dữ liệu và phân tích dữ liệu phục vụ học máy

- scipy: thư viện cơ bản cho máy tính khoa học
- numpy: thư viện mảng số học đa chiều
- pandas: thư viện cấu trúc và phân tích dữ liệu
- matplotlib: thư viện lập biểu đồ 2D

SciKit có 6 chức năng chính:
- Classification (xác định loại đối tượng thuộc về loại nào)
- Regression (dự đoán thuộc tính có giá trị liên tục được liên kết với một đối tượng)
- Clustering (tự động nhóm các đối tượng tượng đồng)
- Dimensionality reduction (Giảm số lượng các biến số ngẫu nhiên)
- Model selection (so sánh, xác thức, hiệu chỉnh mô hình dữ liệu)
- Preprocessing (khai thác và tiêu chuẩn hoá dữ liệu)

-----------------------
## Dữ liệu từ MPU6050

   Accelerometer: cảm biến trả về 3 dữ liệu Ax, Ay, Az

![](https://www.bittysoftware.com/images/accelerometer_xyz.png)

   Gyroscope: cảm biến trả về 3 thông số Yaw, Pitch, Roll

![](http://i.stack.imgur.com/65EKz.png)


-----------------------
## Ứng dụng học máy để phân tích các dữ liệu từ accelerometer, gyroscope

   Đã có nhiều công trình nghiên cứu ứng dụng học máy trong việc khai thác dữ liệu từ 2 cảm biến này, và nhiều trong số đó nghiên cứu và thử nghiệm cách nhận biết hành động của con người khi mang theo smartphone hoặc đồng hồ thông minh
   Thậm chí gần trong bộ thư viện Google Play Services được cài sẵn trên Android có thêm một API tên Activity Recognition có khả năng nhận dạng 24/7 5 trạng thái khác nhau của người sử dụng và 2 trạng thái của thiết bị


-----------------------
## "Human Activity Recognition/Prediction" và "Human Activities and Postural Transitions"

Là 2 tập dữ liệu của đội nghiên cứu tại University of California, Irvine (Đại học Califorina, Irvine)

## "Fusion of Smartphone Motion Sensors for Physical Activity Recognition"

Là tập dữ liệu được ghi lại bởi nhóm nghiên cứu của Pervasive Systems Group, Đại học Twente, Hà Lan

## 
