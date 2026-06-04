# Smart Traffic Light Control Using Wireless Communication

An intelligent, decentralized traffic management system utilizing peer-to-peer wireless data links and real-time ultrasonic telemetry to adaptively optimize intersection throughput.

---

## 📋 Project Overview
This project presents a smart, infrastructure-aware traffic light system engineered to replace inefficient, static pre-timed signals. Operating as a decentralized network, adjacent lane controllers continuously exchange local occupancy states over a full-duplex wireless channel. By processing local sensor telemetry alongside remote node updates, the system dynamically shifts right-of-way priority—eliminating empty-lane waiting cycles while maintaining absolute safety and clock synchronization.

## ⚠️ Problem Statement
Legacy traffic management systems rely on rigid, pre-programmed time slices. These systems operate blindly, allocating green-light intervals to empty approaches while heavily congested lanes sit idling. This architectural inefficiency causes:
* Compounding traffic congestion across urban grids.
* Increased fuel consumption and carbon emissions due to unnecessary vehicle idling.
* Delays in emergency service response times.
* High infrastructure costs when laying traditional wired lines beneath road surfaces.

## 🎯 Objectives
* **Adaptive Control:** Replace blind, clock-based signaling with a dynamic, data-driven decision engine.
* **Low-Latency Wireless Linking:** Establish a reliable, low-overhead peer-to-peer communication framework between nodes.
* **Non-Blocking Telemetry Ingestion:** Implement real-time, time-bounded sensor polling to maintain continuous system responsiveness.
* **Universal Firmware Architecture:** Develop a single codebase deployable across multiple intersection boards using hardware-strapped node configuration.

## ✨ Features
* **Peer-to-Peer State Mesh:** Automated node negotiation without relying on a vulnerable central server.
* **Asynchronous Time-Tracking:** Replaced restrictive `delay()` loops with lightweight `millis()` tracking to prevent CPU stalling.
* **Data Buffer Protection:** Built with a optimized 10ms `pulseIn()` timeout threshold to completely avoid UART communication channel degradation.
* **Hardware Position Strapping:** Uses a dedicated physical configuration pin (`num`) to automatically establish complementary phase timing from a single source code.
* **Diagnostic Telemetry Verification:** Onboard LED indicators provide immediate visual cues for active data reception and execution mode shifts.

## 🏗️ System Architecture
The system consists of two independent control nodes (Lane A and Lane B) configured in a decentralized mesh topology. Each node autonomously drives a localized sensor subsystem and structuralizes its environment before serializing data packets across the wireless RF medium.

## 🔌 Hardware Components
* **Microcontroller:** 2x ATmega328P (Arduino Uno platform) - Baseband processing and algorithmic control.
* **Wireless Transceiver:** 2x HC-05 Bluetooth Modules - Emulates the wireless peer-to-peer data link layer over UART.
* **Proximity Sensor:** 2x HC-SR04 Ultrasonic Sensors - Monitors lane occupancy using time-of-flight (ToF) acoustic calculations.
* **Configuration Jumper:** 1x Hardware Strap Pin (Digital Pin 6) - Sets localized node identity.
* **Signal Layout:** High-brightness LEDs - Representing physical traffic lights and data monitoring indicators.
