# ⚡ Piezoelectric Footstep Power Generation

> **Harvesting small amounts of energy from everyday footsteps.**

![Project status](https://img.shields.io/badge/project-prototype-blue)
![Focus](https://img.shields.io/badge/focus-renewable%20energy-green)

## 🌟 Project Overview

This project demonstrates how pressure from a person's step can be converted into electrical energy using piezoelectric discs. The electrical output is rectified, stored, and regulated for a small demonstration load such as an LED or a low-power sensor.

## 📑 Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Abstract](#-abstract)
- [Working Principle](#-working-principle)
- [Hardware Components Used](#-hardware-components-used)
- [System Architecture and Block Diagram](#-system-architecture-and-block-diagram)
- [Energy Conversion Process](#-energy-conversion-process)
- [Applications](#-applications)
- [Advantages and Limitations](#-advantages-and-limitations)
- [Future Improvements](#-future-improvements)
- [Sustainable Development Goals](#-sustainable-development-goals-sdgs)
- [Project Team Members](#-project-team-members)
- [Institution Details](#-institution-details)
- [Project Documentation PDF](#-project-documentation-pdf)

## 🎯 Problem Statement

Busy walkways receive repeated footsteps, but the mechanical energy in those steps is usually not collected. This project explores whether a simple piezoelectric system can capture a small part of that energy and use it in a low-power demonstration, while introducing practical energy-harvesting concepts.

## ✅ Project Objectives

- Convert pressure from footsteps into an electrical output using piezoelectric discs.
- Rectify and store the generated electrical energy.
- Demonstrate the stored energy with a small load, such as an LED or low-power sensor.
- Explore the potential and practical limits of harvesting energy in public spaces.

## 📝 Abstract

Piezoelectric materials generate an electrical charge when mechanical stress is applied. In this prototype, stepping on a platform transfers force to piezoelectric discs. Their output is passed through a rectifier, stored in a capacitor, and regulated for a suitable low-power load. The project is an educational demonstration of energy conversion; actual output depends on the disc type, mechanical design, circuit, and stepping conditions.

## ⚙️ Working Principle

The piezoelectric effect allows certain materials to produce an electrical potential when compressed, bent, or otherwise stressed. When a person steps on the platform, the discs experience mechanical stress and produce brief electrical pulses. A rectifier converts the varying output into a consistent polarity, a capacitor stores some of the energy, and a regulator can provide a more suitable voltage to the load.

## 🧰 Hardware Components Used

The repository does not yet include a detailed bill of materials. The table below describes the components indicated by the project overview; confirm the exact parts and ratings against the assembled prototype.

| Component | Function |
|---|---|
| Piezoelectric discs | Convert mechanical stress from a step into electrical pulses. |
| Mechanical platform | Transfers a footstep's force to the piezoelectric elements. |
| Bridge rectifier / rectifier diodes | Convert the piezoelectric output to a single-polarity signal. |
| Storage capacitor | Temporarily stores rectified energy and smooths the output. |
| Voltage regulator | Provides a more stable voltage appropriate for the selected load. |
| LED or low-power sensor | Demonstrates use of the harvested energy. |
| Wires and connectors | Connect the transducers, conditioning circuit, storage, and load. |

> 🔧 **Before replicating:** Select rectifier, capacitor, and regulator ratings for the measured output and intended load. Protect the piezo discs from excessive bending or impact.

## 🧱 System Architecture and Block Diagram

```mermaid
flowchart LR
    A[Footstep pressure] --> B[Mechanical platform]
    B --> C[Piezoelectric discs]
    C --> D[Rectifier]
    D --> E[Storage capacitor]
    E --> F[Voltage regulator]
    F --> G[LED or low-power sensor]
```

### Project photo placeholders

Replace these placeholders with photos of the actual build. Add image files to `docs/images/` and update each path.

> 📷 **Prototype overview** — add a photo of the complete assembly at `docs/images/prototype-overview.jpg`.

> 📷 **Circuit close-up** — add a photo of the rectifier and storage circuit at `docs/images/circuit-close-up.jpg`.

> 📷 **Testing setup** — add a photo showing the prototype under test at `docs/images/testing-setup.jpg`.

## 🔋 Energy Conversion Process

1. **Mechanical input:** A step applies pressure to the platform.
2. **Transduction:** Piezoelectric discs produce short electrical pulses under mechanical stress.
3. **Rectification:** A rectifier changes the output into a single-polarity signal.
4. **Storage:** A capacitor accumulates some of the electrical energy between pulses.
5. **Regulation and use:** A regulator conditions the output for a suitable load.

The output is intermittent and depends on the force, mechanics, transducer arrangement, and circuit losses. Piezoelectric harvesters commonly provide limited current, so this design should be treated as a small-scale demonstration rather than a replacement for conventional power.

## 🌍 Applications

- Educational demonstrations of the piezoelectric effect and energy conversion.
- Low-power indicators or intermittent sensor experiments.
- Experimental smart-floor or walkway concepts.
- Research into energy harvesting in locations with frequent foot traffic.

## ⚖️ Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Demonstrates renewable energy harvesting using readily understandable principles. | Output from an individual step is small and intermittent. |
| Can be built as a modular educational prototype. | Mechanical design strongly affects energy transfer and durability. |
| Provides a practical way to explore rectification, storage, and regulation. | Rectifier and regulator losses reduce the usable energy. |
| Can be tested in locations with repeated foot traffic. | Scaling up requires more transducers, robust construction, and cost analysis. |

## 🚀 Future Improvements

- Measure and document voltage, current, stored energy, and output under repeatable test conditions.
- Compare different piezoelectric elements and platform mechanisms.
- Improve mechanical force distribution and protect the discs from damage.
- Evaluate a low-loss rectifier and an energy-harvesting power-management circuit.
- Add a microcontroller-based monitor for step count and harvested-energy data.
- Assess long-term durability, installation cost, accessibility, and maintenance requirements.

## 🌱 Sustainable Development Goals (SDGs)

This prototype relates to the following United Nations Sustainable Development Goals:

- **SDG 7 — Affordable and Clean Energy:** explores a small-scale renewable energy-harvesting method.
- **SDG 9 — Industry, Innovation and Infrastructure:** encourages experimentation with energy-aware infrastructure.
- **SDG 11 — Sustainable Cities and Communities:** considers energy harvesting in public walkways and shared spaces.
- **SDG 12 — Responsible Consumption and Production:** provides an opportunity to study efficient use of materials and energy.

These are areas of relevance, not claims that the prototype alone achieves any SDG target.

## 👥 Project Team Members

Add the project contributors' names and roles below:

| Name | Role |
|---|---|
| `[Member name]` | `[Role / contribution]` |
| `[Member name]` | `[Role / contribution]` |
| `[Member name]` | `[Role / contribution]` |

## 🏫 Institution Details

- **Institution:** `[Institution name]`
- **Department / Program:** `[Department or program]`
- **Course / Academic year:** `[Course and year]`
- **Location:** `[City, country]`

## 📄 Project Documentation PDF

The project documentation PDF has not been added to this repository yet. Add the final report at `docs/project-documentation.pdf`, then replace this note with a link:

`[Download the project documentation](docs/project-documentation.pdf)`
