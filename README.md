# 🚿 Smart Hand Dryer (Low-Power Ultrasonic Control)

## 📌 Overview

This project implements a **smart hand dryer system** using an STM32 microcontroller.
It combines:

* 🔋 **Low-power STOP mode operation**
* 📏 **Ultrasonic distance sensing (HC-SR04)**
* ⚙️ **PWM motor control**
* ⏱️ **RTC-based periodic wake-up**

The system is designed to:

> Wake periodically → detect hands → activate motor → return to low power

---

## ⚙️ Features

* 🔋 Low-power design using **STOP mode + RTC wake-up**
* 📡 Distance measurement via **input capture (TIM2)**
* ⚙️ Motor speed control using **PWM (TIM3)**
* 🧠 Detection filtering using multiple samples (`detectCount`)
* ⏱️ Timed motor operation (~2 seconds per activation)

---

## 🧠 System Architecture

### 🔄 Operating Cycle

1. MCU enters **STOP mode**
2. RTC wakes MCU periodically
3. Ultrasonic sensor is triggered
4. Distance is measured via **input capture**
5. If object detected (hand):

   * Detection is validated
   * Motor is activated
6. After timeout:

   * Motor stops
   * System returns to STOP mode

---

## 🔌 Hardware Setup

| Component          | Pin            | Function       |
| ------------------ | -------------- | -------------- |
| Ultrasonic Trigger | PB3            | Output pulse   |
| Ultrasonic Echo    | TIM2 CH1       | Input capture  |
| Motor Driver IN1   | PB10           | Direction      |
| Motor Driver IN2   | PB11           | Direction      |
| PWM Output         | TIM3 CH2       | Speed control  |
| RTC                | Internal (LSI) | Wake-up source |

---

## ⚙️ Key Logic

### 📏 Distance Measurement

```c
distance = (time * 0.034) / 2;
```

* Timer runs at **1 MHz → 1 µs resolution**
* Distance calculated using speed of sound

---

### 🧠 Detection Filtering

```c
if(detectCount >= 3 && motorstate == 0){
    motorstate = 1;
}
```

* Prevents false triggering
* Requires **3 consecutive detections**

---

### ⚙️ Motor Control

```c
if(HAL_GetTick() - lastDetectionstate < 2000){
    // Motor ON
}
else{
    // Motor OFF
}
```

* Motor runs for **~2 seconds**
* PWM duty adjusts speed based on distance

---

## ⚠️ Known Issue (IMPORTANT)

### ❗ Motor Behavior Malfunction

Despite the intended design, the motor exhibits **undesired continuous or inconsistent operation**.

---

### 🔍 Observed Behavior

* Motor may:

  * Run longer than expected
  * Restart unexpectedly
  * Appear continuously active under certain conditions

---

### 🧠 Root Cause (Analysis)

The issue is likely due to **logic timing and state handling**, specifically:

1. **Detection still occurring during motor runtime**

   * `detectCount` continues updating
   * System may re-trigger unintentionally

2. **State machine not fully isolated**

   * Detection logic and motor control overlap

3. **Level-triggered behavior instead of edge-triggered**

   * System reacts to *presence* rather than *new detection*

---

### 🔧 Suggested Fix (Conceptual)

Implement a proper **finite state machine (FSM)**:

```text
IDLE → DETECTED → RUNNING → COOLDOWN → IDLE
```

Key improvements:

* Disable detection while motor is running
* Reset detection logic after activation
* Prevent timer reset during active cycle

---

## 🚀 Future Improvements

* ✅ Implement full **state machine architecture**
* 🔁 Add **debouncing / detection hysteresis**
* 🔋 Improve power optimization (sleep deeper between cycles)
* 📊 Add UART debugging for distance + state tracking
* ⚙️ Improve motor control stability

---

## 📚 Learning Outcomes

This project demonstrates:

* STM32 **low-power modes (STOP)**
* Timer **input capture for precise timing**
* PWM motor control
* Real-world **embedded system debugging**
* Importance of **state management in control systems**

---

## 🏁 Conclusion

This project successfully integrates:

* Sensing
* Control
* Low-power operation

However, it also highlights a critical embedded systems lesson:

> ⚠️ **Correct state management is just as important as correct hardware interfacing**

---

## 👨‍💻 Author

STM32 Embedded Systems Project – Smart Hand Dryer Prototype
