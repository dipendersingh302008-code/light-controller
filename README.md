
# Harrow Drone — F4 Flight Controller

### Custom STM32-Based Flight Controller

Harrow Drone is a custom F4 flight controller PCB project based on the STM32F405RGT6 microcontroller.
The aim of this project is to design and develop a basic but fully functioning F4 flight controller, 
with improved hardware and newer iterations planned for the future.


## Demo Link

▶️ [View Interactive PCB Design on EasyEDA](https://easyeda.com/editor#project_id=e4f8db60f1f642d9b5b218d98a41eae7)

## Lapse Link

▶️ [Development Timelapse](https://lapse.hackclub.com/timelapse/MCUHSwvalZcc)

## Project

### 3D PCB Representation

![Harrow Drone 3D PCB](image/3d.png)

### PCB Layout

![Harrow Drone PCB Layout](image/layout.png)

### Circuit Schematic

![Harrow Drone Circuit Schematic](image/semathic.png)

## Repository Structure

| Folder/File | Description |
|---|---|
| BOM File/ | Bill of Materials |
| Gerber File/ | PCB manufacturing files |
| image/ | PCB layout, schematic and 3D representation |
| OBJ STEP Fiel/ | Intended 3D model archive |
| Pick and Place File/ | Component placement data |
| Source File/ | Editable PCB design and SVG file |
| README.md | Project documentation |

## Bill of Materials (BOM)

The following table contains the components listed in the project BOM.

| Component | Designator | Quantity | LCSC Part | Unit Price (USD) |
|---|---|---:|---|---:|
| 100nF Capacitor | C1,C2,C6-C10 | 7 | C9900012713 | N/A |
| 0.1uF Capacitor | C3,C4 | 2 | C9900009346 | N/A |
| 2.2uF Capacitor | C5 | 1 | C9900009346 | N/A |
| SMD LED | LED1,LED2 | 2 | N/A | N/A |
| Red LED 0603 | LED3,LED4 | 2 | C72044 | $0.021 |
| BC817W Transistor | Q1 | 1 | C148104 | $0.031 |
| 432kΩ Resistor | R1-R8 | 8 | C137982 | $0.001 |
| 1kΩ Resistor | R9,R10 | 2 | N/A | N/A |
| DHT-4235A Button | SW1 | 1 | N/A | N/A |
| 1uF Capacitor | U2 | 1 | C9900009346 | N/A |
| MPU-3000 | U3 | 1 | N/A | N/A |
| 0402 Component | U4,U5 | 2 | C9900015844 | N/A |
| NCP1117ST33T3G | U6 | 1 | C26537 | $0.204 |
| 10uF Capacitor | U7,U8 | 2 | C9900008999 | N/A |
| Micro USB Connector | USB1 | 1 | C53207153 | $0.048 |
| 8MHz Resonator | X1 | 1 | C22549 | $0.215 |
| STM32F405RGT6 | U1 | 1 | C15742 | $7.232 |

**Total Component Quantity: 36**

**Known Component Cost Subtotal: $7.78 USD**

## How to Download the PCB Design

### 1. Download the Repository
- Select Download ZIP.

### 2. Access the PCB Design Files

The editable PCB design files are available in the Source File folder.

[View PCB Design Files](Source%20File/)

### 3. Access the Gerber Files

The PCB manufacturing files are available in the Gerber File folder.

[View Gerber Files](Gerber%20File/)

### 4. View the PCB Design

The editable PCB design can be viewed using EasyEDA.

[Open Project in EasyEDA](https://easyeda.com/editor#project_id=e4f8db60f1f642d9b5b218d98a41eae7)
