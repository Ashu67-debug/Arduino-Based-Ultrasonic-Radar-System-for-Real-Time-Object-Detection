# 📡 Radar System using Arduino UNO

## 📌 Project Overview

The **Radar System using Arduino UNO** is an embedded systems project that detects objects within a defined area using an **HC-SR04 ultrasonic sensor** mounted on a **servo motor**. The servo continuously rotates the ultrasonic sensor across a specific angular range, measures the distance of detected objects, and transmits the readings to a computer through serial communication.

A **Processing 3-based graphical interface** can be used to visualize the detected objects in real time as a radar screen.

---

## 🎯 Objectives

- Detect objects using an ultrasonic sensor.
- Measure the distance between the sensor and detected objects.
- Rotate the ultrasonic sensor using a servo motor.
- Continuously scan an angular range of **15° to 165°**.
- Transmit angle and distance data through serial communication.
- Visualize detected objects using a radar-style graphical interface.

---

## 🛠️ Components Required

| Component | Quantity |
|-----------|----------|
| Arduino UNO | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| SG90 Servo Motor | 1 |
| Jumper Wires | As required |
| Breadboard | 1 |
| USB Cable | 1 |
| Computer/Laptop | 1 |

---

## 🔌 Circuit Connections

### HC-SR04 Ultrasonic Sensor

| HC-SR04 Pin | Arduino UNO |
|-------------|-------------|
| VCC | 5V |
| GND | GND |
| TRIG | Digital Pin 8 |
| ECHO | Digital Pin 7 |

### Servo Motor

| Servo Wire | Arduino UNO |
|------------|-------------|
| Signal | Digital Pin 3 |
| VCC | 5V |
| GND | GND |

> **Note:** For better servo stability, an external 5V power supply can be used. Make sure the external supply and Arduino have a common GND.

---

## 💻 Technologies Used

- **Arduino UNO**
- **Arduino IDE**
- **Embedded C/C++**
- **HC-SR04 Ultrasonic Sensor**
- **Servo Motor**
- **Serial Communication**
- **Processing 3** *(for radar visualization)*

---

## ⚙️ Working Principle

The system operates in the following sequence:

1. The Arduino initializes the ultrasonic sensor and servo motor.
2. The servo rotates the HC-SR04 sensor from **15° to 165°**.
3. At each angular position, the HC-SR04 sends an ultrasonic pulse.
4. The sensor receives the reflected echo from nearby objects.
5. Arduino calculates the distance using the echo time.
6. The angle and distance are transmitted through Serial communication.
7. The servo sweeps back from **165° to 15°**.
8. The process continuously repeats.
9. The Processing application can read the serial data and display detected objects on a radar interface.

---

## 📊 Data Format

The Arduino sends the sensor readings in the following format:

```text
angle,distance
