# Pillsense Cup (ESP32-C3 SuperMini)

โปรเจกต์ระบบแจ้งเตือนการกินยาและดื่มน้ำสำหรับ **Pillsense Cup** พัฒนาบนบอร์ด **ESP32-C3 SuperMini** รองรับการตั้งค่า Wi-Fi ผ่าน BLE, ดึงเวลา NTP, หน้าเว็บควบคุมสถานะ, จอ OLED 1.3 นิ้ว (SH1106), โมดูลเสียง DFPlayer Mini และไฟ RGB LED

## การตั้งค่าใน Arduino IDE
- **Board:** ESP32C3 Dev Module
- **USB CDC On Boot:** `Enabled`
- **Partition Scheme:** `Huge APP (3MB No OTA/1MB SPIFFS)`

## ผังพินฮาร์ดแวร์
- **I2C OLED (SDA / SCL):** `GPIO 8` / `GPIO 9`
- **Reed Switch (เช้า / กลางวัน / เย็น):** `GPIO 2` / `GPIO 3` / `GPIO 4` (แนะนำ Pull-down `10kΩ` ลง `GND`)
- **DFPlayer Mini TX:** `GPIO 5` (ต่อผ่านตัวต้านทาน `1kΩ` ไปยังขา `RX` ของ DFPlayer)
- **RGB LED (R / G / B):** `GPIO 6` / `GPIO 7` / `GPIO 10`
