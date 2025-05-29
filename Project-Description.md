# **1. 🔍 Overview of the Project**
The Intelligent Engine Room Monitoring System (IERMS) is a cyber-physical safety system designed for marine vessels to detect critical environmental hazards in the engine room, such as flame, smoke, and abnormal temperature rises. This system combines embedded sensors, cloud-based IoT platforms, and blockchain-based smart contracts to offer real-time monitoring, immediate alerts, and immutable incident logging. IERMS helps ensure compliance with international maritime regulations including IMO and SOLAS standards, while remaining compact and cost-effective for both modern and older vessels.

# **2.  🚀 Key Features**
•     **Multi-Hazard Detection:** Detects fire, smoke, and high temperature conditions in real-time.

•     **Automated Alert System:** Uses buzzers, LEDs, and relays to trigger immediate local responses.

•     **Wi-Fi & Cloud Connectivity:** Transmits data to a mobile MQTT dashboard for real-time remote access.

•     Blockchain Logging: All incidents are securely recorded on the Ethereum blockchain via smart contracts.

•     **Compact Hardware Design:** Built using ESP8266 microcontroller, suitable for embedded ship environments.

•     **Compliance-Ready:** Aligns with SOLAS Chapter II and IMO fire safety requirements.

•     **Dashboard Visualization:** Cloud interface via IoT MQTT Panel for monitoring and analytics.


# **3. ⚙️ System Functionality**
The IERMS follows a structured decision-making process, as outlined in the flowchart, to regulate engine room conditions and respond to fire hazards.

## 🔥 Flame Detection
•     **Monitoring:** An infrared flame sensor detects light wavelengths typically emitted by flames (760–1100 nm).

•     **Control:** When flame is detected, a red LED is activated, buzzer sounds a specific tone, and relay may trigger suppression mechanisms. The event is also logged on the blockchain and shown on the MQTT dashboard.

•     **Dashboard displays:** 🔥Flame Detected!

## 💨 Smoke Detection
•     **Monitoring:** MQ-4 gas sensor detects smoke and combustible gases. Values above a set threshold indicate hazard.

•     **Control:** When smoke is detected, the relay is activated (for ventilation or alarms), buzzer plays a warning tone, and a red LED indicates emergency.
 
•     **Dashboard displays:** 💨Smoke Detected: XX%

•     The incident is also logged via smart contract.

## 🌡️ Temperature Detection
•     **Monitoring:** DS18B20 sensor provides digital temperature readings with ±0.5°C accuracy.

•     **Control:** When temperature exceeds the threshold (e.g., 45°C), red alert is triggered (LED + buzzer), and control actions like activating fans can be programmed via relay. 

•     **Dashboard displays:** 🌡️High Temperature: XX°C

•     Logged on the blockchain for traceability.


# **4. 🔩 System Components**
## Sensors
•     **Flame Sensor:** Detects light intensity of flame up to 100 cm, 60° angle.

•     **MQ-4 Smoke Sensor:** Detects methane, LNG, and other gases.

•     **DS18B20 Temperature Sensor:** Accurate air temperature monitoring.

## Actuators
•     **Passive Buzzer:** Emits alert tones for different hazards.

•     **LED Indicators:** Red LED for emergencies, blue for normal.

•     **Relay Module:** Activates external systems (e.g., alarms, fans).

## Other Components
•     **ESP8266 Microcontroller:** Core device handling sensor readings, logic processing, and communication.

•     **IoT MQTT Panel:** Mobile app dashboard for data visualization.

•     **Wi-Fi Module:** Built into ESP8266 for cloud connectivity.

•     **Smart Contract:** Ethereum-based logging of incidents.


# **5. 🎯 System Benefits**
✅    **Real-Time Safety:** Immediate detection and alert for critical hazards.

✅    **Remote Monitoring:** Cloud-based dashboard accessible from any location.

✅    **Regulatory Compliance:** Supports maritime safety rules by IMO & SOLAS.

✅    **Tamper-Proof Logging:** Smart contract ensures immutable incident records.

✅    **Cost-Effective:** Low hardware and deployment costs for widespread adoption.

✅    **Modular Design:** Easy to upgrade with additional sensors or AI algorithms.

✅    **Supports Predictive Maintenance:** Future-ready system design enables AI-based extensions.

