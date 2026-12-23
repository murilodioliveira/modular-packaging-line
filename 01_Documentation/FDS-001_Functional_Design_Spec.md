# FUNCTIONAL DESIGN SPECIFICATION
## Project 01 — Modular Packaging Line

| Document Information | Description |
|---|---|
| Document ID | FDS-001 |
| Project | Modular Packaging Line |
| Revision | 1.2 |
| Status | Initial Design Baseline |
| Discipline | Industrial Automation |
| PLC Development | Studio 5000 Logix Designer v32 |
| PLC Runtime | Studio 5000 Logix Emulate v32 |
| Emulated Controller | ControlLogix 5570 |
| Process Simulation | Factory I/O |
| HMI Platform | FactoryTalk View |
| Communication | Factory I/O to Logix Emulate — Integration Tested Successfully |

---

# 1. PURPOSE

This document defines the functional requirements, control philosophy, system architecture, operating modes, process sequence, alarms, and testing requirements for the development of a Modular Packaging Line automation system.

The project will be developed as an industrial automation application using Rockwell Automation software and a virtual process environment.

The objective is to demonstrate the complete development lifecycle of an industrial automation solution, including:

- PLC architecture and programming.
- Industrial equipment control.
- Product inspection and tracking.
- Automatic rejection.
- Batch accumulation and transfer.
- HMI development.
- Alarm and fault management.
- Simulation and functional testing.
- Technical documentation.

The application will follow industrial automation engineering practices and use programming structures applicable to real Rockwell Automation installations.

# 2. PROJECT OBJECTIVES

The system shall:

1. Receive products through an infeed conveyor.
2. Detect and inspect products using photoelectric sensors.
3. Identify products that do not meet the defined physical inspection criteria.
4. Automatically reject defective products.
5. Transfer accepted products to a batch accumulation section.
6. Accumulate a configurable number of accepted products.
7. Transfer completed batches to the downstream section.
8. Provide operators with equipment status, commands, alarms, and production information.
9. Detect abnormal operating conditions and support fault recovery.

# 3. SYSTEM DESCRIPTION

The Modular Packaging Line consists of three conveyors and one pneumatic rejection mechanism.

Products enter the system through the infeed conveyor. A photoelectric inspection arrangement evaluates the product's physical profile.

Products that fail the inspection criteria are directed to the reject conveyor. Accepted products continue to the accumulation conveyor, where the system counts the products and forms batches.

When the configured batch quantity is reached, the system executes the batch transfer sequence.

## 3.1 Process Equipment

| Equipment ID | Description | Function |
|---|---|---|
| CV-101 | Infeed Conveyor | Receives products and transports them to the inspection station. |
| CV-102 | Accepted Product Conveyor | Receives accepted products and accumulates the configured batch quantity. |
| CV-103 | Reject Conveyor | Receives rejected products. |
| CY-101 | Pneumatic Reject Pivot Arm | Pushes defective products from the inspection path to the reject conveyor. |

## 3.2 Process Flow

1. Product enters CV-101.
2. PE-101 detects product arrival.
3. The product passes through the inspection sensors.
4. The PLC evaluates the inspection result.
5. Defective products are rejected by CY-101 and transported by CV-103.
6. Accepted products continue to CV-102.
7. The PLC increments the accepted product counter.
8. When the batch quantity is reached, the system confirms batch transfer and prepares for the next batch.

The detailed mechanical arrangement, product spacing, accumulation method, and batch separation mechanism will be defined during the Process Flow Diagram and mechanical concept development.

# 4. DESIGN BASIS AND ASSUMPTIONS

The initial design is based on the following assumptions:

- Products travel in a single-file arrangement.
- Products maintain sufficient spacing for reliable detection and rejection.
- Products do not overlap at the inspection or rejection stations.
- The inspection process evaluates physical product profile using photoelectric sensors.
- The inspection system does not represent a complete quality-control inspection.
- Batch quantity is configurable through the HMI.
- The initial batch quantity is 10 products.
- The configurable batch range is 1 to 50 products.
- Conveyor operation is controlled through PLC logic.
- The pneumatic rejection mechanism uses an extend/retract cylinder arrangement.
- The system operates as a simulated industrial process.
- The final mechanical arrangement will be validated during detailed process design.

# 5. CONTROL SYSTEM ARCHITECTURE

## 5.1 PLC Development Platform

The application shall be developed using:

- Studio 5000 Logix Designer v32.
- Studio 5000 Logix Emulate v32.
- Emulated ControlLogix 5570 controller.

The selected controller is the emulation target and represents the intended Rockwell control architecture for this project.

The PLC application shall use standard Rockwell programming structures, including:

- Ladder Diagram primarialy, Structured-Text for state/sequence/data-handling routines.
- User-Defined Data Types (UDTs).
- Add-On Instructions (AOIs).
- Structured routines and program organization.
- Controller and program-scoped tags.
- Alarm and diagnostic structures.

The project shall prioritize modularity, readability, maintainability, and reusability.

## 5.2 Simulation Platform

Factory I/O shall represent the physical packaging process.

The simulation shall include:

- Three conveyor sections.
- Product objects.
- Photoelectric sensors.
- Pneumatic rejection mechanism.
- Product accumulation and transfer arrangement.
- Simulated equipment feedback.

The integration between Factory I/O and Studio 5000 Logix Emulate v32 has been successfully tested.

The validated communication arrangement shall be maintained as the baseline for the project.

## 5.3 HMI Platform

FactoryTalk View shall provide the operator interface.

The HMI shall allow operators to:

- Monitor equipment status.
- Select operating modes.
- Execute authorized manual commands.
- Monitor production quantities.
- Configure batch quantity.
- View active and historical alarms.
- Monitor system diagnostics.

The specific FactoryTalk View edition and runtime configuration shall be defined according to software availability and compatibility.

## 5.4 Simulation Limitations

The project is a software-based emulation and process simulation.

The following limitations shall be documented:

- No physical PLC hardware is included.
- No physical I/O modules are included.
- No physical electrical panel is included.
- Safety functions are represented for simulation purposes only.
- Real equipment performance and electrical characteristics are not validated.
- Network behavior may differ from a physical industrial installation.
- Simulation results do not constitute safety certification or commissioning approval.

The PLC application shall nevertheless follow industrial programming and documentation practices.

# 6. I/O AND EQUIPMENT DEFINITION

## 6.1 Digital Inputs

| Tag | Description | Function |
|---|---|---|
| PE_101 | Product Infeed Sensor | Detects product arrival. |
| PE_102 | Inspection Entry Sensor | Detects product entering inspection area. |
| PE_103 | Inspection Sensor 1 | Measures the first physical profile condition. |
| PE_104 | Inspection Sensor 2 | Measures the second physical profile condition. |
| PE_105 | Reject Position Sensor | Confirms product position at rejection station. |
| PE_106 | Accepted Product Sensor | Detects product entering the accepted product section. |
| LS_101 | Cylinder Retracted Sensor | Confirms cylinder retracted position. |
| LS_102 | Cylinder Extended Sensor | Confirms cylinder extended position. |
| DI_010 | CV-101 Motor Feedback | Simulated motor running feedback. |
| DI_011 | CV-102 Motor Feedback | Simulated motor running feedback. |
| DI_012 | CV-103 Motor Feedback | Simulated motor running feedback. |
| DI_013 | CV-101 Motor Fault | Simulated motor fault status. |
| DI_014 | CV-102 Motor Fault | Simulated motor fault status. |
| DI_015 | CV-103 Motor Fault | Simulated motor fault status. |
| DI_016 | Pneumatic Supply Healthy | Simulated pneumatic supply status. |
| DI_017 | Safety System Healthy | Simulated safety-system status. |

## 6.2 Digital Outputs

| Tag | Description | Function |
|---|---|---|
| DO_001 | CV-101 Motor Command | Controls infeed conveyor. |
| DO_002 | CV-102 Motor Command | Controls accepted product conveyor. |
| DO_003 | CV-103 Motor Command | Controls reject conveyor. |
| DO_004 | CY-101 Extend Command | Activates cylinder extension. |
| DO_005 | CY-101 Retract Command | Activates cylinder retraction. |

The I/O list represents logical signals used by the simulated process. Physical module selection and electrical design are outside the current project scope.

# 7. PLC PROGRAM ORGANIZATION

The PLC application shall use a modular program structure.

## 7.1 Proposed Programs

| Program | Description |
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
| P98_HMI_Interface | Where the HMI commands are received and status are sended |
| P99_IO_Out | Sends the outputs signals |

## 7.2 Proposed User-Defined Data Types

| UDT | Description |
|---|---|
| UDT_Motor | Motor command, feedback, status, and fault information. |
| UDT_Conveyor | Conveyor operating status and control information. |
| UDT_Photoeye | Photoelectric sensor state and diagnostics. |
| UDT_Cylinder | Pneumatic cylinder commands and position feedback. |
| UDT_Alarm | Alarm status, acknowledgment, and reset information. |
| UDT_Product | Product identification, tracking, and inspection result. |
| UDT_Batch | Batch quantity, product count, and batch status. |

## 7.3 Proposed Add-On Instructions

| AOI | Description |
|---|---|
| AOI_MotorControl | Standardized motor control. |
| AOI_ConveyorControl | Conveyor operating sequence and status management. |
| AOI_PhotoeyeMonitoring | Photoelectric sensor monitoring and fault detection. |
| AOI_CylinderControl | Pneumatic cylinder sequencing and timeout monitoring. |
| AOI_AlarmManagement | Standardized alarm handling. |

These structures are proposed design standards. Their detailed interfaces and implementation will be defined during PLC software development.

# 8. OPERATING MODES

The system shall provide three operating modes.

## 8.1 Automatic Mode

In Automatic Mode, the PLC controls the complete packaging process.

The system shall:

- Start the process according to the defined sequence.
- Detect incoming products.
- Perform product inspection.
- Execute automatic rejection.
- Count accepted products.
- Accumulate the configured batch quantity.
- Execute batch transfer.
- Monitor equipment conditions and alarms.

## 8.2 Manual Mode

Manual Mode shall allow authorized operators to control individual equipment devices through the HMI.

Available commands shall include:

- Conveyor start and stop.
- Cylinder extend and retract.
- Equipment status monitoring.

Manual commands shall be subject to appropriate permissives and interlocks.

## 8.3 Maintenance Mode

Maintenance Mode shall support equipment testing and troubleshooting.

The system shall provide controlled access to individual equipment commands and diagnostic information.

Maintenance Mode shall not bypass safety requirements or permit unsafe equipment operation.

# 9. AUTOMATIC PROCESS SEQUENCE

## 9.1 System Initialization

1. PLC initializes internal system states.
2. Equipment feedback is evaluated.
3. Active faults are checked.
4. System verifies required permissives.
5. System transitions to READY when all required conditions are satisfied.

## 9.2 Conveyor Startup

1. Operator requests automatic operation.
2. PLC verifies system permissives.
3. CV-101, CV-102, and CV-103 start according to the approved startup sequence.
4. Motor feedback is monitored.
5. System transitions to RUNNING.

## 9.3 Product Inspection

1. PE-101 detects product arrival.
2. Product tracking logic registers the product.
3. PE-103 and PE-104 evaluate the physical profile.
4. PLC classifies the product as accepted or rejected.
5. Classification is associated with the tracked product.

The inspection criteria shall be defined during detailed process design.

## 9.4 Product Rejection

1. PLC identifies a rejected product.
2. Product tracking confirms its position at the rejection station.
3. CY-101 receives an extension command.
4. LS-102 confirms cylinder extension.
5. Product is directed to CV-103.
6. Cylinder receives a retract command.
7. LS-101 confirms the retracted position.
8. The rejection sequence is completed.

The system shall monitor cylinder movement and generate an alarm if the expected position feedback is not received within the configured timeout.

## 9.5 Accepted Product Accumulation

1. Accepted products continue to CV-102.
2. PE-106 detects product entry.
3. PLC increments the accepted product counter.
4. The system evaluates the current batch quantity.
5. When the configured quantity is reached, the system transitions to BATCH_COMPLETE.

The physical accumulation and separation method shall be defined during detailed process design.

## 9.6 Batch Transfer

1. PLC confirms batch completion.
2. System verifies downstream availability.
3. Batch counter is reset after successful transfer.
4. System returns to READY for the next batch.

The batch transfer information, is going to be simulated was another part of the line sends a signal to inform that the pallet is finished and is ready to receive another batch.

## 9.7 Startup Sequence

The startup sequence will begin with the last conveyor, then when this conveyor is running the previous conveyor will start.

## 9.8 Shutdown Sequence

The shutdown sequence will be the opposite from the startup sequence. Turning off the first conveyor of the line and subsequentialy the following until the last conveyor.

# 10. SYSTEM STATES

The PLC application shall use a state-based process sequence.

| State | Description |
|---|---|
| IDLE | System stopped and awaiting commands. |
| STARTING | Equipment startup sequence active. |
| READY | System available for automatic operation. |
| RUNNING | Normal production sequence active. |
| STOPPING | Controlled equipment shutdown active. |
| FAULTED | System fault detected. |
| RECOVERY | Fault recovery procedure active. |

State transitions shall be based on defined commands, equipment feedback, permissives, and process conditions.

# 11. BATCH MANAGEMENT

The batch quantity shall be configurable through the HMI.

| Parameter | Initial Value |
|---|---|
| Default batch quantity | 10 products |
| Minimum quantity | 1 product |
| Maximum quantity | 50 products |
| Counter increment | One per accepted product |
| Counter reset | After confirmed batch transfer |

Rejected products shall not contribute to the accepted product batch count.

The PLC shall prevent invalid batch quantities from being applied.

# 12. ALARM AND FAULT MANAGEMENT

The system shall provide standardized alarm detection and management.

## 12.1 Proposed Alarms

| Alarm ID | Description | Severity / Class |
|---|---|---|
| ALM-001 | Emergency Stop Active | High / 1000|
| ALM-002 | CV-101 Motor Fault | Medium / 500|
| ALM-003 | CV-102 Motor Fault | Medium / 500|
| ALM-004 | CV-103 Motor Fault | Medium / 500|
| ALM-005 | CY-101 Extension Timeout | Medium / 500|
| ALM-006 | CY-101 Retraction Timeout | Medium / 500|
| ALM-007 | Product Jam Detected | High / 750|
| ALM-008 | Inspection Sensor Fault | Medium / 500|
| ALM-009 | Product Rejection Not Confirmed | Medium / 500|
| ALM-010 | Batch Transfer Timeout | Medium / 500|
| ALM-011 | Downstream Equipment Unavailable | High / 750|
| ALM-012 | Invalid Batch Quantity | Low / 200|
| ALM-013 | Product Tracking Inconsistency | Medium / 500|
| ALM-014 | Manual Mode Active | Low / 350|
| ALM-015 | Inspection Bypass Active | Low / 350|

## 12.2 Alarm Management Requirements

The PLC shall:

- Detect abnormal operating conditions.
- Activate corresponding alarm bits.
- Provide alarm descriptions to the HMI.
- Record alarm status and acknowledgment.
- Prevent unsafe or invalid process transitions.
- Require appropriate recovery actions before restarting affected equipment.

Alarm priorities and detailed reset conditions shall be defined during software development.

# 13. INTERLOCKS AND PERMISSIVES

The application shall implement appropriate interlocks to protect the process and prevent invalid sequences.

Examples include:

- Conveyor startup permissives.
- Motor fault interlocks.
- Cylinder position interlocks.
- Product tracking validation.
- Rejection sequence permissives.
- Batch transfer permissives.
- Downstream availability checks.
- System fault interlocks.

Safety-related functions shall not rely on standard PLC logic.

The simulated emergency stop and safety-system status are intended only to demonstrate process behavior. They do not represent a certified safety architecture.

# 14. HMI REQUIREMENTS

The HMI shall provide a clear operator interface.

## 14.1 Overview Screen

Shall display:

- General system status.
- Operating mode.
- Conveyor status.
- Product inspection status.
- Rejection mechanism status.
- Batch progress.
- Active alarms.

## 14.2 Manual Control Screen

Shall provide:

- Individual conveyor commands.
- Pneumatic cylinder commands.
- Equipment feedback.
- Manual mode indication.
- Command permissive status.

## 14.3 Production Screen

Shall display:

- Total products detected.
- Accepted product quantity.
- Rejected product quantity.
- Current batch quantity.
- Configured batch setpoint.
- Completed batches.

## 14.4 Alarm Screen

Shall display:

- Active alarms.
- Alarm descriptions.
- Alarm timestamps, where supported.
- Alarm acknowledgment status.
- Alarm reset status.

## 14.5 Configuration Screen

Shall allow authorized users to configure:

- Batch quantity.
- Relevant process parameters.
- Inspection settings, as defined during detailed design.

# 15. TIMER AND PROCESS PARAMETERS

The following values are initial engineering assumptions and shall be validated during simulation.

| Parameter | Initial Value |
|---|---|
| Conveyor startup timeout | 3 seconds |
| Cylinder extension timeout | 2 seconds |
| Cylinder retraction timeout | 2 seconds |
| Product detection timeout | 5 seconds |
| Batch transfer timeout | 10 seconds |
| Rejection confirmation timeout | 3 seconds |

The final timer values shall account for the simulated equipment behavior and process sequence.

# 16. SAFETY CONSIDERATIONS

The project is a simulation and does not include physical safety-system design.

The following principles shall nevertheless be represented:

- Emergency stop status monitoring.
- Equipment permissives.
- Controlled startup and shutdown.
- Appropriate interlocks.
- Fault handling and recovery.
- Separation of standard control logic from safety-related functions.

In a real industrial installation, safety functions must be designed, validated, and implemented according to the applicable standards and risk assessment.

# 17. FACTORY ACCEPTANCE TEST

The system shall undergo functional testing within the simulation environment.

## 17.1 Proposed FAT Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| FT-001 | PLC initialization | System initializes correctly. |
| FT-002 | Automatic mode selection | Automatic mode becomes active when permitted. |
| FT-003 | Manual mode selection | Manual mode becomes active. |
| FT-004 | Conveyor startup | All required conveyors start correctly. |
| FT-005 | Conveyor shutdown | Conveyors stop according to the defined sequence. |
| FT-006 | Product detection | Product arrival is registered. |
| FT-007 | Accepted product inspection | Product is classified as accepted. |
| FT-008 | Rejected product inspection | Product is classified as rejected. |
| FT-009 | Product rejection | Rejection mechanism operates correctly. |
| FT-010 | Cylinder extension timeout | Alarm is generated when extension feedback is missing. |
| FT-011 | Cylinder retraction timeout | Alarm is generated when retraction feedback is missing. |
| FT-012 | Accepted product counting | Accepted product counter increments correctly. |
| FT-013 | Batch quantity configuration | HMI accepts valid batch quantities. |
| FT-014 | Invalid batch quantity | System rejects invalid values. |
| FT-015 | Batch completion | Batch completion occurs at the configured quantity. |
| FT-016 | Batch transfer | Transfer sequence operates correctly. |
| FT-017 | Motor fault | Corresponding alarm and interlock activate. |
| FT-018 | Product tracking inconsistency | System detects inconsistent tracking conditions. |
| FT-019 | Downstream unavailable | Batch transfer is inhibited. |
| FT-020 | Alarm acknowledgment and recovery | Alarm management and recovery operate correctly. |

Additional tests may be added during detailed design and PLC development.

# 18. PROJECT DELIVERABLES

The project shall include the following engineering deliverables:

| Document ID | Deliverable | Description |
|---|---|---|
| FDS-001 | Functional Design Specification | Functional and technical requirements. |
| PFD-001 | Process Flow Diagram | Process layout and material flow. |
| IOL-001 | I/O List | Complete logical I/O definition. |
| HWA-001 | Hardware and Software Architecture | System architecture and software environment. |
| SFD-001 | Software Functional Description | Detailed PLC functional behavior. |
| STD-001 | Software Technical Design | PLC structure, tags, UDTs, AOIs, and routines. |
| ALL-001 | Alarm List | Alarm definitions and priorities. |
| FAT-001 | Factory Acceptance Test | Functional test procedures. |
| TST-001 | Test Report | Recorded test results and evidence. |
| OMM-001 | Operation and Maintenance Manual | Operating procedures and troubleshooting guidance. |

# 19. PROJECT SCOPE AND EXCLUSIONS

## 19.1 Included

- PLC software development.
- Rockwell automation architecture.
- Factory I/O process simulation.
- HMI development.
- Equipment control.
- Product tracking.
- Product inspection.
- Automatic rejection.
- Batch management.
- Alarm and diagnostic management.
- Functional testing.
- Technical documentation.

## 19.2 Excluded

- Physical control panel construction.
- Physical PLC and I/O hardware installation.
- Electrical installation and field wiring.
- Pneumatic hardware installation.
- Actual safety certification.
- Production commissioning.
- MES and ERP integration.
- Product sealing.
- Robotic palletizing.
- Full product quality inspection.

# 20. DESIGN BASELINE AND REVISION CONTROL

This document establishes the initial functional and technical design baseline for Project 01.

The following decisions are established for Revision 1.0:

1. The project uses a Rockwell Automation programming environment.
2. Studio 5000 Logix Designer v32 is the PLC development platform.
3. Studio 5000 Logix Emulate v32 is the PLC runtime.
4. The emulated controller is a ControlLogix 5570.
5. Factory I/O represents the physical process.
6. Factory I/O integration with Logix Emulate has been successfully tested.
7. FactoryTalk View is the selected HMI platform.
8. The process consists of three conveyors and one pneumatic rejection mechanism.
9. Batch quantity is configurable from 1 to 50 products.
10. The initial batch quantity is 10 products.

The successful communication test is recorded as part of the initial project baseline and does not require a revision increase.

Future changes to approved functional requirements, process architecture, or technical design shall be evaluated through document revision control.

**Current Document Revision: 1.0**

---

# 21. NEXT ENGINEERING PHASE

Following approval of this FDS, the project shall proceed to the detailed process design phase.

The next deliverable will be PFD-001 — Process Flow Diagram.

This phase shall define:

- Physical conveyor arrangement.
- Product movement and spacing.
- Photoelectric sensor locations.
- Inspection station configuration.
- Pneumatic rejection station arrangement.
- Accepted product accumulation method.
- Batch separation and transfer mechanism.
- Equipment interaction and process sequence.

The detailed design shall resolve the mechanical and process assumptions identified in this FDS before implementation of the complete PLC application.