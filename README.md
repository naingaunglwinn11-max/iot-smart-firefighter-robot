# Smart Firefighter Robot

**Internet of Things · Embedded systems · Team hardware prototype**

A classroom robotics project exploring sensor-driven assistance for firefighting in a smart-city context. Developed as a four-person HND Computing group assignment at GUSTO College, the project combines a mobile chassis, sensors, embedded control and a water-pump mechanism.

![Smart Firefighter Robot — original team prototype photograph](assets/portfolio/hero.jpg)

## Project overview

The project investigated how a small mobile robot could sense its surroundings and respond to a simulated fire-related condition. The original report describes flame sensing, ultrasonic distance measurement, motor control, a servo mechanism, camera and GPS concepts, and a water-pump response. It also documents practical changes to the power supply and drive configuration during development.

This repository is a portfolio of the original academic work, not a redesigned product or a certified firefighting device.

## System architecture

[![Logical system architecture — documented academic design](assets/portfolio/logical-architecture.png)](assets/portfolio/logical-architecture.svg)

Sensor inputs feed the D1 controller; the documented local control logic drives the L298N motor driver and water-pump response. The diagram distinguishes the revised drive and power arrangement from additional monitoring and connectivity discussed in the report. It is a functional abstraction, not an as-built electrical schematic.

## How it works

[![Documented sensor and response control flow](assets/portfolio/control-flow.png)](assets/portfolio/control-flow.svg)

The report's code explanation describes obstacle handling before a flame-related response. This diagram summarizes the reported decision logic, not a newly executed firmware test. The reported 5 cm threshold is a code-description detail, not a validated operational safety threshold.

## Hardware and original wiring

![Front view of the original team prototype](assets/portfolio/prototype-front.jpg)


![Original wiring plan — source: group report, printed page 31](assets/portfolio/original-wiring-plan.jpg)

*Original planning diagram. It is not a verified as-built schematic for the revised robot.*

| Area | Documented design |
|---|---|
| Embedded controller | D1 controller board; Arduino IDE development approach |
| Sensing | Flame sensors and ultrasonic distance sensing |
| Motion | Wheeled chassis and L298N motor driver |
| Response | Water-pump mechanism and servo control |
| Monitoring concepts | Camera, GPS and IoT connectivity discussed in the report |
| Power | Original battery-based arrangement, subsequently revised to an adjustable supply with a step-down module |

The report includes control-code explanations and discusses camera, GPS and cloud monitoring. Complete end-to-end operation of these integrations has not been independently reverified for this presentation. Original firmware and a runnable hardware setup were unavailable for the portfolio review; no new sensor accuracy, runtime or fire-suppression results are claimed.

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

The team received a People’s Choice Award, as reported by the project owner; the supplied reports do not independently verify the award.

[Existing architecture diagram](docs/architecture.png) · [Technical notes](docs/technical-notes.md) · [Media provenance and source references](PORTFOLIO-SOURCES.md)
