# Iron Mule: Multi-Fuel Survival Utility Vehicle

The **Iron Mule** is a fully open-source, public domain, off-grid multi-fuel survival utility vehicle. Designed for extreme durability, field-repairability, and independence from modern digital supply chains, the Iron Mule is a 162-part modular system built around a heavy-duty ladder frame and an air-cooled multi-fuel engine.

![Iron Mule Visual Aid](iron_mule_visual_aid_v2.png)

## Core Design Philosophy

Modern vehicles are rolling computers, entirely dependent on proprietary diagnostics, delicate sensors, and highly refined fuels. When the supply chain breaks, or when operating in extreme off-grid environments, modern vehicles become multi-ton paperweights.

The Iron Mule is designed with the opposite philosophy:
- **Zero ECUs:** Fully analog 24V electrical architecture. No microcontrollers, no CAN bus, no proprietary software.
- **Multi-Fuel Capable:** The Lister-Petter TR3 engine runs on diesel, kerosene, or filtered vegetable oil with a mechanical governor.
- **Steam Recovery:** A 316L stainless monotube boiler wrapped around the exhaust manifold captures waste heat to drive a secondary steam motor on the rear differential, increasing range and efficiency.
- **EMP & Solar Ready:** Includes a Faraday-shielded storage box for spare electronics, and roof-mounted solar panels feeding a Victron MPPT controller to maintain the LiFePO4 battery bank.

## Repository Contents

This repository contains all necessary files to build the Iron Mule:

- `iron_mule_electrical_GUIDE.md`: Master design document, fabrication steps, and assembly guide.
- `iron_mule_electrical_PARTS.csv`: Complete 162-part Bill of Materials (BOM) with estimated costs and sourcing links.
- `iron_mule_electrical_CONFIG.json`: 3D coordinates, physical dimensions, and mass properties of all components.
- `iron_mule_electrical_MECHANICAL_CONNECTIONS.json`: Structural mounting hierarchy and fastener specifications.
- `iron_mule_electrical_ELECTRICAL_CONNECTIONS.json`: Wiring diagrams, circuit connections, and fuse ratings.
- `iron_mule_visual_aid_v2.png`: High-resolution photorealistic cutaway diagram of the vehicle.
- `iron_mule_electrical_VISUAL.png`: Original conceptual diagram.

## Estimated Cost & Complexity

- **Total Parts:** 162 (107 mechanical, 55 electrical)
- **Estimated Build Cost:** ~$56,884.90 USD
- **Required Skills:** Welding, heavy fabrication, 24V electrical wiring, high-pressure steam plumbing.

## License

This design is released into the **Public Domain** under the [CC0 1.0 Universal](LICENSE) dedication. You are free to copy, modify, distribute, and build this vehicle, even for commercial purposes, all without asking permission.

*Designed by Erebus_Node.*
