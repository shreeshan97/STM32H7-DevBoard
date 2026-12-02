# Hardware Map — WeAct STM32H750VBT6 Custom Carrier Board

**MCU:** STM32H750VBT6 (LQFP100, 128KB internal Flash, 1MB RAM)
**Base Board:** WeAct Studio MiniSTM32H7xx Core Board
**Onboard Resources Retained:** SD Card, QSPI Flash (8MB), SPI F-RAM (FM25V05), USB OTG FS
**Onboard Resources Disabled:** TFT display (physically disconnected), DCMI camera (unused)

---

## 1. Power and Ground

| Signal | Notes |
| :--- | :--- |
| 3V3 | Logic supply (MCU, OLED, F-RAM, SD, QSPI) |
| 5V | TCAN1044A-Q1 VCC supply |
| GND | Common ground |

---

## 2. Onboard Fixed Occupancy (Do Not Reassign)

### SD Card — SDMMC1 (4-bit mode)
| MCU Pin | Signal |
| :--- | :--- |
| PC8 | SDMMC1_D0 |
| PC9 | SDMMC1_D1 |
| PC10 | SDMMC1_D2 |
| PC11 | SDMMC1_D3 |
| PC12 | SDMMC1_CK |
| PD4 | Card Detect |

### QSPI Flash — 8MB Program Storage
| MCU Pin | Signal | AF |
| :--- | :--- | :--- |
| PB2 | QUADSPI_CLK | AF9 |
| PB6 | QUADSPI_BK1_NCS | AF10 |
| PD11 | QUADSPI_BK1_IO0 | AF9 |
| PD12 | QUADSPI_BK1_IO1 | AF9 |
| PD13 | QUADSPI_BK1_IO3 | AF9 |
| PE2 | QUADSPI_BK1_IO2 | AF9 |

### SPI F-RAM — FM25V05 (64KB)
| MCU Pin | Signal |
| :--- | :--- |
| PB3 | SPI1_SCK |
| PB4 | SPI1_MISO |
| PD6 | SPI1_NSS (CS) — requires SB3 solder bridge |
| PD7 | SPI1_MOSI |

### USB OTG FS
| MCU Pin | Signal |
| :--- | :--- |
| PA11 | USB_DM |
| PA12 | USB_DP |

### Onboard User Interface
| MCU Pin | Signal |
| :--- | :--- |
| PC13 | User Key K1 |
| PE3 | User LED |

---

## 3. Custom Connectors and Interfaces

### 4-Pin Connector #1 — CAN FD 1 / UART4
| Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| 1 | GND | Ground |
| 2 | **PB9** | FDCAN1_TX / UART4_TX / TIM17_CH1 / TIM4_CH4 |
| 3 | **PB8** | FDCAN1_RX / UART4_RX / TIM16_CH1 / TIM4_CH3 |
| 4 | 3V3 | Power |

### 4-Pin Connector #2 — CAN FD 2
| Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| 1 | GND | Ground |
| 2 | **PB13** | FDCAN2_TX / UART5_TX / SPI2_SCK |
| 3 | **PB12** | FDCAN2_RX / UART5_RX / SPI2_NSS |
| 4 | 3V3 | Power |

### OLED Display — 0.91" 128×32 SSD1306 (I2C)
| OLED Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| SCL | **PB10** | I2C2_SCL |
| SDA | **PB11** | I2C2_SDA |
| VCC | 3V3 | Power |
| GND | GND | Ground |

*I2C address: 0x3C or 0x3D (verify module)*

### Status LEDs — Active HIGH
| LED | MCU Pin | GPIO Config |
| :--- | :--- | :--- |
| Red | **PD14** | Output, Push-Pull, initial Low |
| Yellow | **PD15** | Output, Push-Pull, initial Low |
| Blue | **PC7** | Output, Push-Pull, initial Low |

### 6-Pin Debug Header
| Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| 1 | GND | Ground |
| 2 | GND | Ground |
| 3 | **PE1** | GPIO (relocated from PD7) |
| 4 | **PE0** | GPIO (relocated from PB4) |
| 5 | **PD5** | USART2_TX |
| 6 | **PD3** | SPI2_SCK / USART2_CTS |

### 10-Pin IDC — SPI4 + Timers
| Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| 1 | GND | Ground |
| 2 | 3V3 | Power |
| 3 | **PE12** | SPI4_SCK (TFT disconnected to free this pin) |
| 4 | **PE6** | SPI4_MOSI |
| 5 | **PE4** | SPI4_NSS |
| 6 | **PE5** | SPI4_MISO |
| 7 | **PA1** | TIM2_CH2 / UART4_RX |
| 8 | **PA0** | TIM2_CH1 / UART4_TX |
| 9 | **PB1** | TIM3_CH4 / TIM1_CH3N |
| 10 | **PB0** | TIM3_CH3 / TIM1_CH2N |

### TCAN1044A-Q1 — CAN FD 1 Transceiver
| TCAN Pin | MCU Pin | Function |
| :--- | :--- | :--- |
| TXD (1) | **PD1** | FDCAN1_TX |
| RXD (4) | **PD0** | FDCAN1_RX |
| STB (8) | **PC6** | GPIO output (Low = Normal mode) |
| VCC | 5V | Supply |
| VIO | 3.3V | I/O level matching |
| CANH/CANL | — | Bus (120Ω termination required) |

### ST-Link VCP — USART1 Debug Serial
| Signal | MCU Pin | Function |
| :--- | :--- | :--- |
| TX | **PA9** | USART1_TX → ST-Link VCP RX |
| RX | **PA10** | USART1_RX ← ST-Link VCP TX |

### SWO — Not Available
PB3 is occupied by SPI F-RAM CLK. Use USART1 for debug output.

---

## 4. Complete MCU Pin Allocation Table

| MCU Pin | Assignment | Section |
| :--- | :--- | :--- |
| PA0 | TIM2_CH1 / UART4_TX | 10-pin IDC |
| PA1 | TIM2_CH2 / UART4_RX | 10-pin IDC |
| PA2–PA8 | **Free** | — |
| PA9 | USART1_TX | ST-Link VCP |
| PA10 | USART1_RX | ST-Link VCP |
| PA11 | USB_DM | Onboard USB |
| PA12 | USB_DP | Onboard USB |
| PB0 | TIM3_CH3 | 10-pin IDC |
| PB1 | TIM3_CH4 | 10-pin IDC |
| PB2 | QSPI_CLK | Onboard QSPI |
| PB3 | SPI F-RAM SCK | Onboard F-RAM |
| PB4 | SPI F-RAM MISO | Onboard F-RAM |
| PB5 | **Free** | — |
| PB6 | QSPI_NCS | Onboard QSPI |
| PB7 | **Free** | — |
| PB8 | FDCAN1_RX / UART4_RX | 4-pin #1 |
| PB9 | FDCAN1_TX / UART4_TX | 4-pin #1 |
| PB10 | I2C2_SCL | OLED |
| PB11 | I2C2_SDA | OLED |
| PB12 | FDCAN2_RX | 4-pin #2 |
| PB13 | FDCAN2_TX | 4-pin #2 |
| PB14 | **Free** | — |
| PB15 | **Free** | — |
| PC0–PC5 | **Free** | — |
| PC6 | TCAN1044A STB | CAN Transceiver |
| PC7 | Blue LED | LED |
| PC8 | SDMMC1_D0 | Onboard SD |
| PC9 | SDMMC1_D1 | Onboard SD |
| PC10 | SDMMC1_D2 | Onboard SD |
| PC11 | SDMMC1_D3 | Onboard SD |
| PC12 | SDMMC1_CK | Onboard SD |
| PC13 | User Key K1 | Onboard |
| PD0 | FDCAN1_RX | TCAN1044A |
| PD1 | FDCAN1_TX | TCAN1044A |
| PD2 | **Free** | — |
| PD3 | SPI2_SCK / USART2_CTS | 6-pin debug |
| PD4 | SD Card Detect | Onboard SD |
| PD5 | USART2_TX | 6-pin debug |
| PD6 | SPI F-RAM CS | Onboard F-RAM |
| PD7 | SPI F-RAM MOSI | Onboard F-RAM |
| PD8–PD10 | **Free** | — |
| PD11 | QSPI_IO0 | Onboard QSPI |
| PD12 | QSPI_IO1 | Onboard QSPI |
| PD13 | QSPI_IO3 | Onboard QSPI |
| PD14 | Red LED | LED |
| PD15 | Yellow LED | LED |
| PE0 | Debug Header (GPIO) | 6-pin debug |
| PE1 | Debug Header (GPIO) | 6-pin debug |
| PE2 | QSPI_IO2 | Onboard QSPI |
| PE3 | User LED | Onboard |
| PE4 | SPI4_NSS | 10-pin IDC |
| PE5 | SPI4_MISO | 10-pin IDC |
| PE6 | SPI4_MOSI | 10-pin IDC |
| PE7–PE11 | **Free** | — |
| PE12 | SPI4_SCK | 10-pin IDC |
| PE13–PE15 | **Free** | — |

---

## 5. Free Pins (Available for Future Expansion)

**PA2, PA3, PA4, PA5, PA6, PA7, PA8**
**PB5, PB7, PB14, PB15**
**PC0, PC1, PC2, PC3, PC4, PC5**
**PD2, PD8, PD9, PD10**
**PE7, PE8, PE9, PE10, PE11, PE13, PE14, PE15**

**Total: 28 free pins**

---

## 6. Critical Design Constraints (Acknowledged)

| # | Constraint | Impact |
| :--- | :--- | :--- |
| 1 | PB3/PB4/PD7 → SPI F-RAM | **SWO debugging unavailable**; use USART1 (PA9/PA10) for `printf` |
| 2 | PB6 → QSPI Flash NCS | **FDCAN2 cannot use PB6**; relocated to PB13/PB12 |
| 3 | PE2 → QSPI IO2 | **SPI4_SCK relocated to PE12**; onboard TFT must be physically disconnected |
| 4 | PC6, PB7, PC7 → camera pins | Camera confirmed **unused**, so these pins are safe for CAN STB, free use, and Blue LED |
| 5 | PB10/PB11 → OLED I2C2 | No other I2C pair available among free pins |
| 6 | STM32H750 has 128KB internal Flash | **Application must execute from QSPI Flash** (XIP at 0x90000000); external loader required in STM32CubeProgrammer |

---

## 7. Peripheral Summary

| Peripheral | Interface | MCU Pins |
| :--- | :--- | :--- |
| **CAN FD 1** | FDCAN1 | PD0 (RX), PD1 (TX) via TCAN1044A-Q1 |
| **CAN FD 2** | FDCAN2 | PB12 (RX), PB13 (TX) |
| **UART4** | USART/UART | PB8 (RX), PB9 (TX) — shared with FDCAN1 |
| **USART1** | Debug VCP | PA9 (TX), PA10 (RX) |
| **USART2** | Debug header | PD5 (TX), PD3 (CTS) |
| **I2C2** | OLED | PB10 (SCL), PB11 (SDA) |
| **SPI1** | F-RAM | PB3 (SCK), PB4 (MISO), PD6 (CS), PD7 (MOSI) |
| **SPI4** | 10-pin IDC | PE12 (SCK), PE4 (NSS), PE5 (MISO), PE6 (MOSI) |
| **QUADSPI** | Program Flash | PB2, PB6, PD11–PD13, PE2 |
| **SDMMC1** | SD Card | PC8–PC12, PD4 |
| **USB OTG FS** | USB-C | PA11, PA12 |
| **TIM2** | Encoder/PWM | PA0 (CH1), PA1 (CH2) |
| **TIM3** | PWM | PB0 (CH3), PB1 (CH4) |
| **TIM4** | PWM/Capture | PB8 (CH3), PB9 (CH4) — shared with FDCAN1/UART4 |

---

