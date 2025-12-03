# Medantrik_Iron_Lung
Firmware for a breathing test device built on the Raspberry Pi Pico (RP2040) using FreeRTOS. It reads two optical IR sensors and rotary encoders, measures flow/volume, controls LEDs and two servos, drives TM1637 displays, and exposes a simple UART control/telemetry interface. Intended for prototyping and labs — not a medical device.
Key features

Measures flow/volume from two IR sensors (encoder-style pulse counting) and computes flow using a polynomial calibration.

Tracks cumulative volume during a breathing session and reports intermediate and final values over UART.

Start/stop test via physical buttons or UART command ($start_test$).

Two rotary encoders: one sets countdown duration (time_set), the other sets a mode/limit (limit_set).

Two TM1637 7-segment displays for time/mode feedback.

RGB LED strip visualiser with multi-color thresholds and per-LED progression.

Two servos:

Servo1 mirrors limit_set (maps 0–4 → 0–180°).

Servo2 provides mechanical indicator of LED progress.

Tasks implemented with FreeRTOS: IR monitoring, countdown, UART handling, LED strip update, servo control, encoder display printing, etc.

Simple UART text protocol to submit recorded tests and to receive telemetry.
