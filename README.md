# Mini-Project-1---Smart-Health-Desk

📌 Project Overview

Smart Health Desk is an IoT-based healthcare monitoring system designed to simplify patient registration, automate preliminary health monitoring, and improve hospital patient management.

The system integrates a smart wearable wristband equipped with health monitoring sensors and an ESP32 microcontroller to measure vital health parameters such as heart rate, blood pressure, and body temperature.

The collected data is transmitted through Wi-Fi to a cloud-based platform, allowing healthcare professionals to monitor patient health information, identify abnormal readings, and prioritize patients for medical attention.

🎯 Objectives

- Automate preliminary patient health monitoring.
- Reduce manual work during hospital registration.
- Monitor vital health parameters in real time.
- Enable cloud-based storage and access to patient health records.
- Generate alerts when abnormal health readings are detected.
- Support patient prioritization and appointment management.

⚙️ Key Features

- Patient Registration: Collects patient details such as name, age, gender, and mobile number.
- Heart Rate Monitoring: Measures the patient's heart rate.
- Blood Pressure Monitoring: Monitors blood pressure levels.
- Temperature Monitoring: Measures body temperature.
- Real-Time Data Processing: Processes sensor readings using ESP32.
- Cloud Connectivity: Transmits health information through Wi-Fi for cloud storage.
- Abnormality Detection: Identifies readings outside configured normal ranges and generates alerts.
- Patient Prioritization: Assigns priority based on the patient's health condition.
- Doctor Dashboard: Provides access to patient details, vital signs, and previous health records.

🔧 Components Used

Component| Purpose
ESP32 Microcontroller| Processes sensor data and provides Wi-Fi connectivity
Heart Rate Sensor| Measures heart rate
Blood Pressure Sensor| Measures blood pressure
Temperature Sensor| Measures body temperature
Touchscreen Interface| Enables patient registration and interaction
Smart Wristband| Holds the health monitoring sensors
Connecting Wires| Establishes hardware connections

💻 Technologies Used

- Embedded System: ESP32
- IoT: Wireless communication using Wi-Fi
- Sensors: Heart Rate, Blood Pressure and Temperature Sensors
- Cloud Technology: Cloud-based health data storage
- Web Technology: Patient registration interface and doctor dashboard

🔄 Working Principle

1. Patient Registration

The patient enters personal details through the touchscreen interface, including name, age, gender, and mobile number.

2. Health Parameter Measurement

The patient wears the smart wristband, which measures:

- Heart Rate
- Blood Pressure
- Body Temperature

3. Data Processing

The sensor readings are transmitted to the ESP32 microcontroller, where the collected information is processed.

4. Cloud Data Transmission

The processed health information is transmitted through Wi-Fi to a cloud database for storage and remote access.

5. Health Analysis

The system compares the measured readings with predefined normal medical ranges and generates alerts when abnormal values are detected.

6. Patient Prioritization

Based on the health readings, patients are assigned priority to support timely medical attention and appointment scheduling.

7. Doctor Dashboard

Doctors can access patient information, current vital signs, previous health records, and abnormality alerts through the dashboard.

🏗️ System Architecture

Patient → Touchscreen Registration → Smart Wristband → Health Sensors → ESP32 → Wi-Fi → Cloud Database → Doctor Dashboard

🌟 Applications

- Hospital reception and patient registration.
- Preliminary health screening.
- Remote patient health monitoring.
- Digital healthcare management.
- Patient prioritization and appointment scheduling.

🚀 Future Enhancements

- Integration with hospital management systems.
- Mobile application for doctors and patients.
- Advanced health data analytics.
- SMS notifications for emergency alerts.
- AI-based health risk prediction.
- Improved wearable design and sensor accuracy.

📷 Project Prototype

The project prototype consists of a wearable wristband integrated with health monitoring sensors, an ESP32 microcontroller, and connecting circuits.

📚 Learning Outcomes

Through this project, practical knowledge was gained in:

- IoT-based healthcare applications.
- ESP32 microcontroller programming.
- Sensor interfacing and data acquisition.
- Wireless communication.
- Embedded system development.
- Hardware and software integration.

🏁 Conclusion

The Smart Health Desk demonstrates how IoT and embedded technologies can be integrated into healthcare systems to simplify preliminary patient monitoring and improve access to health information.

It aims to support efficient patient management by combining wearable health monitoring, wireless data transmission, cloud storage, and a centralized doctor dashboard.

---

Project Category: Mini Project 1
Domain: Internet of Things (IoT) | Embedded Systems | Healthcare Technology
Controller: ESP32
