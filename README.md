# BadmintonFootwalk

Hệ thống thiết bị luyện tập phản xạ và di chuyển bước chân cầu lông (Badminton Footwork Trainer) sử dụng vi điều khiển **STM32F030F4P6** và kết nối không dây **nRF24L01**.

![MCU](https://img.shields.io/badge/MCU-STM32F030F4P6-03234B?logo=stmicroelectronics)
![Core](https://img.shields.io/badge/Core-ARM%20Cortex--M0%20%40%2048MHz-0091BD)
![Framework](https://img.shields.io/badge/HAL-STM32CubeF0-blue)
![Language](https://img.shields.io/badge/Language-C-A8B9CC?logo=c)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-green)

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Tính năng chính](#tính-năng-chính)
- [Phần cứng & Sơ đồ chân](#phần-cứng--sơ-đồ-chân)
- [Kiến trúc & Cấu trúc thư mục](#kiến-trúc--cấu-trúc-thư-mục)
- [Hướng dẫn Build & Nạp firmware](#hướng-dẫn-build--nạp-firmware)
- [Tài liệu tham khảo](#tài-liệu-tham-khảo)

---

## Tổng quan

**BadmintonFootwalk** là hệ thống luyện phản xạ cầu lông theo mô hình **1 Master – tối đa 6 Slave**:

- **Master board** cho phép người tập chọn các vị trí cần luyện, tùy chỉnh tốc độ chuyển bước và tổng thời gian bài tập thông qua núm xoay (ADC), nút bấm và màn hình LED 7 đoạn (TM1637).
- Trong khi tập, Master phát lệnh kích hoạt ngẫu nhiên các vị trí qua sóng RF **2.4 GHz (nRF24L01)**, phát còi báo hiệu và thu nhận tín hiệu phản hồi từ các Slave.

> **Lưu ý thiết kế:** Dự án không sử dụng soft PWM hay hiệu ứng fade LED; LED hoạt động theo chế độ bật/tắt (hoặc độ sáng chung của TM1637) nhằm tối ưu tài nguyên cho STM32F030F4P6 (16 KB Flash / 4 KB RAM).

---

## Tính năng chính

- **Cài đặt linh hoạt:**
  - Chỉnh tốc độ bước (20 mức, từ `0.5 s` đến `10 s`) và thời gian luyện tập (59 mức, từ `10 s` đến `300 s`) bằng biến trở (ADC 12-bit).
  - Chọn bật/tắt tự do các vị trí luyện tập.
- **Hiển thị & Điều khiển qua TM1637:**
  - Điều khiển LED 7 đoạn 4 chữ số, LED chỉ thị vị trí và quét phím (có chống rung) thông qua giao thức bit-bang Open-Drain dùng `TIM17`.
- **Kết nối không dây nRF24L01 (SPI1 – 6 Mbps):**
  - Kiến trúc Master–Slave (tối đa 6 node), sử dụng Dynamic Payload, Auto-ACK + ACK Payload và cơ chế phát hiện node offline.
- **Debug qua UART (USART1 + DMA):**
  - Hỗ trợ truyền log không chặn và nhận lệnh debug qua giao diện serial.

---

## Phần cứng & Sơ đồ chân

### Thông số MCU & Hệ thống

| Hạng mục | Thông số |
|---|---|
| **Vi điều khiển** | STM32F030F4P6 (ARM Cortex-M0, TSSOP-20) |
| **Bộ nhớ** | 16 KB Flash / 4 KB SRAM |
| **Clock hệ thống** | HSI 8 MHz → PLL ×12 = **48 MHz** (`HCLK = PCLK1 = 48 MHz`, Flash Latency 1) |
| **HAL Timebase** | `TIM1` (1 kHz / 1 ms tick) |
| **Timers** | `TIM16` (1 kHz scheduler), `TIM17` (1 MHz free-running cho delay µs) |
| **Giao tiếp RF** | nRF24L01 qua `SPI1` (Mode 0, 8-bit MSB, Prescaler 8 → 6 Mbps, NSS Software) |
| **Hiển thị** | Module TM1637 (bit-bang Open-Drain + Pull-up) |
| **Debug Serial** | `USART1` (DMA1_Ch2 TX Normal, DMA1_Ch3 RX Circular) |

### Bảng phân chân hiện tại (theo `firmware/BadmintonFootwalk.ioc`)

| Chân | Nhãn (User Label) | Chức năng | Cấu hình |
|---|---|---|---|
| `PA0` | – | `ADC_IN0` (Núm chỉnh tốc độ / thời gian) | Analog, 12-bit |
| `PA1` | `TM_CLK` | TM1637 Clock | Output Open-Drain, Pull-up |
| `PA2` | `TM_DIO` | TM1637 Data I/O | Output Open-Drain, Pull-up |
| `PA3` | `RF_CE` | nRF24L01 Chip Enable | Output Push-Pull |
| `PA4` | `RF_CS` | nRF24L01 Chip Select (CSN) | Output Push-Pull |
| `PA5` | – | `SPI1_SCK` | AF0, High Speed |
| `PA6` | – | `SPI1_MISO` | AF0 |
| `PA7` | – | `SPI1_MOSI` | AF0, High Speed |
| `PA9` | – | `USART1_TX` | AF1, High Speed |
| `PA10` | – | `USART1_RX` | AF1, High Speed |
| `PB1` | `BUZZER` | Còi báo hiệu | Output Push-Pull |
| `PF0` | `START` | Nút nhấn Start / Stop | Input |
| `PF1` | `MODE` | Nút nhấn chuyển Mode | Input |

> Chi tiết kỹ thuật phần cứng và các mục cần đối chiếu với mạch thực tế xem thêm tại [`firmware/README.md`](firmware/README.md) và bản vẽ PCB tại [`hardware/BadmintonBoard_Preview_2018-10-07.PDF`](hardware/BadmintonBoard_Preview_2018-10-07.PDF).

---

## Kiến trúc & Cấu trúc thư mục

Firmware được phân tầng rõ ràng nhằm tách biệt logic ứng dụng khỏi phần cứng:

```mermaid
flowchart TD
    APP["App Layer (app, net_proto)<br/>Logic luyện tập & giao thức mạng — không gọi trực tiếp HAL"]
    BSP["BSP Layer (firmware/Bsp/)<br/>Driver thiết bị: tm1637, led7, led, uart/log, nrf24, button, buzzer"]
    CORE["Core & Drivers (firmware/Core/, firmware/Drivers/)<br/>Khởi tạo ngoại vi CubeMX, ISR, STM32F0xx HAL & CMSIS"]
    HW["Phần cứng STM32F030F4P6<br/>TM1637, nRF24L01, ADC, Buttons, Buzzer, USART1"]

    APP --> BSP --> CORE --> HW
```

### Cấu trúc repository

```text
BadmintonFootwalk/
├── document/                   # Datasheet MCU, TM1637 và STM32F030 Reference Manual
├── hardware/                   # Bản vẽ xem trước mạch phần cứng (PDF)
├── firmware/                   # Project STM32CubeIDE
│   ├── Core/                   # Mã sinh tự động từ CubeMX (main.c, ngoại vi, ISR, startup)
│   ├── Bsp/                    # Board Support Package (Inc/, Src/)
│   ├── Drivers/                # STM32F0xx HAL Driver & CMSIS
│   ├── docs/                   # Tài liệu kế hoạch triển khai (plan.md)
│   ├── BadmintonFootwalk.ioc   # Cấu hình phần cứng STM32CubeMX
│   ├── STM32F030F4PX_FLASH.ld  # Linker script (16 KB Flash / 4 KB RAM)
│   ├── README.md               # Đặc tả kỹ thuật chi tiết phần firmware
│   ├── CLAUDE.md               # Quy ước code & hướng dẫn kỹ thuật (Tiếng Việt)
│   └── CLAUDE_EN.md            # Quy ước code & hướng dẫn kỹ thuật (Tiếng Anh)
├── .gitignore
└── README.md
```

---

## Hướng dẫn Build & Nạp firmware

### Yêu cầu môi trường

- **STM32CubeIDE** (tích hợp sẵn `arm-none-eabi-gcc` và STM32CubeMX)
- Mạch nạp **ST-Link V2** (giao tiếp SWD)
- Mạch chuyển đổi **USB-UART (mức 3.3 V)** nếu cần xem log debug

### Các bước thực hiện

1. **Clone repository:**
   ```bash
   git clone git@github.com:lamxuanhung/BadmintonFootwalk.git
   cd BadmintonFootwalk
   ```
2. **Import project vào STM32CubeIDE:**
   - Mở STM32CubeIDE → chọn **File → Open Projects from File System...**
   - Chọn thư mục `firmware/` và nhấn **Finish**.
3. **Biên dịch (Build):**
   - Chọn cấu hình **Debug** hoặc **Release** (ưu tiên `-Os` để đảm bảo vừa bộ nhớ 16 KB Flash).
   - Nhấn **Build Project** (`Ctrl + B`). Tệp đầu ra (`.elf`, `.map`, `.list`) được tạo trong `firmware/Debug/` hoặc `firmware/Release/`.
   - Kiểm tra dung lượng Flash/RAM bằng cửa sổ **Build Analyzer** trong STM32CubeIDE.
4. **Nạp & Debug:**
   - Kết nối ST-Link với board STM32F030F4P6 (SWDIO, SWCLK, GND, 3.3V).
   - Nhấn **Run** hoặc **Debug** trong STM32CubeIDE để nạp firmware.

---

## Tài liệu tham khảo

- Đặc tả kỹ thuật Firmware: [`firmware/README.md`](firmware/README.md)
- Kế hoạch triển khai chi tiết: [`firmware/docs/plan.md`](firmware/docs/plan.md)
- Hướng dẫn & quy ước kỹ thuật: [`firmware/CLAUDE.md`](firmware/CLAUDE.md) | [`firmware/CLAUDE_EN.md`](firmware/CLAUDE_EN.md)
- Datasheet & Reference Manual:
  - [`document/Datasheet_STM32F030F4P6.pdf`](document/Datasheet_STM32F030F4P6.pdf)
  - [`document/Stm32F030_ReferenceManual.pdf`](document/Stm32F030_ReferenceManual.pdf)
  - [`document/Datasheet_TM1637.pdf`](document/Datasheet_TM1637.pdf)
- Thiết kế phần cứng: [`hardware/BadmintonBoard_Preview_2018-10-07.PDF`](hardware/BadmintonBoard_Preview_2018-10-07.PDF)
