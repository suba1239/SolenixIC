# SolenixIC
# SolenixIC: A Hybrid Solenoid–IC Engine for Next-Generation Vehicles
# Overview
SolenixIC is a proof-of-concept prototype of a collaborative solenoid–IC engine that integrates the power of internal combustion with the eco-friendly advantages of electric vehicles. The design leverages the principles of electromagnetic induction and the transformer effect to enable a two-way conversion between electrical and mechanical energy. The project aims to offer a sustainable, high-efficiency hybrid engine architecture that serves as a practical and ergonomic step toward the future of mobility.

# Key Concept
Unlike conventional hybrid vehicles that operate combustion and electric modes independently, SolenixIC introduces a cooperative mechanism:

The solenoid system can assist or replace fuel-based operation during certain strokes (e.g., compression stroke).

During combustion, magnetic induction is used to recapture energy and recharge the battery.

A slider-crank chain drives motion between the solenoid and mechanical flywheel.

The coils are designed as transformer windings, optimized for minimal flux leakage and maximum energy transfer.

This design enables energy-efficient actuation and regeneration, improving vehicle mileage and performance without requiring a full shift to electric-only systems.
# My Contribution: Crankshaft Position Detection & Solenoid Control
# Objective
To detect the crankshaft's angular position accurately using a low-cost IR sensor and use that data to switch the polarity of a solenoid coil precisely during critical stroke positions.

# Features
1.IR-based crankshaft sensing via a custom 24-tooth reflective wheel.

2.Real-time angle calculation using an Arduino Nano.

3.Solenoid polarity switching using a BTS7960 H-Bridge motor driver.

3.Ensures accurate actuation at 0° and 180° to enhance engine performance.

[Toothed Wheel] --> [IR Sensor] --> [Arduino Nano] --> [BTS7960 H-Bridge] --> [Solenoid Coil]
# Working Principle
# Sensing:
1.The toothed wheel rotates with the crankshaft, with the IR sensor detecting transitions between reflective and non-reflective segments.
2.Angle Calculation:
The Arduino Nano counts pulses and calculates the crankshaft angle:
Angle = (pulseCount % 24) * 15°
3.Polarity Switching:
If the angle is 0° or 180°, the BTS7960 driver is triggered to reverse the solenoid polarity, enabling timed actuation
# Results
Accurate position detection of the crankshaft using IR sensing.

Reliable polarity switching at key angular positions (0° and 180°).

Efficient energy conversion through solenoid actuation.

The system supports real-time operation and can be expanded for dynamic control.
