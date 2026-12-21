# Day 1 – CMOS Circuit Design and SPICE Simulation

## Index

**1.** Introduction to NMOS Transistor

**2.** NMOS Structure and Surface Inversion

**3.** Threshold Voltage and Body Effect

**4.** NMOS Operating Regions
   - Cut-off Region
   - Linear (Resistive) Region
   - Saturation Region

**5.** Drain Current Equations

**6.** Introduction to SPICE Simulation

**7.** SPICE Netlist and Circuit Description

**8.** MOSFET Model Parameters and PVT Corners

**9.** NGSPICE Simulation and Waveform Analysis

---

## 1. Introduction to NMOS Transistor

NMOS (N-channel Metal Oxide Semiconductor) is a type of MOSFET transistor widely used in CMOS circuit design.

An NMOS transistor controls the flow of current between its drain and source terminals using the voltage applied to its gate terminal.

Understanding NMOS characteristics is important for studying CMOS circuits, transistor operation and semiconductor device behaviour.

### 1.1 NMOS Structure

An NMOS transistor consists of two heavily doped N-type regions called Source and Drain, formed inside a P-type semiconductor substrate.

A thin insulating layer called Gate Oxide separates the gate terminal from the semiconductor surface. The gate is generally made using polysilicon or metal.

The four terminals of an NMOS transistor are:

| Terminal | Function |
|---|---|
| Gate (G) | Controls the formation of the conducting channel. |
| Source (S) | Supplies electrons to the channel. |
| Drain (D) | Collects electrons flowing through the channel. |
| Body (B) | P-type substrate in which the transistor is formed. |

### 1.2 Working Principle of NMOS

When the gate-to-source voltage (VGS) is zero, a conducting channel does not exist between the source and drain.

The source and drain form PN junctions with the P-type substrate.

When a positive voltage is applied to the gate:

1. Positive gate voltage repels holes away from the semiconductor surface.
2. A depletion region develops beneath the gate oxide.
3. As the gate voltage increases further, electrons are attracted towards the semiconductor surface.
4. When sufficient electrons accumulate, an N-type conducting channel is formed between the source and drain.

This conversion of the surface region of a P-type substrate into an N-type conducting region is called **Surface Inversion**.

Once the inversion channel is formed, electrons can flow from source to drain when an appropriate drain-to-source voltage is applied.

---

## 2. Threshold Voltage and Body Effect

### 2.1 Threshold Voltage (VT)

Threshold voltage is the minimum gate-to-source voltage required to establish strong inversion in an NMOS transistor.

- When VGS is below VT, a strong inversion channel is not formed.
- When VGS exceeds VT, a conducting inversion channel develops.

The threshold voltage determines when the transistor begins to operate in strong inversion.

### 2.2 Effect of Body Voltage (VSB)

The threshold voltage of an NMOS transistor is influenced by the voltage difference between the source and body terminals.

Two conditions can be considered:

| Condition | Description |
|---|---|
| VSB = 0 V | Source and body are at the same potential. |
| VSB > 0 V | Source is at a higher potential than the body. |

When a positive source-to-body voltage is applied, the source-body junction becomes more reverse biased.

This increases the depletion-region charge beneath the gate. Therefore, additional gate voltage is required to establish strong inversion.

This phenomenon is known as the **Body Effect**.

### 2.3 Body Effect Equation

The threshold voltage considering body bias is expressed as:

VT = VTO + γ[√(2φF + VSB) − √(2φF)]

Where:

- VT – Threshold voltage with body bias.
- VTO – Threshold voltage at zero body bias.
- γ – Body-effect coefficient.
- φF – Fermi potential.
- VSB – Source-to-body voltage.

**Observation:** Increasing VSB increases the threshold voltage of the NMOS transistor.

---

## 3. NMOS Operating Regions

The operation of an NMOS transistor depends mainly on the gate-to-source voltage (VGS) and drain-to-source voltage (VDS).

An NMOS transistor has three important operating regions:

1. Cut-off Region
2. Linear (Resistive or Triode) Region
3. Saturation Region

### 3.1 Cut-off Region

Condition:

VGS < VT

In this region, a strong inversion channel is not formed.

The transistor is considered OFF, and the drain current is approximately zero in the ideal model.

### 3.2 Linear Region (Resistive Region)

Conditions:

VGS > VT

0 ≤ VDS < VGS − VT

In this region, a continuous conducting channel exists between the source and drain.

The NMOS transistor behaves approximately like a voltage-controlled resistor.

As VDS increases, the drain current also increases.

### 3.3 Drain Current Equation – Linear Region

The ideal long-channel drain current equation is:

ID = μn Cox (W/L) [(VGS − VT)VDS − VDS²/2]

Where:

- ID – Drain current.
- μn – Electron mobility.
- Cox – Gate oxide capacitance per unit area.
- W – Channel width.
- L – Channel length.
- VGS – Gate-to-source voltage.
- VT – Threshold voltage.
- VDS – Drain-to-source voltage.

The drain current depends on the applied voltages and the physical dimensions of the transistor.

### 3.4 Saturation Region

Conditions:

VGS > VT

VDS ≥ VGS − VT

When VDS increases to the point where the voltage difference between the gate and drain becomes equal to the threshold voltage, the channel begins to disappear near the drain.

This phenomenon is called **Channel Pinch-off**.

In the saturation region, the drain current becomes approximately independent of VDS in the ideal long-channel model.

### 3.5 Drain Current Equation – Saturation Region

For an ideal long-channel NMOS transistor:

ID = (1/2) μn Cox (W/L)(VGS − VT)²

The drain current mainly depends on the gate overdrive voltage (VGS − VT) and transistor dimensions.

---

## 4. Analysis of Linear and Saturation Regions

To understand the transition between the linear and saturation regions, consider the following values:

- Gate-to-source voltage: VGS = 1 V
- Threshold voltage: VT = 0.45 V

The boundary condition is:

VDS = VGS − VT

VDS = 1 − 0.45

**VDS = 0.55 V**

Therefore:

| VDS Condition | Operating Region |
|---|---|
| VDS < 0.55 V | Linear Region |
| VDS = 0.55 V | Boundary Condition |
| VDS > 0.55 V | Saturation Region |

### Observation

When VDS is below 0.55 V, a continuous inversion channel exists between the source and drain.

At VDS = 0.55 V, the transistor reaches the boundary of saturation.

When VDS increases beyond 0.55 V, pinch-off occurs near the drain and the transistor enters saturation.

---

## 5. Introduction to SPICE Simulation

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is an electronic circuit simulation software used to analyse the electrical behaviour of semiconductor devices and electronic circuits.

SPICE helps us understand circuit operation without physically fabricating the circuit.

It uses a textual circuit description called a **Netlist**, along with appropriate device models and simulation commands.

The netlist contains information about:

- Circuit components.
- Connections between components.
- Component values.
- Transistor dimensions.
- Input and supply voltages.

The device models describe the electrical characteristics of the transistors.

Using this information, SPICE calculates circuit behaviour and generates voltage and current waveforms.

### 5.1 SPICE Netlist

A basic NMOS circuit description studied during the practical session is:

```spice
M1 vdd n1 0 0 nmos W=1.8u L=1.2u

R1 in n1 55

Vdd vdd 0 2.5

Vin in 0 2.5
```

### Explanation of Components

| Component | Description |
|---|---|
| M1 | NMOS transistor |
| R1 | Resistor of 55 ohms |
| Vdd | Drain supply voltage |
| Vin | Input voltage source |
| W | Channel width = 1.8 µm |
| L | Channel length = 1.2 µm |
| nmos | NMOS device model |

The MOSFET terminal order used in the netlist is:

**Drain – Gate – Source – Body – Model**

<img width="1171" height="390" alt="spice_netlist" src="https://github.com/user-attachments/assets/295ff657-43b8-4262-bf43-3766e36b1af2" />


---

## 6. MOSFET Model Parameters and PVT Corners

### 6.1 MOSFET Model Parameters

SPICE uses transistor model parameters to represent the electrical characteristics of MOSFET devices.

Some important parameters studied include:

| Parameter | Description |
|---|---|
| VTO | Zero-body-bias threshold voltage |
| KP | Transconductance parameter |
| K2 | Body-effect-related model parameter |
| LAMBDA | Channel-length modulation parameter |
| W/L | Width-to-length ratio of the transistor |

These parameters influence the drain current and overall transistor behaviour during simulation.

The model parameters and different W/L ratios are available in the provided circuit design workshop repository.

<img width="1917" height="1072" alt="Screenshot 2026-12-21 161924" src="https://github.com/user-attachments/assets/6dc58b17-0272-4b71-9d4c-03ec0dd7d14f" />

<img width="1917" height="1078" alt="Screenshot 2026-12-21 162133" src="https://github.com/user-attachments/assets/7c9a8473-c27d-4811-9258-3a4d4d1b0971" />

### 6.2 PVT Corners

PVT stands for Process, Voltage and Temperature.

It is used to study how circuit behaviour changes under different manufacturing and operating conditions.

- **Process (P):** Represents variations in semiconductor manufacturing.
- **Voltage (V):** Represents variations in the supply voltage.
- **Temperature (T):** Represents variations in operating temperature.

Different PVT combinations are used to evaluate circuit performance under different conditions.

Understanding PVT corners is important for designing reliable CMOS circuits.

<img width="1917" height="1078" alt="Screenshot 2026-12-21 162740" src="https://github.com/user-attachments/assets/cc269e0e-8703-4364-bc31-001e8df4c370" />

---

## 7. Long-Channel NMOS DC Simulation

### Objective

To perform DC analysis of a long-channel NMOS transistor using the SKY130 PDK and study the relationship between drain voltage and drain current for different gate-bias conditions.

### Netlist

The long-channel NMOS test uses a transistor with a width of **5 µm** and a length of **2 µm**. The gate bias is stepped while the drain voltage is swept.

```spice
* Model description
.param temp=27

* Include SKY130 models
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* NMOS device and bias network
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Operating point and DC sweep
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

<img width="1917" height="1078" alt="Screenshot 2026-12-21 163212" src="https://github.com/user-attachments/assets/c2997a2d-6b2b-4b0a-bafb-e70c5edca154" />


### Simulation Result

The drain current was plotted using the following command:

```spice
plot -vdd#branch
```

The DC analysis sweeps the drain voltage from **0 V to 1.8 V** and steps the gate bias in increments of **0.2 V**.

The plotted curves show the linear region at low drain-source voltage (VDS) and a relatively flat saturation region at higher VDS. The drain current increases with gate bias, demonstrating the qualitative long-channel MOSFET square-law behaviour.

### Understanding the Waveform

NGSPICE generates the waveform based on the circuit netlist and the selected transistor model.

- The X-axis represents the simulation variable.
- The Y-axis represents the plotted current.
- Clicking on any point of the waveform displays the corresponding X and Y values in the terminal.
- This allows us to examine the simulation results and understand the electrical behavior of the circuit.

### NGSPICE Simulation Waveform

<img width="1917" height="1078" alt="Screenshot 2026-12-21 163747" src="https://github.com/user-attachments/assets/d52fb2c2-e6c5-4db9-85e0-e6a02e6381d4" />

### 8. Day 1 Learning Outcomes

- Understood the basic structure and working principle of an NMOS transistor.
- Learned how surface inversion and threshold voltage are related.
- Understood the effect of body bias on threshold voltage.
- Studied the linear and saturation operating regions.
- Learned the basic SPICE netlist syntax.
- Understood MOSFET model parameters and PVT corners.
- Successfully performed an NGSPICE simulation and observed the waveform.


## 9. Conclusion

Day 1 provided an introduction to CMOS circuit design through the study of NMOS transistor fundamentals and SPICE simulation.

I studied the NMOS structure, its four terminals and the process of surface inversion. I also understood threshold voltage and how body bias affects the threshold voltage through the body effect.

The three operating regions of an NMOS transistor—cut-off, linear and saturation—were studied along with their respective conditions and drain current equations.

The practical session introduced SPICE netlists, MOSFET model parameters and PVT corners. Finally, I performed an NMOS circuit simulation using NGSPICE and observed the resulting waveform to understand the electrical behaviour of the circuit.


