# IoT Pill Dispenser Monitor

An embedded systems prototype exploring how connected sensors and accessible feedback can help older adults identify the appropriate medication compartment and keep caregivers informed.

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

## Features

- Detects interactions with medication compartments.
- Reports expected or unexpected compartment interactions and missing daily interactions.
- Monitors temperature and issues overheating alerts.
- Provides colored LEDs and spoken feedback.
- Synchronizes weekday information using Blynk RTC.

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
