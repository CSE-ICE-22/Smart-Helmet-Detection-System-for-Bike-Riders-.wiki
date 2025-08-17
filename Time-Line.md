_**# Smart Helmet Detection System – Project Timeline**_
## Week 1 – Research for Project Ideas
>**Planned Activity:** Explore multiple IoT and embedded system project concepts related to safety and transportation.

>**Description:** Spent time analyzing different project domains (road safety, wearables, smart vehicles). Selected “Smart Helmet Detection System” as a potential project due to its practicality and social relevance.

## Week 2 – Finalization of Project Idea & Literature Review

> Planned Activity: Finalize the project concept and review related research papers.

> Description: Decided on Smart Helmet Detection System as the final project. Reviewed past works on helmet safety systems, BLE communication, and IoT-based detection to understand the current state of technology.

## Week 3 – Requirement Analysis & Planning

> Planned Activity: Define system requirements and list necessary hardware/software components.

> Description: Identified required modules such as ESP32, FSR402, TTP223, relay for ignition, and BLE communication. Performed requirement analysis, created a preliminary hardware list, and set up GitHub repository with README documentation.

## Week 4 – System Design & Component Finalization

> Planned Activity: Finalize hardware components and design communication workflow.

> Description: Chose final components after comparing options. Designed block diagram showing interactions between helmet unit (sensor + ESP32) and bike unit (ESP32 + ignition control). Decided on Bluetooth Low Energy (BLE) as the communication method.

# Week 5 – BLE Communication Initialization

> Planned Activity: Establish BLE communication between helmet and bike units.

> Description: Successfully set up BLE connection between two ESP32 boards. Developed a state diagram for system behavior (Helmet Detected → True → Ignition ON; Helmet Not Detected → False → Ignition OFF).