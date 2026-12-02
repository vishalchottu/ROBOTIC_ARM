# Voice and Vision Controlled Robotic Arm Using ESP32

## 📌 Project Overview
This project is a voice- and vision-controlled robotic arm integrated with a four-wheel mecanum mobile robot. It uses an ESP32 microcontroller, servo motors, and a motor driver system to control the robot's movement and robotic arm.

The system supports control through a web-based interface, voice commands, and a computer-vision module for object detection.

## ✨ Features
- **Voice Control:** Control robot movement and arm actions using voice commands.
- **Web-Based Control:** Operate the robot through a browser interface.
- **Vision-Based Object Detection:** Uses Python, OpenCV, and YOLO for object detection.
- **Mecanum Wheel Movement:** Supports forward, backward, left, and right movement.
- **Robotic Arm Control:** Control six servo motors using individual sliders.
- **Speed Control:** Adjust the robot's movement speed through the web interface.

## 🛠️ Hardware Components
- ESP32 Development Board
- ESP32-CAM
- PCA9685 Servo Driver
- TB6612FNG Motor Driver
- Servo Motors (SG90 and MG995)
- Four Mecanum Wheels
- DC Motors
- Battery and connecting wires

## 💻 Software and Technologies
- Embedded C / Arduino IDE
- Python
- OpenCV
- YOLO Object Detection
- HTML, CSS and JavaScript
- WebSocket Communication
- ESP32 Wi-Fi Communication

## ⚙️ Working Principle
1. The ESP32 connects to a Wi-Fi network and hosts a web-based control interface.
2. The user controls robot movement and arm positions through the browser.
3. Voice commands are processed through the browser's speech recognition functionality.
4. WebSocket communication transfers control commands to the ESP32.
5. The PCA9685 and TB6612FNG driver circuits control the servo motors and mobile robot motors.
6. The Python vision module processes camera images for object detection.

## 📂 Project Structure
```text
ROBOTIC_ARM/
│
├── ard arm/
│   ├── ESP32-PCA-2TB6612F-SERVOS/
│   │   └── ESP32-PCA-2TB6612F-SERVOS.ino
│   └── esp8266-pca-servo/
│       └── esp8266-pca-servo.ino
│
├── esp_camera_stream/
│   └── esp_camera_stream.ino
│
└── main_server/
    └── test2.py
```

## 🚀 Applications
- Voice-controlled robotic systems
- Mobile robotic platforms
- Computer-vision-based robotics experiments
- Embedded systems and IoT applications
- Educational robotics projects

## 🔮 Future Improvements
- Improve autonomous object tracking and positioning.
- Implement automatic object picking and placement.
- Improve obstacle detection and navigation.
- Integrate more advanced robotic control algorithms.

## 🎓 Learning Outcomes
- ESP32 programming and embedded systems
- Servo and DC motor control
- Wi-Fi and WebSocket communication
- Python-based computer vision
- Integration of hardware and software systems

## 👨‍💻 Author
**Vishal**

Electronics and Instrumentation Engineering

