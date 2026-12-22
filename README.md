# Predictive Energy Management for IoT-Based Solar Street Lights

An ESP32-driven smart solar street lighting system featuring weather-aware energy budgeting, adaptive PWM Austerity Mode, and cloud telemetry.

> **Repository Status:** The source code, firmware, and hardware schematics for this project are kept in a **private repository** and are not published in this public overview. This README documents the architecture, features, telemetry workflow, and publication reference.

## Overview

Conventional solar street lights often rely on fixed dimming schedules or fail prematurely during multi-day overcast spells. This system pairs local electrical and environmental sensing with forecast-aware budgeting on an ESP32 microcontroller to extend off-grid autonomy while staying within tight microcontroller memory and timing budgets.

## Key Features

- **Weather-Aware Energy Budgeting:** Incorporates OpenWeather forecast checks alongside local sensing to plan night-time lighting energy allocation.
- **Adaptive PWM Austerity Mode:** Dynamically scales LED brightness via PWM when projected battery reserve or weather conditions tighten.
- **Electrical & Environmental Sensing:** Tracks bus voltage/current with an INA219 sensor, calibrated ADC battery voltage monitoring with Exponential Moving Average (EMA) filtering, PIR occupancy/motion detection, and LDR ambient-light gating (with daytime motion sensing disabled).
- **Cloud Telemetry & Logging:** Publishes operational metrics and autonomy trends to ThingSpeak for monitoring and post-run analysis.
- **Low-Overhead Firmware Footprint:** Designed for deterministic embedded execution (`< 2 ms` control-loop execution time and `< 12 KB` RAM usage in documented runs).

## Hardware & Software Stack

- **Microcontroller:** ESP32 (Arduino / C/C++ firmware)
- **Sensors & Power:** INA219 current/voltage monitor, battery voltage divider + EMA filter, PIR motion sensor, LDR, charging stage
- **Display & Cloud:** SSD1306 OLED (local status), OpenWeather API, ThingSpeak telemetry
- **Analysis & Documentation:** MATLAB / telemetry plotting scripts

## Repository Access & Artifacts

- **Source Code:** Private repository (firmware, calibration routines, and PCB/wiring notes are restricted).
- **Public Documentation:** Architecture diagrams, summary plots, and publication metadata.
- **IEEE Publication:** Published in IEEE ICoICI 2026 — DOI: `10.1109/ICoICI69824.2026.11723742` (`https://doi.org/10.1109/ICoICI69824.2026.11723742`).

## Inquiries

For access requests, collaboration, or citation details, reach out via [GitHub](https://github.com/wRawaan).
