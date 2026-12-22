# Day 05 – CMOS Inverter Robustness: Power Supply and Device Variations

## Index

1. [Introduction](#1-introduction)
2. [Experiment 1 – Power Supply Variation (D5SK1)](#2-experiment-1--power-supply-variation-d5sk1)
   - [Effect of Supply Voltage](#21-effect-of-supply-voltage)
   - [Advantages and Disadvantages of Low Supply Voltage](#22-advantages-and-disadvantages-of-low-supply-voltage)
   - [NGSpice Simulation – Supply Variation](#23-ngspice-simulation--supply-variation)
3. [Experiment 2 – Device Variation (D5SK2)](#3-experiment-2--device-variation-d5sk2)
   - [Etching Process Variation](#31-etching-process-variation)
   - [Gate Oxide Thickness Variation](#32-gate-oxide-thickness-variation)
   - [PMOS and NMOS Strength Variations](#33-pmos-and-nmos-strength-variations)
   - [NGSpice Simulation – Device Variation](#34-ngspice-simulation--device-variation)
4. [Key Learnings](#4-key-learnings)
5. [Conclusion](#5-conclusion)

---

## 1. Introduction

Day 05 focuses on evaluating CMOS inverter robustness under **power supply and device variations** using NGSpice and the SKY130 PDK.

The study covers two experiments:

- CMOS inverter robustness under power supply variations.
- CMOS inverter robustness under device variations.

The objective is to understand how variations in supply voltage, transistor geometry, gate oxide thickness, and transistor drive strength influence CMOS inverter performance.

## 2. Experiment 1 – Power Supply Variation 

### 2.1 Effect of Supply Voltage

The dynamic power consumption of a CMOS circuit is given by:

```
P_dynamic = αCₗVDD^2f
```

Where:

- α – Switching activity factor
- Cₗ – Load capacitance
- VDD – Supply voltage
- f – Operating frequency

Dynamic power consumption is proportional to the square of the supply voltage. Therefore, reducing the supply voltage significantly reduces dynamic power consumption.

### 2.2 Advantages and Disadvantages of Low Supply Voltage

**Advantages:**

- Lower dynamic power consumption.
- Reduced switching energy.
- Improved energy efficiency.

**Disadvantages:**

- Reduced transistor drive current.
- Increased propagation delay.
- Possible reduction in noise margins.

### 2.3 NGSpice Simulation – Supply Variation

The CMOS inverter was simulated using different supply voltage levels through DC sweep analysis.

**Simulation Parameters**

| Parameter | Value |
|---|---:|
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |
| Temperature | 27°C |
| Supply Voltage | 0.8 V – 1.8 V |

**Objective:**

To compare the Voltage Transfer Characteristics (VTC) of the CMOS inverter at different supply voltages and understand the effect of supply voltage scaling on inverter operation.

### Simulation Netlist

<img width="1917" height="1077" alt="Screenshot 2026-12-22 230549" src="https://github.com/user-attachments/assets/63aba875-bdec-4116-b295-6573bee9d87e" />

### DC Characteristics

<img width="1917" height="1068" alt="Screenshot 2026-12-22 230644" src="https://github.com/user-attachments/assets/43d04690-4e46-4031-94a7-44d79bcf6d2b" />


## 3. Experiment 2 – Device Variation

Device variations occur during semiconductor fabrication and can affect transistor dimensions and electrical characteristics.

This experiment investigates the effects of:

- Etching process variations.
- Gate oxide thickness variations.
- PMOS and NMOS drive strength variations.

### 3.1 Etching Process Variation

The etching process determines the physical dimensions and placement of transistor gates during fabrication.

Variations in the etching process can cause the actual gate position to differ from its ideal position.

**Gate Placement Conditions:**

- **Ideal Mask:** The gate is positioned at the center of the intended channel region.
- **Actual Mask:** The actual gate position differs from the ideal placement.
- **Gate Shifted Towards the End:** The gate is displaced towards one end, resulting in changes to the effective channel geometry.

These variations can affect transistor channel characteristics, drain current, and inverter performance.

The transistor aspect ratio is:

```
W/L
```

For a simplified long-channel MOSFET operating in saturation:

```
I_D = 1/2 μCoxW/L(VGS−VT)^2
```

A change in effective channel dimensions influences the transistor drain current and switching characteristics.

### 3.2 Gate Oxide Thickness Variation

Gate oxide thickness plays an important role in determining the electrical characteristics of MOS transistors.

The gate oxide capacitance per unit area is:

```
C_ox = εox/tox
```

Where:

- εox – Oxide permittivity
- tox – Gate oxide thickness

**Effect of Oxide Thickness:**

- **Thinner oxide:** Increases gate oxide capacitance.
- **Thicker oxide:** Decreases gate oxide capacitance.

Changes in oxide thickness influence transistor characteristics and drive strength, thereby affecting CMOS inverter performance.

### 3.3 PMOS and NMOS Strength Variations

The relative drive strengths of PMOS and NMOS transistors determine the switching characteristics of a CMOS inverter.

The following combinations were studied:

**1. Strong PMOS – Weak NMOS**

- PMOS has greater drive strength relative to NMOS.
- The inverter switching threshold shifts towards a higher input voltage.

**2. Weak PMOS – Strong NMOS**

- NMOS has greater drive strength relative to PMOS.
- The inverter switching threshold shifts towards a lower input voltage.

These variations demonstrate how transistor strength imbalance affects the inverter Voltage Transfer Characteristics.

### 3.4 NGSpice Simulation – Device Variation

NGSpice simulations were performed to investigate the effects of device variations on CMOS inverter behavior.

**Key Observations:**

- Gate placement variations affect effective channel geometry.
- Changes in channel dimensions influence transistor drain current.
- Gate oxide thickness affects gate capacitance.
- PMOS and NMOS drive strength variations change the inverter switching threshold.
- The VTC characteristics shift depending on the relative strength of the two transistors.

### Simulation Netlist

<img width="1917" height="1078" alt="Screenshot 2026-12-22 230945" src="https://github.com/user-attachments/assets/6fd373d3-ff01-4f34-b01e-6b7fffb7648d" />


### DC Characteristics

<img width="1917" height="1078" alt="Screenshot 2026-12-22 231314" src="https://github.com/user-attachments/assets/80aa9e42-64c4-4b8e-8cac-2781c282596a" />


## 4. Key Learnings

- Studied the effect of supply voltage variations on CMOS inverter operation.
- Understood the relationship between supply voltage and dynamic power consumption.
- Analysed the advantages and disadvantages of low-voltage operation.
- Understood the ideal and actual gate placement in the etching process.
- Studied the impact of gate misalignment on effective channel dimensions.
- Learned the relationship between gate oxide thickness and oxide capacitance.
- Analysed the effects of PMOS and NMOS drive strength variations.
- Understood how transistor strength imbalance affects inverter switching thresholds.
- Performed DC sweep analysis and examined VTC characteristics using NGSpice.
- Explored CMOS inverter robustness using the SKY130 PDK.

## 5. Conclusion

Day 05 explored CMOS inverter robustness under power supply and device variations using NGSpice and the SKY130 PDK.

Through the D5SK1 and D5SK2 experiments, the effects of supply voltage scaling, etching process variations, gate oxide thickness, and transistor drive strength on CMOS inverter characteristics were studied.

The simulations provided an understanding of how power supply and fabrication variations influence inverter performance, switching behavior, and power consumption.

---

**Tools Used:** NGSpice | SKY130 PDK | Linux
