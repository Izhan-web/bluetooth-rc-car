\# Bluetooth Controlled RC Car using Arduino



A Bluetooth-controlled RC car built using Arduino Uno, L298N motor driver, and HC-05 Bluetooth module. The car can move forward, backward, left, right, and stop using commands sent wirelessly from a mobile phone.



\---



\##  Features



\- Bluetooth wireless control

\- Forward, backward, left, and right movement

\- Real-time motor control using Arduino

\- L298N motor driver integration

\- Beginner-friendly robotics project

\- Simple and low-cost implementation



\---



\##  Components Used



\- Arduino Uno

\- L298N Motor Driver

\- HC-05 Bluetooth Module

\- DC Gear Motors (4-wheel setup)

\- Robot Car Chassis

\- Battery Pack

\- Jumper Wires



\---



\##  Hardware Connections



* included in the report.



\---



\##  Working Principle



1\. A mobile app sends Bluetooth commands.

2\. HC-05 receives the commands.

3\. Arduino processes the received data.

4\. Arduino sends signals to the L298N motor driver.

5\. Motors rotate accordingly and move the car.



\---





\## 💻 Arduino Code



The Arduino code is available in:



```bash

&#x20;  code/bluetooth-rc-car.ino

```



\---





\##  How to Run



1\. Connect all hardware components properly.

2\. Upload the Arduino code using Arduino IDE.

3\. Disconnect Bluetooth module during upload.

4\. Pair your phone with HC-05.

5\. Open a Bluetooth controller app (available on PlayStore).

6\. Send commands (`F`, `B`, `L`, `R`, `S`) to control the car.



\---



\##  Important Notes



\- Disconnect HC-05 RX/TX wires before uploading code.

\- Ensure all grounds are connected together.

\- Do not power motors directly from Arduino.

\- Verify TX/RX connections carefully.



\---



\##  Future Improvements



\- Speed control using PWM

\- Obstacle avoidance system

\- Custom Android app

\- Voice control

\- Camera integration



\---



\##  Applications



\- Robotics learning

\- Wireless control systems

\- Surveillance robots

\- Educational projects



\---



\##  Conclusion



This project demonstrates the integration of Arduino, Bluetooth communication, and motor control to create a simple wireless robotic vehicle. It is a beginner-friendly project that provides hands-on experience with embedded systems and robotics.



\---



\##  Author



Developed as a Digital Logic Design (DLD) semester project.



