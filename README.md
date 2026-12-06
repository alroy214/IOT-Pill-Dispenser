# IoT Pill Dispenser Monitor

An embedded monitoring prototype designed to make medication-compartment interactions easier to understand through sensor processing, local feedback and remote notifications. The firmware separates sensing and status reporting from weekday-based compartment illumination.

![C++](https://img.shields.io/badge/C%2B%2B-Arduino-00979D) ![Status](https://img.shields.io/badge/Status-Academic%20prototype-64748b)

## Demo

[![Watch the project demonstration](https://img.youtube.com/vi/kLSAgJ6cDpY/hqdefault.jpg)](https://youtu.be/kLSAgJ6cDpY)

[Watch the original demo on YouTube](https://youtu.be/kLSAgJ6cDpY)

## System overview

| Module | Responsibility |
| --- | --- |
| Touch monitor | Capacitive touch sensing, temperature monitoring, visual and spoken feedback, and status reporting. |
| LED manager | Weekday-based compartment illumination and NeoPixel indicators. |
| Connectivity | ESP8266 Wi-Fi, Blynk, and Integromat integrations for remote monitoring and notifications. |

## Engineering approach

- **Sensor processing:** exponential smoothing of capacitive and temperature readings, followed by interval-based peak tracking and threshold checks.
- **Event logic:** weekday-aware classification of compartment interactions, notification flags and daily state resets.
- **Feedback:** NeoPixel status indicators, spoken alerts and a dedicated LED controller for the current compartment.
- **Connectivity:** Blynk virtual pins and RTC synchronization connect device state to the original notification integrations.

## Repository contents

- [Touch monitor firmware](Pill_Dispenser_Monitor_-_Part_1_-_Touch_Monitor.ino)
- [LED manager firmware](Pill_Dispenser_Monitor_-_Part_2_-_Lights_and_LEDS_manager.ino)
- [Original project documentation (PDF)](Pill%20Dispenser%20Monitor.pdf)

## Hardware and software

Adafruit Circuit Playground · ESP8266 · Arduino/C++ · Blynk · TimeLib · Integromat

The sketches contain placeholder Wi-Fi and Blynk configuration values. The original cloud integrations and libraries may require migration before reuse.

## Credits and status

Created by Eitan Alroy and Lior Baruch as an academic project in 2021.

This is an educational prototype, not a validated medical device. Compartment touch is not proof of medication ingestion, and the system must not be relied on for medical or medication-management decisions.
