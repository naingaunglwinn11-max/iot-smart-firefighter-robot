# Smart Firefighter Robot

**Internet of Things · Embedded systems · Team hardware prototype**

A classroom robotics project exploring sensor-driven assistance for firefighting in a smart-city context. Developed as a four-person HND Computing group assignment at GUSTO College, the project combines a mobile chassis, sensors, embedded control and a water-pump mechanism.

![Smart Firefighter Robot — original team prototype photograph](assets/portfolio/hero.jpg)

## Project overview

This repository presents the original academic project more clearly for portfolio review. The aim is to show **what the robot was designed to do, how the hardware was arranged, how the control logic worked, and how the team improved the prototype during development**.

This is a portfolio presentation of the documented project, **not** a rebuilt product, a newly re-tested hardware platform, or a certified firefighting device.

## System architecture

![System architecture — documented robot design](assets/portfolio/system-architecture-v2.png)

The robot can be understood in six layers: physical environment, sensing, embedded control, actuation and response, monitoring concepts, and the revised power arrangement. This is easier to interpret than a raw wiring page alone, while still staying faithful to the original report.

## Hardware and control design

![Hardware and control design](assets/portfolio/hardware-control-design-v2.png)

The left side explains the **physical build**: sensors, controller, motor driver, actuators, power and monitoring-related modules. The right side explains the **control sequence** used by the controller: sense, decide, move, respond and optionally report status.

## How it works

![How it works — visual storyboard](assets/portfolio/how-it-works-v2.png)

Instead of relying on long paragraphs, the robot behaviour is shown as a quick storyboard: start, detect, avoid, detect flame, align, activate response, monitor and complete.

## Hardware evidence and original wiring

![Front view of the original team prototype](assets/portfolio/prototype-front.jpg)

![Original wiring plan — source: group report, printed page 31](assets/portfolio/original-wiring-plan.jpg)

*Original planning diagram. It is kept as source evidence and not presented as a fully reverified as-built schematic for the revised robot.*

## Engineering iteration — from original design to revised prototype

The strongest engineering story in this project is the move from the original arrangement to the revised prototype. The report records a transition from battery-powered four-wheel drive to a revised configuration using an adjustable supply, step-down regulation and two driven wheels with two free wheels.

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

## My contribution

The team-role table in the original group report credits me with project direction, hardware and code setup, and researching methods for the project. This was collaborative work by four group members, not a solo build.

My separate individual IoT coursework investigated broader smart-city applications such as transport, weather monitoring and waste management. That research provides academic context but is not represented here as a feature of the finished robot.

## Recognition and academic scope

- GUSTO College · Pearson BTEC HND in Computing · Internet of Things.
- Original four-person group prototype and documented design iterations.
- Original source material and project implementation are not modified by this portfolio presentation.
- No new hardware testing, firmware validation or operational firefighting certification is claimed.

The team received a People’s Choice Award, as reported by the project owner; the supplied reports do not independently verify the award.

[Existing architecture diagram](docs/architecture.png) · [Technical notes](docs/technical-notes.md) · [Media provenance and source references](PORTFOLIO-SOURCES.md)
