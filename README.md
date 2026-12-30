# Smart Factory 4.0 | Industrial Automation Portfolio

**Christopher Duru** · B.Eng. Business and Engineering · THWS Schweinfurt

A university team project using a Fischertechnik Learning Factory 4.0 to demonstrate industrial automation, station coordination and digital monitoring. This showcase focuses on my contribution to the camera and sensor station (SSC).

## Engineering challenge

A camera must follow a workpiece as it moves between manufacturing stations, rather than simply point at whichever station is busy. The solution needs to interpret PLC state and sensor feedback, coordinate camera positioning, and make the process observable through a dashboard.

## My contribution

- Developed and integrated PLC-based camera tracking and sensor logic using B&R Automation Studio and Structured Text (IEC 61131-3).
- Used state-machine design, station status signals and position feedback to coordinate the camera with the factory workflow.
- Integrated the camera software with the team's storage, gripper, processing and sorting stations while respecting their existing control responsibilities.
- Developed Node-RED monitoring dashboards and worked with OPC UA for PLC-to-dashboard communication.
- Debugged the system in simulation and during physical lab commissioning, documenting results and limitations.

## System overview

```mermaid
flowchart LR
    A[Factory station signals and sensors] --> B[SSC logic in B&R PLC]
    B --> C[Camera positioning]
    C --> B
    B -. Monitoring interface .-> D[OPC UA]
    D --> E[Node-RED dashboard]
```

Conceptual architecture for the camera and monitoring work; it does not represent a production-ready wiring or safety design.

## Demonstrated scenarios

During the December 2026 lab work, the camera was reported to follow a workpiece through two factory scenarios: storage and a customer order. Workpieces also reached their assigned sorting chutes in the team demo. These observations demonstrate process integration in the tested scenarios; they do not establish exhaustive testing, repeatability across all conditions, or full dashboard-to-hardware control.

## Technical skills

| Area | Technologies and concepts |
| --- | --- |
| Industrial control | B&R Automation Studio, PLC programming, Structured Text, state machines |
| Integration | Sensor feedback, station interfaces, camera positioning, OPC UA |
| Monitoring | Node-RED, dashboards, PLC data |
| Engineering workflow | Git/GitHub, simulation, commissioning, troubleshooting, validation and documentation |

## About this repository

This is a public portfolio summary of my contribution to an academic team project. The team's implementation, source code, hardware configuration, private files and other contributors' materials remain private.

[Connect with me on LinkedIn](https://www.linkedin.com/in/christopher-duru-0944181b1/)
