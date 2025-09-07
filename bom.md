# Bill of Materials (BOM) for Wireless Speaker using ESP32

## 1. Core Components


| Item No. | Component          | Description / Specification         | Quantity | Reference Designator | link                                | price   |
| -------- | ------------------ | ----------------------------------- | -------- | -------------------- | ----------------------------------- | ------- |
| 1        | ESP32 Module       | ESP32-S3, WiFi + Bluetooth SoC      | 1        | U1                   | https://tk.tokopedia.com/ZSAKe9yC9/ | 110.000 |
| 1a       | Module RF 2.4Ghz   | Module NRF                          | 1        | U1A                  | https://tk.tokopedia.com/ZSAK89kgw/ | 26.000  |
| 2        | Audio Codec IC     | I2S DAC (e.g., ES8388 / MAX98357A)  | 1        | U2                   | https://tk.tokopedia.com/ZSAKdudhy/ | 13.900  |
| 3        | Power Amplifier IC | Class D, 5W–10W, 4Ω Speaker Support | 1        | U3                   | https://tk.tokopedia.com/ZSAKd7JYY/ | 7.050   |
| 4        | Speaker Driver     | 4Ω, 5W–10W Full Range Speaker       | 1–2      | SPK1, SPK2           | https://tk.tokopedia.com/ZSAKd9Jqg/ | 39.000  |

## 2. Power Supply


| Item No. | Component         | Description / Specification      | Quantity | Reference Designator | link                                | price  |
| -------- | ----------------- | -------------------------------- | -------- | -------------------- | ----------------------------------- | ------ |
| 5        | Li-Ion Battery    | 3.7V, 2200 mAh                   | 1        | BAT1                 | https://tk.tokopedia.com/ZSAKd3scn/ | 42.000 |
| 7        | Charging IC       | TP4056                           | 1        | U4                   | https://tk.tokopedia.com/ZSAKRsc1p/ | 2.400  |

## 3. Connectivity & Interfaces


| Item No. | Component             | Description / Specification                     | Quantity | Reference Designator | link                                | price  |
| -------- | --------------------- | ----------------------------------------------- | -------- | -------------------- | ----------------------------------- | ------ |
| 10       | Rotary Encoder Switch | Tactile switches for control (Play/Pause, Vol+) | 3–5      | SW1–SW5              | https://tk.tokopedia.com/ZSAKemNBo/ | 6.900  |
| 11       | Status LED            | RGB LED for status indication                   | 1        | D1                   |                                     | 500    |
| 11       | LCD TFT               | Display                                         | 1        | LCD                  | https://tk.tokopedia.com/ZSAK88f3o/ | 59.900 |
| 11       | Push Button           | Power Button                                    | 1        | BTN                  |                                     | 500    |

## 4. Passive Components  


| Item No. | Component            | Description / Specification                 | Quantity | Reference Designator |
| -------- | -------------------- | ------------------------------------------- | -------- | -------------------- |


## 5. Mechanical & Enclosure


| Item No. | Component               | Description / Specification             | Quantity | Reference Designator |
| -------- | ----------------------- | --------------------------------------- | -------- | -------------------- |
| 16       | Enclosure               | ABS/Aluminum housing with speaker grill | 1        | ENC1                 |
| 17       | Mounting Hardware       | Screws, standoffs, spacers              | As req.  | -                    |
| 18       | Heat Sink (if required) | For amplifier IC                        | 1        | HS1                  |

---

## Notes

- ESP32 handles wireless communication (WiFi & Bluetooth).
- External DAC ensures higher audio quality compared to ESP32 internal DAC.
- Power amplifier drives the speaker.
- Optional features: OLED display, microphone for voice assistant, SD card slot for offline playback.
