# Smart Firefighter Robot

**Internet of Things · Embedded systems · Team hardware prototype**

A classroom robotics project exploring sensor-driven assistance for firefighting in a smart-city context. Developed as a four-person HND Computing group assignment at GUSTO College, the project combines a mobile chassis, sensors, embedded control and a water-pump mechanism.

**Recognition:** Winner of IoT Project Show (HND-55), GUSTO College — [award evidence](#awards--recognition).

![Smart Firefighter Robot — original team prototype photograph](assets/portfolio/hero.jpg)

## Project overview

The project investigated how a small mobile robot could sense its surroundings and respond to a simulated fire-related condition. The original report describes flame sensing, ultrasonic distance measurement, motor control, a servo mechanism, camera and GPS concepts, and a water-pump response. It also documents practical changes to the power supply and drive configuration during development.

This repository is a portfolio of the original academic work, not a redesigned product or a certified firefighting device.

## System architecture

[![Functional architecture: sensor inputs, D1 controller and physical outputs](assets/portfolio/system-architecture-v2.png)](assets/portfolio/system-architecture-v2.svg)

The local control path is shown separately from the revised power arrangement and monitoring concepts. This is a functional interpretation of the original report, not a verified electrical schematic.

## Hardware and control design

[![Original prototype photograph with documented component roles](assets/portfolio/hardware-control-design-v2.png)](assets/portfolio/hardware-control-design-v2.svg)

The photograph shows the original battery-era prototype. The final report describes an adjustable power adapter, step-down regulation and two driven wheels with two free wheels.

## How it works

[![Reported control flow with obstacle and flame decision branches](assets/portfolio/how-it-works-v2.png)](assets/portfolio/how-it-works-v2.svg)

The reported code starts with the vehicle stopped and pump off. A positive measured distance of 5 cm or less takes priority and stops the drive; the pump is not explicitly reset in this branch. Otherwise, a detected flame triggers forward motion and pump activation; without a flame the drive stops and the pump is switched off. The loop repeats. The 5 cm value is a documented code threshold, not a validated safety threshold.

## Original hardware and wiring evidence

![Front view of the original team prototype](assets/portfolio/prototype-front.jpg)

![Original wiring plan — source: group report, printed page 31](assets/portfolio/original-wiring-plan.jpg)

*Original planning diagram, not a verified as-built schematic for the revised robot.*

The original report also describes servo scanning, camera, GPS and IoT monitoring. Their end-to-end operation has not been independently reverified. Original firmware and a runnable hardware setup were unavailable; no new performance or fire-suppression results are claimed.

## Engineering iteration — from original design to revised prototype

The group report records a transition from the original battery-powered arrangement with four driven wheels to a revised arrangement with two driven wheels and two free wheels. The reported revision also used an adjustable power adapter and a step-down module to address power regulation and component-integration concerns.

| Design aspect | Original configuration | Revised configuration |
|---|---|---|
| Power supply | Battery-based arrangement | Adjustable power adapter |
| Power regulation | Reported integration difficulties | Step-down module added |
| Drive arrangement | Four driven wheels | Two driven wheels and two free wheels |
| Motor driver | L298N | L298N |

**Original configuration**

![Original configuration with team annotations](assets/portfolio/initial-configuration.jpg)

**Revised configuration**

![Final documented configuration with original team annotations](assets/portfolio/final-configuration.jpg)

[Additional prototype overview photograph](assets/portfolio/prototype-overview.jpg)

These are the team's original images, not newly generated hardware renders. No new test or performance claims are made from the photographs.

## My contribution

The team-role table in the original group report credits me with the project direction, hardware and code setup, and researching methods for the project. This was collaborative work by four group members, not a solo build.

My separate individual IoT coursework investigated smart-city applications, including transport, weather monitoring and waste management. That study provides wider academic context and is not represented as a feature of this robot.

## Recognition and academic scope

- GUSTO College · Pearson BTEC HND in Computing · Internet of Things.
- Original four-person group prototype and documented design iterations.
- Original source material and project implementation are not modified by this portfolio presentation. The full group report is not redistributed.
- No new hardware testing, firmware validation or operational firefighting certification is claimed.

### Awards & recognition

**Winner — IoT Project Show, HND-55 | GUSTO College**

Our four-person team received recognition at the 101 People Choice Awards event, held on 16 January 2025, as reported by the project owner. The supplied trophy reads “WINNER of IOT Project Show HND - 55”; the individual Certificate of Participation confirms participation in the event. Together they document the event and the award evidence supplied by the owner. The certificate is not a winner's certificate.

[<img src="assets/portfolio/award-trophy.jpg" alt="GUSTO College IoT Project Show winner trophy" width="360">](assets/portfolio/award-trophy.jpg)

[View the Certificate of Participation (16 January 2025)](assets/portfolio/award-participation-certificate.jpg)

[Existing architecture diagram](docs/architecture.png) · [Technical notes](docs/technical-notes.md) · [Media provenance and source references](PORTFOLIO-SOURCES.md)
