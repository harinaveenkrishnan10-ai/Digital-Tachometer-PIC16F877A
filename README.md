# 📟 Digital Tachometer using PIC16F877A

A microcontroller-based Digital Tachometer developed using the **PIC16F877A** to measure the rotational speed (RPM) of a DC motor. The system uses an **IR sensor** to detect shaft rotations, calculates RPM using external interrupts and Timer1, and displays the measured speed on a **16×2 LCD** in real time.

---

# 📖 Project Overview

Accurate RPM measurement is essential in motor control, automation, and industrial monitoring. This project implements a low-cost embedded tachometer capable of measuring rotational speed using pulse detection.

The IR sensor generates pulses whenever the marked portion of the rotating shaft passes in front of it. The PIC16F877A counts these pulses using external interrupts, while Timer1 provides a precise one-second measurement interval. The calculated RPM is displayed continuously on the LCD.

---

# 🎯 Objectives

- Measure DC motor speed accurately
- Detect shaft rotation using an IR sensor
- Calculate RPM using interrupt-based pulse counting
- Display RPM on a 16×2 LCD
- Develop a reliable real-time embedded measurement system

---

# ✨ Features

- 📟 Real-time RPM display
- ⚡ Interrupt-driven pulse counting
- ⏱ Accurate Timer1-based timing
- 🔍 IR sensor-based speed detection
- 💻 Developed using MPLAB X IDE & XC8 Compiler
- 🔌 Low-cost embedded hardware implementation

---

# 🛠 Hardware Used

- PIC16F877A Microcontroller
- IR Sensor Module
- 16×2 LCD Display
- 5V DC Motor
- Motor Speed Controller
- Crystal Oscillator
- Power Supply

---

# 💻 Software Used

- MPLAB X IDE
- XC8 Compiler
- Proteus Design Suite

---

# ⚙ Working Principle

1. Motor rotates continuously.
2. IR sensor detects each revolution.
3. External Interrupt (RB0) counts incoming pulses.
4. Timer1 generates an accurate one-second interval.
5. RPM is calculated using

RPM = (Pulse Count × 60) / N

where **N** is the number of pulses per revolution.

6. The measured RPM is displayed on the LCD.

---

# 📂 Project Structure

```
code/
docs/
images/
result/
README.md
LICENSE
```

---

# 📸 Circuit Diagram

> Circuit diagram available in the **images** folder.

---

# 📊 Results

- Accurate real-time RPM measurement
- Stable interrupt-based pulse counting
- LCD updates every second
- Low-cost embedded implementation suitable for laboratories and educational applications

---

# 🚀 Applications

- Motor speed monitoring
- Industrial automation
- Robotics
- Embedded systems education
- Laboratory experiments
- DC motor testing

---

# 🔮 Future Improvements

- UART/Serial logging
- Wireless RPM monitoring
- OLED/TFT display
- IoT dashboard integration
- Data logging to SD card
- PID-based speed control

---

# 👨‍💻 Author

**Harikrishnan N**

B.Tech Electrical and Electronics Engineering

Amrita Vishwa Vidyapeetham

---

⭐ If you found this project useful, consider giving it a Star!
