# ⚡ 12V 5A Isolated Flyback SMPS Power Supply

![KiCad](https://img.shields.io/badge/Design-KiCad-blue)
![Power](https://img.shields.io/badge/Output-12V%205A-brightgreen)
![Topology](https://img.shields.io/badge/Topology-Isolated%20Flyback-orange)
![Input](https://img.shields.io/badge/Input-220VAC-red)
![PCB](https://img.shields.io/badge/PCB-4%20Layer-purple)
![Status](https://img.shields.io/badge/Status-Prototype-yellow)
![Safety](https://img.shields.io/badge/High%20Voltage-Caution-critical)
![Open Hardware](https://img.shields.io/badge/Open%20Hardware-KiCad-lightgrey)

---

## 📌 Project Overview

⚡ A **prototype 60W isolated flyback SMPS PCB design** created in **KiCad**, converting **220V AC mains input** to a regulated **12V DC 5A output** using **TOP227YN**, **TL431 voltage regulation**, **PC817 optocoupler feedback isolation**, and an **ER34 flyback transformer topology**.

This project focuses on offline switch mode power supply design, isolated flyback converter architecture, 4-layer PCB layout, high-voltage routing, high-current output routing, creepage/clearance planning, and KiCad-based hardware documentation.

> ⚠️ **Important:**  
> This is a prototype and educational PCB design project.  
> It is not a certified commercial power supply.

---

## ⭐ Repository Description

⚡ Prototype 60W isolated flyback SMPS PCB design in KiCad, converting 220VAC to regulated 12VDC 5A using TOP227YN, TL431, PC817 feedback isolation, and ER34 transformer topology.

---

## ⚙️ Electrical Specifications

| Parameter | Value |
|---|---|
| Input Voltage | 220V AC |
| Rectified DC Bus | Approximately 310V DC |
| Output Voltage | 12V DC |
| Output Current | 5A |
| Output Power | 60W |
| Topology | Isolated Flyback |
| Switching IC | TOP227YN |
| Feedback Method | TL431 + PC817 Optocoupler |
| Transformer Core | ER34 / 17 / 11 |
| PCB Design Software | KiCad |
| PCB Layers | 4 Layer PCB |
| Project Status | Prototype / Educational Design |

---

## 🖼️ Project Preview

### 🔌 Schematic Design
<img width="1426" height="611" alt="image" src="https://github.com/user-attachments/assets/5a39abc6-4366-4208-82b9-5625592e516d" />

![Schematic](images/schematic.png)

### 🧩 PCB Layout 

<img width="1066" height="582" alt="image" src="https://github.com/user-attachments/assets/ad6e8c89-7260-460f-baf0-2c2fbab82c46" />
<img width="1446" height="776" alt="image" src="https://github.com/user-attachments/assets/89c451cd-e66a-499a-9fcc-aa230329a9f7" />

![PCB Layout](images/pcb-layout-top.png)


### 🧊 3D PCB View

<img width="1082" height="670" alt="image" src="https://github.com/user-attachments/assets/0676519c-8a6b-4810-91b0-747668b7b003" />
<img width="1116" height="785" alt="image" src="https://github.com/user-attachments/assets/6b7d621f-0a93-4ccd-81cb-127f98469f40" />
<img width="1075" height="748" alt="image" src="https://github.com/user-attachments/assets/d223ac46-8891-4443-b410-829878dc5589" />
<img width="619" height="850" alt="image" src="https://github.com/user-attachments/assets/07c34d42-3dee-4e6b-803a-26071cb96a3d" />
<img width="966" height="858" alt="image" src="https://github.com/user-attachments/assets/232c1efa-09e7-484a-b3ef-3df87b092e07" />
<img width="1239" height="677" alt="image" src="https://github.com/user-attachments/assets/d1766075-9210-49e7-b4fe-cf1c336cc0d9" />

![3D View](images/pcb-3d-front.png)


---

## 🧠 Circuit Architecture

```text
The SMPS is divided into the following functional sections:

AC Input
   ↓
Fuse Protection
   ↓
NTC Inrush Limiter
   ↓
EMI Filter
   ↓
Bridge Rectifier
   ↓
High Voltage DC Bus
   ↓
TOP227YN Flyback Switching Stage
   ↓
ER34 Flyback Transformer
   ↓
Schottky Rectification
   ↓
LC Output Filter
   ↓
12V DC Output
   ↓
TL431 + PC817 Feedback Regulation# ⚡ 12V 5A Isolated Flyback SMPS Power Supply
```

---
## 🔌 Circuit Sections

### 1. AC Input Protection Stage

The AC input stage includes the mains input terminals, fuse protection, NTC thermistor, EMI common mode choke, and X2 safety capacitors. This section protects the power supply from overcurrent conditions, limits inrush current, and reduces conducted EMI.

Main components:

| Reference | Component           |
| --------- | ------------------- |
| H1 / H2   | AC input terminals  |
| F1        | 3A Fuse             |
| TH1       | NTC thermistor      |
| L1        | Common mode choke   |
| C1 / C2   | 0.1µF X2 capacitors |

---

### 2. Bridge Rectifier Stage

The bridge rectifier converts the 220V AC input into high-voltage DC.

```text
220V AC × 1.414 ≈ 310V DC
```

Main component:

| Reference | Component               |
| --------- | ----------------------- |
| D1        | KBL408 Bridge Rectifier |

---

### 3. Primary High-Voltage DC Bus

The high-voltage DC bus is filtered using a large electrolytic capacitor.

| Reference | Value        | Function                          |
| --------- | ------------ | --------------------------------- |
| C3        | 150µF / 400V | Primary high-voltage DC filtering |

This capacitor stores energy for the switching stage. Since the rectified voltage is around 310V DC, a 400V-rated capacitor is required.

---

### 4. Flyback Switching Stage

The main switching section uses the **TOP227YN** offline flyback switch IC.

| Reference | Component |
| --------- | --------- |
| U1        | TOP227YN  |

The switching stage drives the primary winding of the flyback transformer.

Critical primary loop:

```text
C3+ → Transformer Primary → TOP227YN → C3-
```

This loop must be short and compact to reduce EMI, switching noise, voltage spikes, and power loss.

---

### 5. Snubber Network

The snubber circuit suppresses voltage spikes caused by transformer leakage inductance.

Main components:

| Reference | Component                          |
| --------- | ---------------------------------- |
| D3        | UF5207 / FR207 fast recovery diode |
| R5        | 47Ω / 3W resistor                  |
| C5        | 4.7nF high-voltage capacitor       |

Snubber loop:

```text
Transformer Primary → Fast Recovery Diode → RC Snubber Network → Primary Bus
```

The snubber parts should be placed close to the transformer primary and TOP227YN switching node.

---

### 6. Flyback Transformer

The transformer provides galvanic isolation and energy transfer between the primary and secondary sides.

| Reference | Component                      |
| --------- | ------------------------------ |
| T1 / TR1  | ER34/17/11 Flyback Transformer |

Transformer details:

```text
Core Type: ER34 / 17 / 11
Topology: Isolated Flyback
Primary Winding: High-voltage switching side
Secondary Winding: 12V output side
Auxiliary Winding: Controller / feedback support
```

Example winding reference:

```text
Primary winding:   Pins 1 - 4
Secondary winding: Pins 2 - 6
Auxiliary winding: Pins 3 - 7
```

> Always verify transformer winding direction, polarity dots, inductance, air gap, insulation, and pin mapping before real power testing.

---

### 7. Secondary Rectification Stage

The transformer secondary output is rectified using a high-current Schottky diode.

| Reference | Component                    |
| --------- | ---------------------------- |
| D5 / VD4  | MBR20100 Dual Schottky Diode |

Critical secondary loop:

```text
Transformer Secondary → Schottky Rectifier → C6 → Transformer Secondary
```

This loop carries high-frequency pulsed current, so it should be short and wide.

---

### 8. Output Filter Stage

The output filter smooths the rectified secondary waveform into stable 12V DC.

| Reference | Value        | Function                         |
| --------- | ------------ | -------------------------------- |
| C6        | 1000µF / 25V | First secondary output capacitor |
| L2        | 3.3µH        | Output filter inductor           |
| C7        | 1000µF / 25V | Final output capacitor           |

Output filter path:

```text
Schottky Rectifier → C6 → L2 → C7 → 12V DC Output
```

For 5A output current, this path should use wide copper zones or very wide traces.

---

### 9. Feedback Regulation Stage

The output voltage is regulated using a TL431 reference and PC817 optocoupler.

| Reference | Component                    |
| --------- | ---------------------------- |
| U2        | PC817 Optocoupler            |
| U3        | TL431 Programmable Reference |

Feedback operation:

```text
12V Output → Resistor Divider → TL431 → PC817 LED → TOP227YN Control Pin
```

The PC817 transfers the feedback signal from the secondary side to the primary side while maintaining galvanic isolation.

---

## 🔧 Main ICs and Semiconductor Parts

| Part                    | Description                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| TOP227YN                | Integrated offline flyback switch IC used as the main primary-side switching controller                      |
| PC817                   | Optocoupler used to transfer feedback signal from secondary side to primary side while maintaining isolation |
| TL431                   | Programmable shunt regulator used for accurate 12V feedback regulation                                       |
| KBL408                  | Bridge rectifier used to convert 220V AC input into high-voltage DC                                          |
| MBR20100                | Dual Schottky diode used for high-current secondary rectification                                            |
| UF5407 / FR207 / UF5207 | Fast recovery diodes used in snubber and auxiliary sections                                                  |

---

## 🔋 Capacitors Used

| Ref | Value  |  Voltage Rating | Purpose                                |
| --- | ------ | --------------: | -------------------------------------- |
| C1  | 0.1µF  | X2 safety rated | AC input EMI filtering                 |
| C2  | 0.1µF  | X2 safety rated | AC input EMI filtering                 |
| C3  | 150µF  |            400V | Primary high-voltage DC bus filtering  |
| C4  | 47µF   |             63V | TOP227YN control / auxiliary filtering |
| C5  | 4.7nF  |    High voltage | Primary snubber capacitor              |
| C6  | 1000µF |             25V | First secondary output capacitor       |
| C7  | 1000µF |             25V | Final secondary output capacitor       |
| C8  | 0.1µF  |   50V or higher | Auxiliary / filter capacitor           |
| C9  | 100nF  |   50V or higher | TL431 feedback compensation capacitor  |

> For C1 and C2, use real **X2 safety-rated capacitors**, not normal ceramic or random film capacitors.

---

## 🔩 Resistors Used

| Ref |    Value | Function                         |
| --- | -------: | -------------------------------- |
| R2  |     6.8Ω | TOP227YN control/source network  |
| R3  |    330kΩ | Input bleed / discharge resistor |
| R4  |    680kΩ | Startup / bleed resistor         |
| R5  | 47Ω / 3W | Primary snubber resistor         |
| R6  |     22kΩ | Optocoupler feedback resistor    |
| R7  |     560Ω | TL431 feedback network           |
| R8  |      3kΩ | TL431 divider resistor           |
| R9  |     12kΩ | TL431 divider resistor           |
| R10 |     330Ω | LED / feedback resistor          |
| R11 |    3.3kΩ | Output sensing / load resistor   |
| R12 |    4.7kΩ | LED current limiting resistor    |

---

## 🧲 Magnetic Components

| Ref | Component                      | Function                                        |
| --- | ------------------------------ | ----------------------------------------------- |
| L1  | Common Mode Choke              | Reduces conducted EMI from the AC input side    |
| L2  | 3.3µH High-Current Inductor    | Filters the 12V DC output                       |
| T1  | ER34/17/11 Flyback Transformer | Provides energy transfer and galvanic isolation |

Transformer reference:

```text
Core Type: ER34 / 17 / 11
Topology: Isolated Flyback
Primary Winding: High-voltage switching side
Secondary Winding: 12V output side
Auxiliary Winding: Controller / feedback support
```

---

## 🔌 Connectors and Terminals

| Ref | Name     | Description                          |
| --- | -------- | ------------------------------------ |
| H1  | IN AC +  | AC input terminal marking            |
| H2  | IN AC -  | AC input terminal marking            |
| H3  | OUT DC + | 12V positive output terminal marking |
| H4  | OUT DC - | 12V negative output terminal marking |

For real hardware, use properly rated connectors:

```text
AC Input Connector: 250VAC rated terminal block
DC Output Connector: 5A or higher rated terminal block
```

---

## 🧱 PCB Design Overview

The PCB is arranged in a clear left-to-right power flow:

```text
Left Side   : AC input and primary high-voltage section
Center      : Transformer and isolation boundary
Right Side  : Isolated 12V DC output section
```

Placement strategy:

```text
AC Input → Fuse → EMI Filter → Bridge Rectifier → Bulk Capacitor
→ TOP227YN → Transformer → Schottky Diode → LC Filter → 12V Output
```

The PCB includes silkscreen labels for AC input, DC output, KiCad branding, open hardware marking, and project identification.

---

## 🔐 Isolation Strategy

This design separates the PCB into two electrical regions:

```text
Primary Side:
220V AC input, bridge rectifier, high-voltage DC bus, TOP227YN, transformer primary

Secondary Side:
Schottky rectifier, output capacitors, TL431, LED, 12V output
```

The grounds are separate:

```text
Primary Ground:   PGND / HV_GND
Secondary Ground: SGND / OUT_GND
```

Important isolation rules:

* Primary and secondary grounds must not be directly connected.
* Copper pours must not cross the isolation gap.
* Internal planes must be split.
* No vias should be placed inside the isolation barrier.
* Only the transformer and optocoupler are allowed to cross the isolation boundary.
* Creepage and clearance must be manually checked on all copper layers.
* The isolation gap must be maintained on top, bottom, and inner layers.

---

## 🧾 Full BOM Summary

| Category                | Parts                                                  |
| ----------------------- | ------------------------------------------------------ |
| Protection              | Fuse, NTC thermistor                                   |
| EMI Filter              | Common mode choke, X2 capacitors                       |
| Rectification           | KBL408 bridge rectifier                                |
| Primary Storage         | 150µF 400V capacitor                                   |
| Switching               | TOP227YN                                               |
| Snubber                 | Fast diode, 47Ω resistor, 4.7nF HV capacitor           |
| Isolation               | ER34 transformer, PC817 optocoupler                    |
| Secondary Rectification | MBR20100 Schottky diode                                |
| Output Filtering        | 1000µF capacitors, 3.3µH inductor                      |
| Feedback                | TL431, PC817, resistor divider, compensation capacitor |
| Indicator               | LED and current-limiting resistor                      |
| Mechanical              | Mounting holes and PCB terminals                       |

---

## ⚠️ Component Safety Notes

* Use **X2 safety capacitors** for AC input EMI capacitors.
* Use a **400V or higher electrolytic capacitor** for the primary DC bus.
* Use **low-ESR output capacitors** for the 12V output side.
* Use a Schottky diode with enough current and reverse-voltage rating.
* Use a properly designed flyback transformer with correct air gap and isolation.
* Use a fuse before the primary circuit.
* Verify all semiconductor pinouts before soldering.
* Keep TOP227YN and MBR20100 thermally managed.
* Do not replace safety-rated components with random low-cost parts.
* Do not test directly from mains without proper current limiting and isolation.

---

## ⚠️ Safety Warning

> ⚠️ **Danger: This project operates directly from 220V AC mains voltage.**

This PCB contains lethal voltage levels. Incorrect design, assembly, routing, or testing can cause:

* Electric shock
* Fire
* Component explosion
* PCB damage
* Equipment damage
* Serious injury or death

Safety requirements before testing:

* Use an isolation transformer.
* Use a current-limited AC source.
* Use a series bulb limiter for first power-up.
* Do not touch the PCB while powered.
* Discharge the primary bulk capacitor before handling.
* Use proper insulated probes.
* Test with dummy loads first.
* Do not connect expensive electronics during initial testing.
* Use a proper enclosure for real operation.
* Validate creepage, clearance, thermal performance, and isolation.

This design is provided for educational and prototype purposes only.

---

## 📚 Learning Objectives

This project helps understand:

* Offline SMPS design
* Flyback converter topology
* Transformer isolation
* Primary-side switching
* Secondary-side rectification
* TL431 feedback regulation
* Optocoupler feedback isolation
* High-voltage PCB safety
* Creepage and clearance
* 4-layer PCB stack-up planning
* High-current trace routing
* KiCad PCB design workflow
* Power electronics prototyping

---

## 🧯 Disclaimer

This project is an educational hardware design and PCB layout exercise.
It should not be used in commercial, industrial, or safety-critical applications without proper electrical safety testing, regulatory compliance, and professional validation.

The author is not responsible for damage, injury, or failure caused by incorrect construction, testing, or use of this design.

---

## 👨‍💻 Author

Designed by **Fernando S.M.H.G.**

Created using **KiCad**.

---

## ⭐ Support

If this project helped you understand SMPS PCB design, consider starring the repository.
