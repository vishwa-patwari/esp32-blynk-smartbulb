# ESP32 Smart Bulb Control with Blynk

This project demonstrates how to control a **9W AC bulb** (or any other appliance) connected via a **relay module** to an **ESP32**, using the **Blynk IoT platform**. With this setup, you can switch your bulb ON/OFF remotely from the **Blynk mobile app** (Android/iOS) over WiFi.

---

## 🚀 Features

* Control a **9W bulb** (or any appliance up to relay rating) from Blynk App.
* Works on **ESP32 WiFi**.
* Safe switching using a **relay module**.
* Easily expandable to multiple relays/appliances.

---

## 🛠 Hardware Required

* ESP32 Development Board
* Relay module (5V compatible with ESP32)
* 9W AC bulb with holder & wires
* Jumper wires
* Breadboard (optional)
* WiFi connection

⚠️ **Note:** Be careful while handling 230V AC. Make all AC connections safely and keep them insulated.

---

## 📲 Software Required

* [Arduino IDE](https://www.arduino.cc/en/software)
* [Blynk IoT App](https://blynk.io/) (Android/iOS)
* ESP32 board support installed in Arduino IDE
* Blynk Library installed in Arduino IDE

---

## ⚙️ Circuit Connection

| ESP32 Pin | Device       |
| --------- | ------------ |
| GPIO 2    | Relay IN pin |
| 3.3V      | Relay VCC    |
| GND       | Relay GND    |

Relay Output side (AC):

* **COM → AC Live input**
* **NO → Bulb Live wire**
* **Neutral directly → Bulb Neutral**

When relay switches ON, the 9W bulb gets AC supply and lights up.

---

## 💻 Code Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/esp32-blynk-smartbulb.git
   cd esp32-blynk-smartbulb
   ```
2. Open the code in **Arduino IDE**.
3. Replace the following with your credentials:

   ```cpp
   #define BLYNK_TEMPLATE_ID "Your_Template_ID"
   #define BLYNK_TEMPLATE_NAME "Your_Template_Name"
   #define BLYNK_AUTH_TOKEN "Your_Auth_Token"

   char ssid[] = "Your_WiFi_Name";
   char pass[] = "Your_WiFi_Password";
   ```
4. Select the correct board in **Tools → Board → ESP32 Dev Module**.
5. Upload the code to ESP32.
6. Open **Blynk App**, add a button widget, link it to **Digital Pin D2**, and control your 9W bulb remotely.

---

## 📷 Demo

### Circuit Diagram

<img width="656" height="771" alt="image" src="https://github.com/user-attachments/assets/232d45da-14ee-4810-b4d0-974c7cb16517" />


### Video Demo



---

https://github.com/user-attachments/assets/094e4cda-016e-4e16-b857-702e63c53747



## 📝 License

This project is licensed under the MIT License – feel free to use and modify it.

---

