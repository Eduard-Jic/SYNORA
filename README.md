# SYNORA

**An accessible, modular smart home control platform.**

SYNORA is an early-stage smart home project exploring how lighting, connected devices, and simple automations can be managed through one centralized interface.

## Project status

SYNORA is currently in the prototype and development stage. This repository is the starting point for organizing the project's source code, hardware notes, and documentation. Features described here are goals under development, not claims of a finished or released product.

## Project goals

- Bring multiple smart-home functions into one intuitive interface.
- Explore communication between a Raspberry Pi central controller and ESP32-based modules.
- Prototype lighting control and simple physical automation.
- Keep the system modular and understandable for future contributors.

## Prototype components

The planned/prototype setup has included:

- Raspberry Pi 4 (2 GB) as a central controller
- ESP32 development board for device-level control
- 24 V LED strips and MOSFET modules for lighting experiments
- Servo motor for a small garage-door mechanism
- A touchscreen display for the control interface

The exact wiring, pin assignments, and software implementation should be documented in the relevant folders as they are tested.

## Repository structure

```text
SYNORA/
├── assets/       # Project images and diagrams
├── docs/         # Architecture, setup, and development notes
├── hardware/     # Wiring, components, and hardware tests
├── software/     # Application and device firmware
└── README.md
```

## Getting started

This repository is being organized. Setup instructions will be added after the initial software and hardware configurations are documented.

1. Clone or download this repository.
2. Review the notes in `hardware/`, `software/`, and `docs/`.
3. Follow the setup instructions once they are added.

## Contributing

Suggestions, bug reports, documentation improvements, and tested code contributions are welcome. Please open an issue before making large changes so the direction can be discussed.

When contributing, include:
- What you changed
- Why the change is useful
- How you tested it
- Any hardware or software requirements

## Roadmap

- [ ] Document the current prototype and component list
- [ ] Add hardware diagrams and verified wiring notes
- [ ] Choose and document the software architecture
- [ ] Build the first working lighting-control module
- [ ] Develop the centralized user interface
- [ ] Add device communication and automation features
- [ ] Prepare contributor and installation documentation

## Contact

Project: SYNORA  
Maintainer: Project founder

More project details will be added as development progresses.
