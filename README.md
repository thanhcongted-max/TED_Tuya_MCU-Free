# TED Tuya MCU

[Tiếng Việt](README.md)

![Tong quan TED Tuya MCU](49ef4d35-0d19-4cb4-ab89-7e32a3559645.png)

TED Tuya MCU là tài liệu và thư viện hỗ trợ phát triển thiết bị IoT bằng vi điều khiển Arduino kết nối với hệ sinh thái Tuya.

Được phát triển bởi ThanhCongTED, dự án hướng đến việc giúp lập trình viên Arduino xây dựng, điều khiển và giám sát thiết bị thông minh một cách đơn giản, có thể tùy chỉnh và dễ mở rộng.

## Đối tượng hỗ trợ

| Vi điều khiển | Trạng thái | Ghi chú |
| :--- | :---: | :--- |
| Arduino Nano (ATmega328P) | Được đề xuất cho ví dụ | Kết nối UART với module Tuya hoặc gateway |
| Arduino UNO (ATmega328P) | Hỗ trợ | Tương thích với Arduino IDE |
| Arduino Mega | Hỗ trợ | Phù hợp với hệ thống cần nhiều chân I/O |
| ESP32 | Hỗ trợ tùy nền tảng | Có thể đóng vai trò gateway Wi-Fi hoặc MCU chính |

## Tính năng

- Điều khiển thiết bị tương thích Tuya thông qua vi điều khiển Arduino.
- Giao tiếp UART với module Tuya hoặc bộ gateway.
- Hỗ trợ đọc trạng thái cảm biến và điều khiển relay, LED, motor hoặc thiết bị ngoại vi.
- Phân lớp logic ứng dụng, giao tiếp đám mây và phần cứng để dễ bảo trì.
- Dễ mở rộng thêm nút bấm, cảm biến, màn hình và các thiết bị ngoại vi I/O.
- Thân thiện với Arduino IDE và nạp firmware qua cổng USB.

## Ví dụ phần cứng

Ví dụ dưới đây dùng Arduino Nano làm MCU điều khiển thiết bị ngoại vi và kết nối UART với module Tuya hoặc gateway hỗ trợ giao thức Tuya:

![Arduino kết nối Tuya](912726439_4302367566566877_5765896727592857954_n.jpg)

```text
Arduino Nano       Module Tuya/Gateway
+5V       ------>  VCC
GND       ------>  GND
D10 (TX)  ------>  RX
D11 (RX)  ------>  TX
```

> Với module cấp 3.3V, không áp mức 5V trực tiếp lên chân UART. Cần kiểm tra tài liệu của module và sử dụng điều kiện chia áp hoặc bộ chuyển mức nếu cần.

### Sơ đồ khái quát

```text
Điện thoại / Tuya Smart hoặc Smart Life
                 |
                 | Wi-Fi / Internet
                 v
       Module Tuya / Gateway
                 |
                 | UART
                 v
         Arduino Nano / MCU
                 |
       Relay, LED, cảm biến, I/O
```

## Cài đặt

### Cài đặt Arduino IDE

![Arduino IDE](Arduino.png)

1. Tải và cài đặt [Arduino IDE](https://www.arduino.cc/en/software) phiên bản 2.0 hoặc mới hơn.
2. Mở Arduino IDE, chọn board và cổng nạp:
   - Board: `Arduino Nano` hoặc board Arduino đang sử dụng.
   - Processor: `ATmega328P` (đối với Arduino Nano/UNO).
   - Port: cổng COM tương ứng trên máy tính.

### Cài đặt thư viện TED_Tuya_MCU

Có thể cài thư viện bằng Arduino IDE theo hai cách sau.

#### Cách 1: Cài bằng file ZIP

1. Tải thư viện tại:
   [MCU_TED_TUYA.zip](https://github.com/thanhcongted-max/TED_Tuya_MCU-Free/releases/download/V1.1.0/MCU_TED_TUYA.zip)
2. Mở Arduino IDE.
3. Chọn **Sketch → Include Library → Add .ZIP Library...**
4. Chọn file `MCU_TED_TUYA.zip` vừa tải và nhấn **Open**.
5. Khởi động lại Arduino IDE sau khi cài đặt.
6. Kiểm tra thư viện trong **Sketch → Include Library → TED_Tuya_MCU**.

#### Cách 2: Cài thủ công

1. Tải và giải nén `MCU_TED_TUYA.zip`.
2. Sao chép thư mục `TED_Tuya_MCU` vào thư mục `libraries` của Arduino:
   - Windows: `Documents\Arduino\libraries`
   - macOS: `~/Documents/Arduino/libraries`
   - Linux: `~/Arduino/libraries`
3. Khởi động lại Arduino IDE.
4. Chọn **Sketch → Include Library** và kiểm tra thư viện đã xuất hiện.

Sau khi cài đặt thư viện, mở file `.ino` ví dụ, kiểm tra chân TX/RX, baud rate và loại thiết bị, sau đó biên dịch và nạp firmware.

Trên Arduino Nano, chân nối UART có thể được cấu hình bằng `SoftwareSerial`. Khi dùng chân UART phần cứng, cổng USB nạp có thể không còn trùng với cổng giao tiếp Tuya.

## Kết nối UART

Thông số thường dùng trong ví dụ:

| Thông số | Giá trị mặc định |
| :--- | :--- |
| Baud rate | 9600 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |

![Chan module TYWE3S](TYWE3S_pinout.png)

![Chan ATmega328P](Atmega328p.png)

Baud rate thực tế phải đồng nhất giữa Arduino và module Tuya. Các thông số giao thức, DP ID và định dạng dữ liệu phụ thuộc vào firmware/module được sử dụng.

## Ví dụ logic điều khiển

```cpp
// Arduino Nano - ví dụ khung chương trình
const int RELAY_PIN = 8;

void setup() {
  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, LOW);
}

void loop() {
  // Nhận lệnh từ giao thức Tuya UART
  // Cập nhật trạng thái relay/cảm biến
  // Gửi trạng thái ngược lại module Tuya
}
```

Đây là khung cấu trúc để triển khai; logic xử lý gói dữ liệu UART cần được triển khai phù hợp với module và firmware Tuya đang dùng.

## Khuyến nghị phần cứng

- Arduino Nano: ưu tiên board có chip FT232/CH340 hoạt động ổn định trên hệ điều hành sử dụng.
- Relay: dùng relay module có opto cách ly hoặc thiết kế mạch MOSFET/relay chuyên dụng nếu tải cao.
- Dòng điện: không cấp nguồn thiết bị công suất lớn trực tiếp từ chân 5V hoặc 3.3V của board.
- GND: kết nối chung GND giữa Arduino, module Tuya và nguồn ngoại vi.
- Khởi động: bảo vệ chân I/O bằng điện trở hạn dòng với LED và thêm tụ lọc gần nguồn của module.

## Biên dịch

Trong Arduino IDE:

1. Chọn đúng board và port.
2. Kiểm tra Serial/TX/RX và chân relay/cảm biến.
3. Nhấn **Verify** để biên dịch.
4. Nhấn **Upload** để nạp firmware.

## Hỗ trợ và liên hệ

- Điện thoại/Zalo: `+84-915-898-345`
- Email: `thanhcongted.info@gmail.com`
- Website: https://thanhcongted.com

## Bản quyền

TED Tuya MCU được phát triển bởi đội ngũ kỹ sư Việt Nam, hướng tới nhu cầu và thói quen sử dụng trong thị trường nội địa.
