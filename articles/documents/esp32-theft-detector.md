# ESP32 Electricity Theft Detector

*Spotting unusual load on a feeder and estimating how far away it is.*

**Written by:** MD Kazi Jawadul Islam  
**Category:** IoT & Embedded Systems · 2 min read

Unauthorized connections to power lines cause losses and are hard to locate. This project explores how a microcontroller could flag a suspicious change and suggest where to look.

It is a Wokwi simulation. Potentiometers stand in for current and voltage sensors, so it demonstrates the logic rather than measured field performance.

## 1. Monitoring ten feeders

A CD74HC4067 multiplexer lets the ESP32 read ten feeder channels and a neutral channel through one analog input. A separate input represents line voltage, and readings are smoothed to reduce noise.

## 2. Detecting a change

Pressing a button records the normal condition as a baseline. An alarm is raised when a feeder current rises by at least 1.5 A and the voltage falls by at least 0.5 V. The feeder with the largest rise is selected. The difference between the feeder total and the neutral is reported as extra context.

## 3. Estimating distance

The estimate is **distance ≈ ΔV ÷ (ΔI × cable resistance per metre)**, using a combined phase and neutral resistance of 0.0023 Ω/m and a 120 m upper limit. It is a simplified model that depends on calibration and cable data.

## 4. Alerts

An LED and buzzer signal locally, and a Telegram message reports the feeder, estimated distance, and changes in current and voltage once a bot token is set. Messages are rate-limited to one every 12 seconds.

## 5. The path beyond the simulation

A real system would need calibrated and isolated sensors, electrical safety design, field testing, and verified secure connections. The "alarm cleared" message can currently be skipped if an alarm ends within 12 seconds, which should be fixed. The OLED shown in the circuit is not yet used by the code.
