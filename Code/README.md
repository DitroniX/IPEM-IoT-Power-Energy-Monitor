<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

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


## **Further Information**

Additional information, and other technical details on this project, may be found in the related repository pages.

**Repository Folders**

 - **Code** *(Code examples for Arduino  IDE and PlatformIO)*
 -  **Datasheets and Information** *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*
 - **Certification** *(Related Repository Project or Part, Certification Information)*

**Repository Tabs**

 - **Wiki** *(Related Repository Wiki pages and Technical User Information)*
 - **Discussions** *(Related Repository User Discussion Forum)*
 - **Issues** *(Related Repository Technical Issues and Fixes)*

***

We value our Customers, Users of our designs and STEM Communities, all over the World . Should you have any other questions, or feedback to share to others, please feel free to:

* Visit the related [Project](https://github.com/DitroniX?tab=repositories) *plus the related* **Discussions** and **Wiki** Pages.  See tab in each separate repository.
* **Project Community Information** can be found at https://www.hackster.io/DitroniX
* [DitroniX.net Website - Contact Us](https://ditronix.net/contact/)
* **Twitter**: [https://twitter.com/DitroniX](https://twitter.com/DitroniX)
* [Supporting the STEM Projects - BuyMeACoffee](https://www.buymeacoffee.com/DitroniX)
*  **LinkedIN**: [https://www.linkedin.com/in/g8puo/](https://www.linkedin.com/in/g8puo/)

***Dave Williams, Maidstone, UK.***

Electronics Engineer | Software Developer | R&D Support | RF Engineering | Product Certification and Testing | STEM Ambassador

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

![DitroniX Supporting STEM](https://hackster.imgix.net/uploads/attachments/1606838/stem_ambassador_-_100_volunteer_badge_edxfxlrfbc1_bjdqharfoe1_xbqi2KUcri.png?auto=compress%2Cformat&w=540&fit=max)
