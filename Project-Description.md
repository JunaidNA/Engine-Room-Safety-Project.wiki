Welcome to the Engine-Room-Safety-Project wiki!

DESCRIPTION:

1. Overview
The Intelligent Engine Room Monitoring System (IERMS) is a real-time safety and automation system designed to enhance the operational efficiency and safety of engine rooms by continuously monitoring temperature, humidity, and fire hazards. The system integrates multiple sensors and actuators to ensure that environmental conditions remain within optimal limits and to prevent potential hazards such as overheating and fire outbreaks.

Key Features:
1. Automatic temperature regulation
2. Humidity control through dehumidifiers or humidifiers
3. Fire detection and suppression
4. Alert mechanisms for manual intervention
5. Real-time monitoring and response system


2. System Functionality:
The IERMS follows a structured decision-making process, as outlined in the flowchart, to regulate engine room conditions and respond to fire hazards.
Step 1: Temperature Monitoring & Control
1.	The system reads temperature sensor data.
2.	If the temperature exceeds 45°C, the system: 
•	Turns on an indicator light to signal high temperature.
•	Calculates the temperature offset to determine how much cooling adjustment is needed.
•	Changes the cooling water flow rate to bring the temperature back to normal.
3.	If the temperature is within limits, no corrective action is taken.

Step 2: Humidity Monitoring & Control
1.	The system reads data from the relative humidity (RH) sensor.
2.	Based on RH values: 
o	If RH > 70% (too high), the system activates a dehumidifier or ventilation to reduce humidity.
o	If RH < 30% (too low), the system activates a humidifier or water spray to increase humidity.
o	If RH reaches 50%, the system stops adjustments and considers conditions optimal.

Step 3: Fire Detection & Suppression
1.	The system collects data from the flame sensor.
2.	If an open flame is detected: 
•	The buzzer is activated to signal an emergency.
•	The fire suppression system is triggered to extinguish the fire.
3.	If the fire is successfully extinguished, the system stops further action.
4.	If the fire is not extinguished, a manual intervention alert is triggered for immediate human response.

3. System Components
Sensors:
1.	Temperature Sensor – Monitors overheating and regulates cooling.
2.	Flame Sensor – Detects fire and activates suppression mechanisms.
3.	Relative Humidity Sensor – Measures moisture levels for humidity control.

Actuators & Alert Mechanisms:
4.	Flashing LED – Provides a visual warning for high temperature or fire detection.
5.	Buzzer – Sounds an alarm when a fire hazard is detected.
6.	Relay Module – Controls external cooling systems, dehumidifiers, humidifiers, and fire suppression mechanisms.
7.	Push Button – Allows manual intervention if automatic fire suppression fails.

4. System Benefits
•	Fire prevention and rapid suppression
•	Temperature optimization to prevent overheating
•	Humidity control for better engine performance
•	Immediate alerts and manual override for emergencies
•	Continuous real-time monitoring of environmental conditions

REQUIRED SENSORS/ACTUATORS:
1.	Temperature Sensor
2.	Flame Sensor
3.	Relative Humidity Sensor
4.	Flashing LED
5.	Buzzer
6.	Relay Module
7.	Push Button
