## Smart Vehicle Accident Alert System (2022)

**Academic Project | B.Tech | Embedded Systems & IoT**

---

### Project Overview
The Smart Vehicle Accident Alert System is designed to automatically detect road accidents and instantly notify emergency contacts, hospitals, and authorities with accurate location details. The system aims to reduce emergency response time and improve survival rates by enabling faster medical assistance during accidents.

This project was developed as part of the B.Tech curriculum in 2022 and demonstrates the practical application of embedded systems, sensor integration, wireless communication, and real-time alert mechanisms.

---

### Problem Statement
Road accidents often result in severe injuries or fatalities due to delayed medical assistance. In many cases, accident locations are unknown or reported late, causing critical delays in emergency response. The objective of this project is to design an automated system that detects vehicle accidents and immediately sends alerts with precise location information to predefined emergency contacts.

---

###  System Architecture & Methodology
The system follows a sensor-driven and communication-based architecture:

1. **Accident Detection**
   - A vibration sensor detects sudden impact or collision.
   - A MEMS sensor detects abnormal vehicle tilt or rollover conditions.
   - Threshold values are set to distinguish between normal vibrations and accidents.

2. **Location Tracking**
   - A GPS module continuously captures real-time latitude and longitude.
   - Location data is processed and formatted for transmission.

3. **Alert Communication**
   - A GSM module sends automated SMS alerts containing accident location details.
   - Alerts are sent to emergency contacts, hospitals, and authorities.

4. **User Interface & Control**
   - An LCD display provides real-time system status updates.
   - A manual reset switch allows alert cancellation in case of false detection.

---

###  Key Features
- Automatic accident detection using vibration and MEMS sensors
- Real-time GPS-based location tracking
- Emergency SMS alerts via GSM network
- Reduced emergency response time
- Manual override to prevent false alerts
- Reliable and scalable embedded system design

---

###  Hardware & Software Components

**Hardware Components**
- Arduino Uno Microcontroller  
- GSM Module (SIM900)  
- GPS Module (SIM28ML)  
- Vibration Sensor (SW-420)  
- MEMS Sensor  
- 16x2 LCD Display  
- Power Supply Unit  

**Software Tools**
- Arduino IDE  
- Proteus 8 Professional (Simulation & Testing)

---

###  Results & Outcome
- The system successfully detects vehicle accidents using predefined vibration thresholds.
- GPS coordinates are accurately captured and transmitted via GSM-based SMS alerts.
- The system demonstrates reliable real-time alerting functionality.
- Simulation and hardware testing validate system performance under different conditions.

---

###  Code Availability
The implementation logic and source code are included within the project report (PDF) as part of the academic submission.  
The original source files were not maintained separately; therefore, this repository contains the project documentation for reference purposes.

---

###  Repository Contents
- Project Report (PDF)
- System architecture, methodology, and results documentation

---

###  Future Enhancements
- Integration with mobile applications for real-time monitoring
- Cloud-based accident data storage and analytics
- Camera-based accident verification
- Integration with emergency response systems
- Advanced AI-based accident severity detection

---

###  Note
This is an academic project completed during my B.Tech program in 2022. The repository is intended to demonstrate system design, analytical thinking, and applied embedded systems concepts rather than production-level deployment.
