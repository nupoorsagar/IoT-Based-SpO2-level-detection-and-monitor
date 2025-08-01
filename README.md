*IoT-Based SpO₂ & Heart Rate Monitoring System*

What is this project? 

This project is an Internet of Things (IoT) health monitoring system designed to measure and visualize a user's blood oxygen saturation (SpO₂) and heart rate in real-time. By leveraging the power of the ESP32 microcontroller and a MAX30100 pulse oximeter, this system provides a cost-effective, portable, and accessible solution for personal health tracking, telemedicine, and fitness applications.

Unlike traditional medical devices with dedicated displays, this system streams data wirelessly to a web server, allowing users to view their health metrics on any device (smartphone, tablet, or PC) connected to the same Wi-Fi network. An I2C LCD is also included for a local, real-time display of the readings.

1. Simulates real-time SpO₂ monitoring using random value generation in the  physiological range. 
2. OLED provides a clear real-time display of oxygen saturation levels and system status. 
3. Buzzer acts as an alert mechanism when SpO₂ falls below a critical threshold (e.g.,  90%).
4. ThingSpeak integration enables cloud-based health telemetry and remote tracking.
5. Optimized for Wokwi simulation (no file I/O or external libraries required). 

<img width="496" height="338" alt="image" src="https://github.com/user-attachments/assets/7ce97030-572c-470a-a090-cda4a9c5e03e" />

The OLED shows two live values: 
1. SpO₂ Sample Value (randomly simulated) 
2. Health Status (Normal / Warning) - SpO₂: 91% ,Status: NORMAL
   
<img width="1151" height="249" alt="image" src="https://github.com/user-attachments/assets/52f071f1-e2a7-46eb-8afb-d3f8fb6eb375" />

*Components*

<img width="511" height="257" alt="image" src="https://github.com/user-attachments/assets/1d2c84ca-98fe-4d0a-9729-7bf595096421" />

<img width="467" height="321" alt="image" src="https://github.com/user-attachments/assets/dd535440-5b5d-4770-9f9c-2b66cefe78bc" />

*Circuit Diagram*

<img width="517" height="247" alt="image" src="https://github.com/user-attachments/assets/67544845-3918-45fc-a8c6-e0b6bc52cba5" />


*Features*
1. Real-Time Monitoring: Continuously measures SpO₂ and heart rate.
2. Wireless Data Transmission: Uses the ESP32's integrated Wi-Fi to send data to a web server.
3. Web-Based Interface: Provides a user-friendly interface accessible from any browser, eliminating the need for additional hardware.
4. Local Display: An I2C LCD provides an immediate, on-device display of the readings.
5. Cost-Effective: Built with readily available and low-cost components.
6. Portable: The compact design and low power consumption make it ideal for battery-powered applications.

*How It Works*
1. Sensing: The MAX30100 pulse oximeter sensor non-invasively measures SpO₂ and heart rate. It works by emitting red and infrared light through a fingertip and analyzing the light absorbed by oxygenated and deoxygenated hemoglobin.
2. Processing: The ESP32 microcontroller reads the data from the MAX30100 sensor, processes it, and formats it for display and transmission.
   
   <img width="494" height="232" alt="image" src="https://github.com/user-attachments/assets/94a52af0-04b2-4407-9ed2-049b6bf10239" />

3. Local Display: The processed data is sent to an I2C LCD to provide an immediate visual feedback.
4. Data Streaming: Using its built-in Wi-Fi, the ESP32 hosts a web server. The collected data is transmitted to this server, where it can be viewed on a dashboard accessible via a web browser.
5. Circuitry: The components are interconnected using jumper wires on a breadboard. 4.7kΩ pull-up resistors are used for the I2C communication lines to ensure stable data transfer between the ESP32, MAX30100, and LCD.
