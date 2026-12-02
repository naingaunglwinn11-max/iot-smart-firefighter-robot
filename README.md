# IoT Smart Firefighter Robot

A four-person HND Internet of Things project that explored using a small mobile robot to sense flame and nearby obstacles. The team received a People's Choice Award, as reported by the project owner.

## Prototype development

The documented design paired an ESP8266-based WeMos D1 controller with flame sensors, HC-SR04 ultrasonic ranging, an L298N motor driver, a servo and an ESP32-CAM module. The team used the Arduino IDE during embedded development and considered connected monitoring through Arduino Cloud. Camera streaming, location tracking and autonomous operation were design topics with varying levels of evidence.

The first layout attempted to drive four wheels from a single driver on battery power. The team documented insufficient power for the combined load. A later bench configuration used an adjustable supply and step-down regulation, with two driven wheels and two free wheels for support.

## Individual contributions

I helped define the project direction, researched implementation methods, and worked on hardware and code setup. Teammates contributed component sourcing, integration, troubleshooting, design feedback and documentation.

## Verification and limitations

The academic report documents the prototype revisions and team feedback on power stability. Original firmware and a runnable hardware setup were unavailable for this review. There are no fresh sensor accuracy, runtime or fire-suppression results. The case study records an educational prototype and the engineering trade-offs observed during its development.

## Technical walkthrough

![Architecture and verification diagram](docs/architecture.png)

[Read the implementation and verification notes](docs/technical-notes.md).

## Available project evidence

The original four-person report documents sensing, wiring and mechanical revisions. The published case study summarizes those records and uses an independently drawn diagram. A standalone coursework sketch or circuit design file could not be recovered from the searched archives. The group report requires permission from its contributors before redistribution.
