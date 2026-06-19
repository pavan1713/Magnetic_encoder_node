# **`Industrial Magnetic Encoder Node`**

**Project Type:** Hardware Design & Firmware Architecture (Stage 2 Task)  
**Target Date: 19-06-2026**

# **`Project Overview`**

This repository contains the hardware design and proposed firmware architecture for a compact, robust industrial encoder node intended for robotic and automation systems. The node is designed to read continuous angular position data from a magnetic rotary encoder and reliably transmit it to a host controller over an RS485 multidrop network.

The system is optimized for deployment in electrically noisy industrial environments, specifically in close proximity to BLDC motors and switching power electronics. It leverages high-resolution 14-bit sensing capable of 0.0219° precision.

# **`Key Technical Highlights`**

## **`1. Hardware Architecture`**

* **Microcontroller:** STM32G0B1CBTx (Arm Cortex-M0+, 64 MHz) chosen for its 144KB RAM and extensive DMA support.  
* **Sensing:** AS5048A 14-bit magnetic position sensor communicating via high-speed SPI (up to 10MHz).  
* **Power Management:** Integrated AP63203WU 2A buck converter for stable 3.3V supply from 12V industrial rails.  
* **Form Factor:** 4-layer stackup constrained strictly within a 50 mm × 50 mm footprint.
* **RS485 Transeiver:** Selected SP3485EN for cost cutting it has 2kw ESD protection but increased it by adding TVS diode array.

## **`2. Firmware & Communication`**

* **RTOS-Driven:** Architecture designed around **Free RTOS** (or equivalent prioritized tasking).  
* **DMA Optimization:** Zero-CPU-load telemetry using dedicated DMA channels for SPI1 (RX) and UART3 (TX/RX).  
* **Industrial Bus:** RS485 half-duplex communication via the SP3485EN transceiver, supporting data rates up to 10 Mbps.

## **`3. Reliability & Protection`**

* **Transient Protection:** SM712 TVS diode array for asymmetrical RS485 line protection (+12V/-7V).  
* **Reverse Polarity:** SS34 Schottky diodes to prevent damage during dual-power (12V and USB-C) connection.  
* **EMI Mitigation:** Comprehensive decoupling network (C1-C15) and Ferrite Bead (FB1) for analog supply isolation.

# **`Repository Structure & Deliverables`**

## **`Hardware (/hardware)`**

Native KiCad V9.0 project files and manufacturing outputs.

| Deliverable | Location | Description |
| :---- | :---- | :---- |
| **Native Project** | `/hardware` | KiCad V9.0 project (`.kicad_pro`), schematic, and PCB. |
| **Gerber Files** | `/hardware/gerbers` | Production-ready Gerber and drill files (X2 format). |
| **SVG Exports** | `/hardware/gerbers_svg` | Visual plots of the board layers. |
| **BOM** | `/hardware/BOM/` | Detailed Bill of Materials for assembly. |

## **`Documentation (/docs)`**

Comprehensive design justifications and operational procedures.

| Document | Link | Description |
| :---- | :---- | :---- |
| **Design Document** | [Design Document](https://drive.google.com/open?id=1nLqJusFxVzCnBsFfy9QfQO5JV0fucop7y20VEngqLF0) | Component selection, power justification, and EMI strategy. |
| **Firmware Spec** | [Firmware Architecture](https://drive.google.com/open?id=1VEL2M5gYrviov_oOPOQkmZizPuBhc2FygcYfIPJM0s4) | RTOS task scheduling, DMA allocation, and data flow. |
| **Protocol Spec** | [Protocol Specification](https://drive.google.com/open?id=1eE3tJijeGlfrYHWZrvvCH_APUQ0EAOMoTP0Xxr-wro0) | RS485 packet format, CRC-16, and SPI timing. |
| **Risk Analysis** | [Reliability Report](https://drive.google.com/open?id=19CV4Mhwaz-EEsHREUUAy8gzFpSkIUwQqPZ4Muc8a3JU) | FMEA, dual-power analysis, and failure mitigation. |
| **Assumptions** | [Design Trade-offs](https://drive.google.com/open?id=1g6550Xg6BIqa-BBUNr-D92a5yfhezpv3VThdAbmAlFU) | Open questions for production and mechanical constraints. |

# **`Operational Notes`**

* **Power:** The node supports dual-power entry. For bench testing, USB-C provides 5V; for deployment, use the 12V industrial terminal.  
* **Termination:** The RS485 bus includes provision for a 120 Ω termination resistor, to be populated if the node is at the bus terminus.  
* **Validation:** For first-time assembly, refer to the *Hardware Bring-Up & Validation Protocol* located in the `/docs` directory.

---

