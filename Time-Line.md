# Smart Helmet Detection System – Project Timeline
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

## Week 6 – Sensor Testing & Initial Integration

> Planned activities:

> * Connect and test FSR402 (for helmet pressure sensing) and TTP223 touch sensor.

> * Verify sensor outputs through Serial Monitor.

> * Start merging sensor logic with the BLE communication framework.

## Week 7 – Helmet–Bike Unit Communication Logic

> Planned activities:

> * Integrate sensors with the helmet ESP32 and set up bike ESP32 to receive signals.

> * Implement decision logic:

> * * Helmet worn → ignition allowed.

> * * Helmet not worn → ignition disabled.

> * Debug any BLE data loss or delays.

## Week 8 – Prototype Hardware Development

> Planned activities:

> * Mount sensors securely inside the helmet.

> * Set up bike unit with a relay circuit controlling an LED (or ignition switch).

> * Conduct practical tests under multiple conditions (helmet worn, not worn, BLE range loss).

> * Evaluate response time and system stability.

## Week 9 – System Refinement & Fail-Safes

> Planned activities:

> * Add fail-safe mechanisms (e.g., ignition OFF if BLE disconnects).

> * Optimize power consumption by enabling ESP32 sleep modes.

> * Record detailed testing logs with multiple trials for validation.

## Week 10 – Full Integration & Testing

> Planned activities:

> * Combine all modules (sensors + BLE + relay ignition).

> * Test in real-time conditions with the prototype mounted on a helmet and a mock bike ignition setup.

> * Document hardware challenges and improvements.

## Week 11 – Documentation & Presentation Preparation

> Planned activities:

> * Write the project report (introduction, methodology, hardware/software, results, conclusions).

> * Create presentation slides summarizing the project.

> * Prepare a demo video showcasing system operation.

## Week 12 – Final Submission & Demonstration

> Planned activities:

> * Perform a full system demonstration during project evaluation.

> * Submit final project deliverables including report, GitHub repository, and presentation.

> * Conclude with lessons learned and potential improvements for future versions.