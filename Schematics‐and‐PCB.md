The **nRFBOX** custom PCB is designed for efficiency and ease of manufacturing, with upgrades based on feedback from **nRFBOX v2**. Highlights include an SD card slot and optimized component placement. 🛠️


## 📺 OLED Display - Connections to ESP32
- **0.96-inch OLED Display**: 128x64 pixel, low-power screen for real-time data visualization.

![export (3)](https://github.com/user-attachments/assets/38d25eb5-5de4-4185-ad2f-f5da30a6fd31)


## ⌨ Push Buttons - Connections to ESP32
- **Push Buttons**: Navigate menus and control the nRFBOX with ease.

![export (1)](https://github.com/user-attachments/assets/5572cd4a-5a8c-4cd3-84d8-f32792727bc2)


## 💾 SD Card - Connections to ESP32
- **SD Card Slot**: Interfaced with the ESP32 via SPI for storing signals, logs, and firmware files.

![image](https://github.com/user-attachments/assets/426ed6a4-c4c7-4e62-9fd4-e20b48e93400)



## 📡 NRF24 Modules - Connections to ESP32
- **3 x NRF24 Modules**: Connected to the ESP32 for 2.4GHz operations (scanning, jamming, etc.). Each module uses SPI pins for communication.

![nrfbox-nrf24](https://github.com/user-attachments/assets/bc9248e1-1212-4e85-9455-86c3389dfed0)



# 

> [!NOTE]
> - **Schematic**: Find the full schematic in the [nRFBOX GitHub repository](https://github.com/cifertech/nRFBOX). It details connections for the ESP32, NRF24 Gtmini, OLED, SD card module, and more.
> - **PCB Design**: PCB files (Gerber, BOM, and pick-and-place) are available in the repository for manufacturing your own boards.

# 

> [!TIP]
> For extended range, use an NRF24 module with an LNA and connect a compatible antenna to the antenna connector. 📡

# 

> [!IMPORTANT]
> Exact pin assignments (e.g., SPI MOSI, MISO, SCK) depend on the firmware configuration. Check the repository’s schematic files or source code for precise mappings.