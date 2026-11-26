# FSPPL — Flight Simulator Development Showcase

**A pilot-informed flight simulator built with Unity and C#.**

**Public showcase only · Source code unavailable · All rights reserved**

FSPPL is an independently developed flight simulator focused on physically
explainable aircraft behavior, useful pilot sight pictures, and flight-test
evidence. The current aircraft configuration represents a Cessna 172N, operating
in a schematic Kissimmee Gateway Airport (KISM) environment.

**Project and repository owner: Jayson Flores / [jayflocode](https://github.com/jayflocode).**
Jayson Flores is the sole owner and maintainer of FSPPL and this showcase
repository, and a student pilot and software developer responsible for simulator
design, engineering, and pilot evaluation, with AI-assisted engineering support.
All rights are reserved in the original FSPPL and showcase materials.
Third-party software, assets, and trademarks remain the property of their
respective owners.

![FSPPL aircraft appearance preview, showing the white, navy, and gold Cessna model](media/aircraft-preview.png)

*An actual Unity development render of the current aircraft appearance.
This isolated visual preview is not a flight-performance test.*

## About the creator

I'm **Jayson Flores**, a student pilot and software developer with a background
in Java and C#. FSPPL brings together my interests in aviation and software
development, with the goal of building a simulator whose aircraft behavior I
can understand, explain, and improve.

My flying experience and the principles I'm learning help shape the project,
from sight pictures and control response to trim and aircraft performance.
I combine those observations with engineering references and recorded tests
to guide development.

## Source code and availability

**The simulator's source code is not available through this repository.**
This repository publishes selected descriptions and development images only.
The Unity project, implementation, aircraft data, editable assets, source
history, test harnesses, and project archives are not included. No playable
download or source-access offer is provided here.

The showcase is **not an open-source release**. Viewing this repository does
not grant permission to commercially use, redistribute, modify, or incorporate
its original materials into another product. See the [restrictive terms](LICENSE).

## What is being developed

FSPPL explores the relationship between pilot input, aircraft response, and the
visual cues used to fly. The aim is an understandable simulator whose behavior
can be examined through equations, measured trends, recorded tests, and pilot
observations.

| Area | Current development |
| --- | --- |
| Flight dynamics | Lift, drag, thrust, weight, aerodynamic moments, stability, and ground interaction integrated with Unity physics |
| Aircraft configuration | C172N-oriented aircraft and performance data; other aircraft types remain future work |
| Atmosphere and airspeed | Atmosphere calculations and pilot-facing airspeed indication; current flight tests assume still air |
| Propulsion | An empirical fixed-pitch engine/propeller approximation fitted to selected aircraft performance references |
| Pilot controls | T.Flight HOTAS 4 support, keyboard fallback, flap notches, and retained elevator trim |
| Camera views | First-person sight-picture development and momentary left/right hat-switch views that center on release |
| Flight computer | An experimental test pilot for takeoff, a left traffic pattern, approach, landing, and rollout |
| Telemetry | Recorded aircraft state, control commands, applied forces and moments, and event bookmarks |
| Visual development | A navy-and-gold aircraft livery, moving control surfaces, schematic airport geometry, and a daytime horizon |

These are development capabilities, with the limitations below. They are not
claims of complete real-aircraft fidelity or qualification for flight training.

## Development gallery

### Aircraft and surface appearance

![Top view of the aircraft during a Unity visual validation](media/aircraft-top-view.png)

![Aircraft with control surfaces deliberately deflected during a visual check](media/control-surface-preview.png)

*These are isolated visual checks. The deflected-surface preview checks the
appearance of the control surfaces; it does not by itself prove their
aerodynamic effects.*

### KISM environment and runway view

<img src="media/kism-development-photo.png" width="520" alt="Development photo showing the KISM airport layout in Unity above an aircraft runway view">

*Owner-supplied development photo, reproduced without alteration. The upper
view shows the schematic airport layout; the lower view shows the aircraft on
the runway. This is a photograph of the development display, not a direct
game capture.*

Image context and ownership notes are recorded in [MEDIA.md](MEDIA.md).

## Pilot controls

The current manual interface is designed around a PC T.Flight HOTAS 4.

| Control | Current behavior |
| --- | --- |
| Stick pitch / roll | Elevator and aileron commands follow stick position |
| Stick twist or throttle rocker | Rudder input; the larger absolute input takes priority |
| Throttle | Power command with a gradual response limit |
| Buttons 9 / 10 | Extend / retract flaps one notch: 0, 10, 20, and 40 degrees |
| Button 2 / trigger, held | Nose-up / nose-down trim; the setting remains when released |
| Hat left / right, held | Look left / right; release returns to the centered view |

Keyboard fallback supports elevator, aileron, rudder, throttle, flaps, trim,
and recording bookmarks. Keyboard axis inputs currently ramp while held and
retain their command on release; joystick axes follow physical position.

Trim is intended to relieve sustained elevator demand. Neutral trim means no
additional trim bias, rather than a guarantee of hands-off level flight. The
computer uses the same aircraft trim setting, which remains when manual control
is resumed. Manual pilot acceptance of trim is still pending.

## Experimental flight computer

The computer is a development and regression tool. It flies the aircraft
through its normal control path and does not establish that every aspect of
manual handling is correct.

The current test profile includes:

- A stationary departure from the assigned runway, flaps up and full power.
- A 75 KIAS climb, with the first left turn beginning around 700 ft AGL.
- A 1,000 ft AGL pattern target and a 1,050 ft ceiling-check threshold.
- An 80 KIAS downwind target, approximately 75 KIAS on base, and 65 KIAS on
  final with staged flap extension.
- Automatic trim to relieve persistent elevator demand, followed by approach,
  flare, rollout, and a go-around when its programmed stability criteria fail.

Speed and altitude targets describe controller objectives, not guaranteed
performance across arbitrary conditions or a recommendation for real flight.
Displayed RPM remains a throttle-derived proxy.

## Testing and evidence

Validation combines source inspection, dimensional reasoning, controlled
scenarios, telemetry, and pilot evaluation. Software correctness and
aerodynamic correctness are assessed separately.

Retained **November 16, 2026** evidence records:

- **13 propulsion checks** and **121 synthetic input/control regression checks**.
- A completed automated circuit lasting approximately **380 seconds**, with
  no go-around and a peak altitude of approximately **1,007 ft AGL**.
- An average straight-climb rate of approximately **771 ft/min at 74.6 KIAS**
  between 200 and 650 ft AGL in the configured sea-level, 15 C test scenario.

These are historical results for a particular configuration. The propulsion
model was fitted to selected C172N POH references, so agreement near a fitted
condition is calibration evidence, not independent validation of the entire
aircraft. Raw telemetry and implementation reports are not published here.

## Current limitations and future work

| Status | Item |
| --- | --- |
| Known issue | The automated takeoff has an unresolved pitch transient of about 34 degrees |
| Provisional model | High-altitude climb overpredicts the aircraft reference data; engine RPM is not physically predicted |
| Pilot evaluation pending | Manual trim acceptance and continued camera/sight-picture assessment |
| Simplified environment | Still air and a flat airport surface; actual KISM elevation and terrain are not reproduced |
| Simplified ground handling | No wheel brakes or nose-wheel steering are currently modeled |
| Planned investigation | Distinct ground/airborne left-turning tendencies and adverse yaw |
| Future scope | Aircraft-specific operating profiles and propulsion appropriate to additional aircraft types |

The airport includes schematic runways, taxiways, markings, buildings, and a
tower. It is a development environment, not a surveyed or current operational
airport representation. Visual realism and engineering fidelity remain work
in progress.

## Technology and authorship

- **Engine:** Unity 6000.5.10f1 / Unity 6.5.
- **Implementation language:** C#.
- **Rendering:** Universal Render Pipeline.
- **Input:** Unity Input System and flight-control hardware.
- **Engineering workflow:** recorded tests, isolated validation scenarios,
  engineering documentation, and pilot feedback.

## Rights and permission requests

Copyright (c) 2026 Jayson Flores. **All rights reserved in original showcase materials.**

The [license and rights notice](LICENSE) provides limited viewing permission
for evaluating this showcase. Commercial exploitation, redistribution,
adaptation, and reuse in other products require separate written permission,
subject to the exceptions stated there. No simulator source-code or asset
license is granted by this publication.

Third-party names, trademarks, and depicted assets remain subject to their
owners' rights. This project does not claim endorsement by Unity, Cessna,
Thrustmaster, or the airport. For permission inquiries, contact the maintainer
through the [GitHub profile](https://github.com/jayflocode); no permission is
implied by silence or by public availability.
