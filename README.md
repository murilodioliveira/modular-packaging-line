# Project 01 - Modular Packaging Line

**Industrial Automation \| Rockwell Automation \| PLC Programming \|
Factory I/O Simulation**

[![Platform](https://img.shields.io/badge/Platform-Rockwell%20Automation-red)]()
[![PLC Software](https://img.shields.io/badge/Studio%205000-v32-blue)]()
[![Simulation](https://img.shields.io/badge/Simulation-Factory%20I%2FO-orange)]()
[![Documentation](https://img.shields.io/badge/Design%20Baseline-FDS%20Rev.%201.2-green)]()

## Project Overview

The Modular Packaging Line is an end-to-end industrial automation
project designed to demonstrate the engineering and development of a
modular PLC-controlled process using Rockwell Automation software and a
virtual manufacturing environment.

The system receives individual products, inspects their physical profile
using photoelectric sensors, automatically rejects products that do not
meet the defined inspection criteria, and accumulates accepted products
into configurable batches.

The project covers the development lifecycle of a simulated industrial
automation application, including functional design, PLC software
architecture, equipment control, product tracking, HMI development,
alarm management, simulation, and Factory Acceptance Testing (FAT).

The Functional Design Specification (FDS-001) is the approved initial
design baseline for this project, Revision 1.2.

**Scope/Status:** AOIs programming in progress (AOI_PhotoeyeMonitoring finished)

## Project Objectives

The system is designed to:

-   Receive products through an infeed conveyor.
-   Detect and track products through the process.
-   Inspect product profiles using photoelectric sensors.
-   Classify products as accepted or rejected.
-   Automatically reject defective products using a pneumatic mechanism.
-   Count accepted products and accumulate a configurable batch
    quantity.
-   Execute a batch transfer sequence when the target quantity is
    reached.
-   Provide operators with equipment commands, process status, alarms,
    and production information.
-   Detect abnormal operating conditions and support fault recovery.

## Process Description

The process consists of three conveyors and one pneumatic rejection
mechanism.

1.  Products enter the system through the infeed conveyor (**CV-101**).
2.  The arrival sensor (**PE-101**) detects each product.
3.  Inspection sensors (**PE-103** and **PE-104**) evaluate the
    product's physical profile.
4.  The PLC evaluates the inspection result and associates the
    classification with the tracked product.
5.  Rejected products are diverted by the pneumatic cylinder
    (**CY-101**) and transported by the reject conveyor (**CV-103**).
6.  Accepted products continue to the accumulation conveyor
    (**CV-102**).
7.  The PLC increments the accepted-product counter.
8.  When the configured batch quantity is reached, the PLC executes the
    batch transfer sequence.
9.  The system confirms the transfer and prepares for the next batch.

> **Design note:** The detailed mechanical arrangement, product spacing,
> accumulation method, and batch separation mechanism remain subject to
> detailed process and mechanical design.

## Process Equipment

| Equipment ID | Description | Function |
|---|---|---|
| CV-101 | Infeed Conveyor | Receives products and transports them to the inspection station and rejection station. |
| CV-102 | Accepted Product Conveyor | Receives accepted products and accumulates the configured batch quantity. |
| CV-103 | Reject Conveyor | Receives rejected products |
| CY-101 | Pneumatic Reject Cylinder | Diverts defective products from the inspection path. |

### Main Instrumentation

| Tag | Description | Purpose |
|---|---|---|
| PE-101 | Product Arrival Sensor | Detects product entry into the process. |
| PE-103 / PE-104 | Inspection Sensors | Evaluate the defined physical product profile. |
| PE-105 | Reject Position Sensor | Confirms product position at the rejection station. |
| PE-106 | Accepted Product Sensor | Detects products entering the accepted-product section. |
| LS-101 / LS-102 | Cylinder Position Sensors | Confirm cylinder retracted and extended positions. |

The complete logical I/O definition will be maintained in the project
I/O List. Physical I/O module selection and electrical design are
outside the current project scope.

## Control System Architecture

| Component | Selected Platform |
|---|---|
| PLC Development | Studio 5000 Logix Designer v32 |
| PLC Runtime | Studio 5000 Logix Emulate v32 |
| Emulated Controller | ControlLogix 5570 |
| Process Simulation | Factory I/O |
| HMI Platform | FactoryTalk View SE |
| PLC Programming | Ladder Diagram, with Structured Text used selectively where appropriate |

**Integration milestone:** Communication between Factory I/O and Logix
Emulate has been successfully established and tested.

The PLC application is intended to follow common Rockwell Automation
engineering practices, with emphasis on modularity, readability,
maintainability, and reusability.

## PLC Software Design

The proposed PLC application is organized into functional programs:

| Program | Responsibility |
|---|---|
| P00_IO_In | Receive the input signals |
| P01_System | General system status and initialization. |
| P02_ModeControl | Automatic, Manual, and Maintenance mode management. |
| P03_Conveyors | Conveyor commands, feedback, and fault monitoring. |
| P04_ProductTracking | Product detection and tracking. |
| P05_Inspection | Product profile inspection and classification. |
| P06_Rejection | Rejection sequence and cylinder control. |
| P07_BatchControl | Product counting, accumulation, and batch transfer. |
| P08_AlarmManagement | Alarm detection, latching, acknowledgment, and reset. |
| P09_Diagnostics | Equipment diagnostics and system monitoring. |
| P97_Harness | Program used for testing (to be Unscheduled before project is finished) |
| P98_HMI_Interface | Where the HMI commands are received and status are sent |
| P99_IO_Out | Sends the outputs signals |

### Reusable Programming Structures

The design proposes the use of User-Defined Data Types (UDTs) and Add-On
Instructions (AOIs) to standardize equipment control and improve code
reuse.

**Proposed UDTs**

-   `UDT_Motor` --- Motor commands, feedback, status, and fault
    information.
-   `UDT_Conveyor` --- Conveyor operating and control information.
-   `UDT_Photoeye` --- Photoelectric sensor state and diagnostics.
-   `UDT_Cylinder` --- Pneumatic cylinder commands and position
    feedback.
-   `UDT_Alarm` --- Alarm status, acknowledgment, and reset information.
-   `UDT_Product` --- Product identification, tracking, and inspection
    result.
-   `UDT_Batch` --- Batch quantity, product count, and batch status.

**Proposed AOIs**

-   `AOI_MotorControl` --- Standardized motor control.
-   `AOI_ConveyorControl` --- Conveyor operating sequence and status
    management.
-   `AOI_PhotoeyeMonitoring` --- Photoelectric sensor monitoring and
    fault detection.
-   `AOI_CylinderControl` --- Cylinder sequencing and timeout
    monitoring.
-   `AOI_AlarmManagement` --- Standardized alarm handling.

These are design proposals from FDS Revision 1.2. Detailed interfaces,
parameters, and implementation will be defined and verified during PLC
software development.

### Programming Language Strategy

Ladder Diagram is the primary language for equipment control,
interlocks, permissives, and discrete process logic. Structured Text may
be applied selectively to tasks where it improves clarity and
maintainability, such as suitable calculations or data-processing
operations. The use of multiple languages will remain intentional rather
than duplicating the same logic across routines.

## Operating Modes

The design defines three operating modes:

-   **Automatic:** The PLC executes the complete process sequence,
    including inspection, rejection, accepted-product counting, and
    batch transfer.
-   **Manual:** Authorized operators can command individual equipment
    devices through the HMI, subject to applicable permissives and
    interlocks.
-   **Maintenance:** Provides controlled equipment testing and
    diagnostic access to support troubleshooting.

Maintenance and Manual modes do not remove safety requirements or
authorize unsafe equipment operation.

## Batch Configuration

The batch target is configurable through the HMI.

| Parameter | Design Value |
|---|---|
| Default batch quantity | 10 products |
| Minimum quantity | 1 product |
| Maximum quantity | 50 products |

The PLC must validate the configured value and prevent invalid
quantities from being applied to the process.

## Alarm Management and Diagnostics

The control system is designed to detect abnormal operating conditions
and provide appropriate alarms and interlocks.

Planned diagnostic coverage includes:

-   Conveyor motor fault and feedback monitoring.
-   Pneumatic cylinder extension and retraction timeouts.
-   Product tracking inconsistencies.
-   Downstream equipment availability.
-   Alarm acknowledgment, reset, and recovery.
-   System permissives and operating-state monitoring.

Alarm definitions, priorities, and detailed recovery behavior will be
documented during the corresponding engineering activities.

## Safety Considerations

This project is a software and process simulation. It does not include
the design or validation of a physical machine safety system.

The simulated application will nevertheless represent relevant control
principles, including emergency-stop status monitoring, equipment
permissives, controlled startup and shutdown, interlocks, and fault
recovery.

In a real installation, safety functions must be designed and validated
through an appropriate risk assessment and in accordance with applicable
regulations and standards. Standard PLC logic in this simulation is not
a substitute for a safety-rated control system.

## Verification and Factory Acceptance Testing

Functional testing will be performed in the simulation environment. The
proposed FAT coverage includes:

-   PLC initialization and operating-mode selection.
-   Conveyor startup and shutdown.
-   Product detection and classification.
-   Product rejection and cylinder timeout detection.
-   Accepted-product counting.
-   Batch quantity configuration and validation.
-   Batch completion and transfer.
-   Motor fault response.
-   Product tracking inconsistency.
-   Downstream unavailability.
-   Alarm acknowledgment and recovery.

Test procedures and results will be recorded as engineering
deliverables. A test should only be marked as passed after its expected
result has been demonstrated and supporting evidence has been recorded.

## Engineering Deliverables

The project documentation is planned to include:
| Document ID | Deliverable |
|---|---|
| FDS-001 | Functional Design Specification |
| PFD-001 | Process Flow Diagram |
| IOL-001 | I/O List |
| HWA-001 | Hardware and Software Architecture |
| SFD-001 | Software Functional Description |
| STD-001 | Software Technical Design |
| ALL-001 | Alarm List |
| FAT-001 | Factory Acceptance Test |
| TST-001 | Test Report |
| OMM-001 | Operation and Maintenance Manual |

## Current Development Status

The project uses FDS-001 Revision 1.2 as its initial design baseline.

| Work Item | Status |
|---|---|
| Functional Design Specification, Rev. 1.2 | Completed |
| Factory I/O and Logix Emulate integration | Successfully tested |
| Detailed process and mechanical design | Pending |
| Process Flow Diagram (PFD) | Pending |
| I/O List | Pending |
| PLC program architecture and implementation | Pending |
| UDT and AOI development | Pending |
| HMI development | Pending |
| Alarm and diagnostic implementation | Pending |
| FAT execution and test report | Pending |

Statuses will be updated as implementation and verification evidence
become available. Planned design elements are not represented as
completed functionality.

## Project Scope and Exclusions

**Included**

-   Rockwell Automation PLC software development.
-   Factory I/O process simulation.
-   HMI development.
-   Product inspection, tracking, and rejection logic.
-   Batch counting and transfer control.
-   Alarm management and diagnostics.
-   Functional testing and engineering documentation.

**Excluded from the current scope**

-   Physical electrical panel design and construction.
-   Physical I/O module and field-device selection.
-   Detailed mechanical design and fabrication.
-   Implementation or certification of a physical safety system.
-   Deployment to a production machine.

## Repository Structure

The repository will be organized to keep engineering documentation, PLC
source files, HMI assets, simulation files, and test evidence clearly
separated.

``` text
modular-packaging-line/
├── README.md
├── 01_Documentation/
│   ├── 01_FDS/
│   ├── 02_PFD/
│   ├── 03_I-O-List/
│   ├── 04_Architecture/
│   ├── 05_Software-Design/
│   ├── 06_Alarm-List/
│   ├── 07_FAT/
│   └── 08_OMM/
├── 02_PLC/
│   ├── 01_Programs/
│   ├── 02_AOIs/
│   ├── 03_UDTs/
│   ├── 04_Tags/
│   └── 05_Exports/
├── 03_HMI/
├── 04_Factory-IO/
└── 05_Testing/
```

The structure is a proposed repository organization and may be adjusted
to match the final exported project files.

## Purpose of This Portfolio Project

This project demonstrates practical Controls Engineering capabilities
through the development of a documented, modular, and testable
industrial automation application.

The focus is not only on making the simulated process operate, but also
on applying sound engineering practices: defining requirements,
structuring PLC software, standardizing reusable logic, managing
abnormal conditions, documenting design decisions, and validating
functionality through repeatable tests.

---

**Project:** Modular Packaging Line\
**Document Reference:** FDS-001\
**Design Baseline:** Revision 1.2\
**Development Environment:** Studio 5000 Logix Designer / Logix Emulate
v32 and Factory I/O
