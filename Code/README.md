**Arduino IDE board** · Select **WEMOS D1 MINI ESP32** for the D1 mini ESP32 hardware used by these sketches. Open the example sketch and select the connected port.

<!-- ditronix-code-index -->
## Example index

\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\n\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\nRead the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **IPEM Power and Energy Monitor**. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ipem/) · [GitHub Wiki](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki/Updates) · [Discussions](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

### Metering and calibration

| Example or folder | What it provides |
| --- | --- |
| [IPEM-1 Test Code DCV IN Voltage](IPEM-1_Test_Code_DCV_IN_Voltage/) | Read and report the scaled DC voltage input. |
| [IPEM 1 Test Code ATM90E32 ATM90E36](IPEM_1_Test_Code_ATM90E32_ATM90E36/) | Exercise the named ATM90-series metering chip and inspect its measurements. |
| [IPEM 1 Test Code CT4 Clamp](IPEM_1_Test_Code_CT4_Clamp/) | Read a current-transformer input and inspect the measured values. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [IPEM-1 Test Code NTC Temperature](IPEM-1_Test_Code_NTC_Temperature/) | Read and calculate temperature from the NTC input. |
| [IPEM-1 Test Code RGB LED](IPEM-1_Test_Code_RGB_LED/) | Exercise the addressable RGB LED output. |
| [IPEM-1 Test Code User Button](IPEM-1_Test_Code_User_Button/) | Observe the user-button input and its reported state. |
| [IPEM 1 Test Code I2C Scanner EEPROM](IPEM_1_Test_Code_I2C_Scanner_EEPROM/) | Scan the I²C bus and check the EEPROM example for stored data operations. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [IPEM-1 Test Code Wifi](IPEM-1_Test_Code_Wifi/) | Scan for nearby Wi-Fi networks and report them to serial. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [IPEM-1 Test Code OLED](IPEM-1_Test_Code_OLED/) | Exercise the OLED display and verify the output shown. |

### Integrations and applications

| Example or folder | What it provides |
| --- | --- |
| [Home Assistant](Home%20Assistant/) | Home Assistant and ESPHome configuration or component examples for this board. |
<!-- /ditronix-code-index -->

**IPEM ESP32 ATM90E32 ATM90E36 IoT Power Energy Monitor**

------------

**NEW FIRMWARE**: [**FliX**](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware) is an Integrated Firmware for DitroniX Power Energy Monitor SDK Boards

This folder contains IPEM Example Source Code.

The main develpment code is https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code/IPEM_1_Test_Code_ATM90E32_ATM90E36

  Remember!
  - Set the BOARD to ESP32, 'WEMOS D1 MINI ESP32' DEV Module (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash.  It will take Power from the USB 5V.
  
  Note: In the default state, upon first power up and during reset, the Green LED may be partially lit. Once programmed and the GPIO defined, the Green LED will go off after power up.

  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Code documentation](https://ditronix.github.io/code/IPEM-IoT-Power-Energy-Monitor/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── Home Assistant/
├── IPEM_1_Test_Code_ATM90E32_ATM90E36/
├── IPEM_1_Test_Code_CT4_Clamp/
├── IPEM_1_Test_Code_I2C_Scanner_EEPROM/
├── IPEM-1_Test_Code_DCV_IN_Voltage/
├── IPEM-1_Test_Code_NTC_Temperature/
├── IPEM-1_Test_Code_OLED/
├── IPEM-1_Test_Code_RGB_LED/
├── IPEM-1_Test_Code_User_Button/
├── IPEM-1_Test_Code_Wifi/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── Home Assistant/
├── IPEM_1_Test_Code_ATM90E32_ATM90E36/
├── IPEM_1_Test_Code_CT4_Clamp/
├── IPEM_1_Test_Code_I2C_Scanner_EEPROM/
├── IPEM-1_Test_Code_DCV_IN_Voltage/
├── IPEM-1_Test_Code_NTC_Temperature/
├── IPEM-1_Test_Code_OLED/
├── IPEM-1_Test_Code_RGB_LED/
├── IPEM-1_Test_Code_User_Button/
├── IPEM-1_Test_Code_Wifi/
```
