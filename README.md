# PAEC Hydel Internship — PLC, SCADA, HMI and Networking

**Industrial automation internship at PAEC Foundation Hydel Power Plant** · 1 July – 31 August 2025 · 9 weeks, 360 hours

Computer Engineering internship completed by **Muhammad Bilal** (COMSATS University Islamabad) in the Electrical and Computer Engineering Department of the PAEC Foundation Hydel Power Plants — four hydel units with a combined capacity of about **9.0 MW**, connected to the PAEC grid station 11 kV bus bar.

The internship covered the full industrial stack: database and inventory systems, long-distance wireless networking between plants, SCADA control-room operations, **complete PLC ladder-logic automation of an overhead crane**, its electrical drawing, and a **Weintek HMI interface** built in EasyBuilder Pro.

> **Note on screenshots:** only my own work screens are shared here — database, inventory system, PLC program, ladder logic, drawing and HMI design. Plant SCADA screens, control panels, network configuration details and the full internal report are intentionally not published.

## Internship at a Glance

| Week | Work | Tools / Systems | Hours |
|---:|---|---|---:|
| 1 | Database management and store inventory system | Database design, inventory records | 40 |
| 2 | Point-to-point wireless antenna integration between plants | TP-Link Pharos CPE610, OSI model | 40 |
| 3 | Official documentary video editing | Video editing tools | 40 |
| 4 | SCADA and control room understanding | SCADA monitoring, plant parameters | 40 |
| 5 | PLC fundamentals and ladder logic | Siemens STEP 7-Micro/WIN | 40 |
| 6 | **Overhead crane complete PLC coding** | Ladder logic, subroutines, timers, interlocks | 40 |
| 7 | **Overhead crane PLC electrical drawing** | Wiring and circuit diagrams | 40 |
| 8 | HMI and EasyBuilder Pro | Weintek EasyBuilder Pro | 40 |
| 9 | **Weintek MT8071iP HMI interface design** | Operator controls integrated with PLC logic | 40 |

Full week-by-week detail is in [`work-log.md`](work-log.md). The complete crane program is [`Overhead_Crane_PLC_Program.pdf`](Overhead_Crane_PLC_Program.pdf).

## Main Project — Overhead Crane PLC Automation

The centrepiece of the internship: complete ladder-logic automation for an overhead crane, written in **Siemens STEP 7-Micro/WIN** (S7-200 style program, 15 printed pages).

### Program structure

| Block | Role |
|---|---|
| `MAIN (OB1)` | Master start (`I0.0`, always-on `SM0.0`) calls the four motion subroutines; networks 5–7 handle auxiliary outputs and interlocks (`Q3.0`–`Q3.2`) |
| `SBR_0` | Motion subroutine 1 — direction outputs `Q0.0`/`Q0.1`, then staged outputs `Q0.2`–`Q0.5` sequenced by on-delay timers `T37`–`T40` |
| `SBR_1` | Motion subroutine 2 — outputs `Q0.6` onward to `Q1.3`, sequenced by timers `T41`–`T44` |
| `SBR_2` | Motion subroutine 3 — outputs `Q2.2`–`Q2.7`, sequenced by timers `T45`–`T48` |
| `SBR_3` | Motion subroutine 4 — direction outputs `Q1.4`/`Q1.5` with timer-staged follow-on outputs from `T49` |

Design ideas used throughout:

- **Subroutine-per-motion structure** — each crane movement is isolated in its own subroutine, called from MAIN only when the master start is active, so motions can be tested and debugged independently.
- **Timer-staged outputs** — each subroutine energises its outputs in sequence through 100 ms-base TON timers (preset +10), giving controlled, stepped acceleration behaviour instead of switching everything at once.
- **Safety interlocks** — opposing directions and auxiliary functions are interlocked in MAIN and inside the subroutines, so unsafe simultaneous movement is prevented in logic, not left to the operator.
- **Code–drawing synchronisation** — Week 7 produced the complete PLC wiring and electrical diagram, checked input-by-input and output-by-output against the program.

![STEP 7-Micro/WIN crane project](images/step7-microwin-project.png)

![PLC ladder logic — MAIN calling motion subroutines](images/plc-ladder-logic-main.png)

![PLC ladder logic — interlocks and auxiliary outputs](images/plc-ladder-logic-interlocks.png)

![Overhead crane PLC electrical drawing](images/plc-electrical-drawing.png)

## HMI Design — Weintek MT8071iP

In the final two weeks I learned **EasyBuilder Pro** and designed an operator interface for the **Weintek MT8071iP** HMI, integrating the PLC logic with user-friendly controls for crane operation — set/reset, toggle and momentary controls with clear start/stop interaction. The design was checked by simulating the control functions to verify correct operator interaction before deployment.

![EasyBuilder Pro HMI design for Weintek MT8071iP](images/hmi-easybuilder-pro.png)

## Wireless Networking Between Plants

Week 2 solved a real connectivity problem: the off-site FHPP-3/4 plant had no wired connection. I configured and integrated a **TP-Link Pharos CPE610** point-to-point wireless link between FHPP-1/2 (sender) and FHPP-3/4 (receiver), applying **OSI model** concepts layer by layer during setup and troubleshooting — signal alignment, link stability and inter-plant distance were the main challenges, resolved through systematic testing and repeated configuration trials. The link provided reliable data transfer and internet access to the off-site plant.

## Database and Store Inventory System

Week 1 covered database organisation for plant operations: structuring and maintaining datasets behind the FHPPs Store Inventory Management System — employees, items and categories, issue and receiving vouchers, suppliers, ledger and project-based queries. The work improved retrieval speed and reduced errors in inventory management.

![Store inventory management system](images/store-inventory-system.png)

![Inventory database tables and queries](images/database-tables.png)

## SCADA and Control Room

Week 4 was spent in the control room observing how the SCADA system monitors and controls plant parameters in real time, and how operations, electrical/computer engineering and mechanical departments coordinate around it. Screens from the live plant are not published here.

## Skills Gained

- **Industrial automation:** PLC programming (ladder logic, subroutines, timers, interlocks), electrical/PLC drawings, HMI design in EasyBuilder Pro, SCADA operations understanding
- **Networking:** point-to-point wireless links, antenna alignment and configuration, OSI-layer troubleshooting
- **Software and data:** database design and inventory systems, documentation, official video editing
- **Engineering practice:** systematic debugging, simulation before deployment, daily logging, working under plant supervision and safety culture

## UN SDG Alignment

| Goal | How this internship connects |
|---|---|
| **SDG 7 — Affordable and Clean Energy** | Work inside hydel power plants generating about 9.0 MW of clean energy for PAEC establishments |
| **SDG 9 — Industry, Innovation and Infrastructure** | Inter-plant wireless connectivity, crane automation for safety and reliability, HMI controls, digital inventory and real-time SCADA monitoring |

## Challenges and What I Learned

- Debugging complex ladder logic for crane movement taught structured, subroutine-by-subroutine testing.
- Antenna integration over inter-plant distance showed how OSI layers behave in practice — alignment and stability, not just configuration.
- Designing an HMI that is both functional and operator-friendly is a usability problem as much as a controls problem.
- Understanding SCADA data flow in limited time meant learning to read a live plant quickly and ask the right questions.

## Recommendations From the Report

1. Adopt modern coding tools for faster PLC/HMI debugging.
2. Strengthen system documentation — code, hardware connections, network configurations and troubleshooting steps.
3. Add simple data logging and visualisation to SCADA for monitoring and predictive maintenance.
4. Let interns design small independent modules, such as an automated monitoring dashboard.
5. Explore mesh or redundant wireless links to further improve inter-plant communication reliability.

## Repository Structure

```text
PAEC-Hydel-Internship-PLC-SCADA/
├── Overhead_Crane_PLC_Program.pdf   # Complete crane ladder-logic program (15 pages)
├── work-log.md                      # Week-by-week tasks, learning and PLO mapping
├── images/
│   ├── database-tables.png
│   ├── store-inventory-system.png
│   ├── step7-microwin-project.png
│   ├── plc-ladder-logic-main.png
│   ├── plc-ladder-logic-interlocks.png
│   ├── plc-electrical-drawing.png
│   └── hmi-easybuilder-pro.png
└── README.md
```

## Author

**Muhammad Bilal** — BS Computer Engineering, COMSATS University Islamabad · [@muhammadbilal1010](https://github.com/muhammadbilal1010)

Faculty Supervisor: Dr. Atif Shakeel · On-field Supervisor: Azhar Qayyum (IT Manager)
