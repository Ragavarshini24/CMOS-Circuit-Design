# Day 3 – CMOS Switching Threshold and Dynamic Simulations

## Index

1. [Introduction](#1-introduction)
2. [CMOS Inverter SPICE Simulation](#2-cmos-inverter-spice-simulation)
   - [Understanding the SPICE Deck](#21-understanding-the-spice-deck)
   - [DC Analysis – Voltage Transfer Characteristic](#22-dc-analysis--voltage-transfer-characteristic)
   - [Transient Analysis](#23-transient-analysis)
3. [CMOS Inverter Switching Threshold](#3-cmos-inverter-switching-threshold)
   - [Concept of Switching Threshold](#31-concept-of-switching-threshold)
   - [Switching Threshold Derivation](#32-switching-threshold-derivation)
   - [Influence of Transistor Sizing](#33-influence-of-transistor-sizing)
4. [Effect of W/L Ratio on Inverter Delay](#4-effect-of-wl-ratio-on-inverter-delay)
5. [Simulation Results and Observations](#5-simulation-results-and-observations)
6. [Learning Outcomes](#6-learning-outcomes)

---

# 1. Introduction

Day 3 of the CMOS Circuit Design workshop focuses on understanding the switching characteristics and dynamic performance of a CMOS inverter.

In the previous sessions, we explored MOSFET fundamentals, transistor operating regions and CMOS inverter operation. In this session, we extended that knowledge by performing DC and transient simulations using NGSPICE.

The main objective of this experiment is to study how a CMOS inverter responds to changes in its input voltage and how transistor dimensions influence its switching threshold and propagation delays.

The major topics covered are:

- Construction of a CMOS inverter SPICE netlist.
- DC sweep analysis and Voltage Transfer Characteristics (VTC).
- Transient response of a CMOS inverter.
- Calculation of the switching threshold voltage (VM).
- Relationship between PMOS and NMOS transistor strengths.
- Effect of transistor sizing on rise and fall delays.

# 2. CMOS Inverter SPICE Simulation

A CMOS inverter is constructed using two complementary MOS transistors: one PMOS and one NMOS.

The PMOS transistor acts as the pull-up network, whereas the NMOS transistor acts as the pull-down network.

Both transistor gates are connected to the same input. Their drains are connected together to obtain the output voltage.

## 2.1 CMOS Inverter SPICE Deck

The following SPICE deck describes a CMOS inverter consisting of one PMOS and one NMOS transistor.

<img width="1875" height="900" alt="cmos_inverter_spice_deck" src="https://github.com/user-attachments/assets/747308f4-96ef-4ac6-ade7-4f15940dcc13" />

The circuit consists of:

- One PMOS transistor (M1).
- One NMOS transistor (M2).
- A load capacitance (Cload) of 10 fF.
- A supply voltage (VDD) of 2.5 V.
- An input voltage source (VIN).


## 2.2 Understanding the SPICE Deck

A SPICE deck contains the circuit connections, device models, component parameters, voltage sources and simulation instructions required to perform circuit analysis.

The important elements of the CMOS inverter netlist include:

**1. PMOS transistor**

```spice
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 W=0.84 L=0.15
```

The PMOS transistor connects the output node to the positive supply voltage.

**2. NMOS transistor**

```spice
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 W=0.36 L=0.15
```

The NMOS transistor provides the path between the output and ground.

**3. Load capacitance**

```spice
Cload out 0 50f
```

A load capacitor is connected between the output and ground to represent the capacitive load of the circuit.

**4. Supply voltage**

```spice
Vdd vdd 0 1.8V
```

This provides the required DC supply voltage to the inverter.

**5. Input voltage**

The input source is varied to examine the switching response of the inverter.

The transistor model library is included using the SKY130 device models.

### Purpose of SPICE Analysis

SPICE simulation helps us investigate the electrical behavior of the inverter without physically fabricating the circuit.

Two important analyses are performed:

- DC analysis to obtain the voltage transfer characteristic.
- Transient analysis to observe input and output voltage variations with time.

## 2.3 DC Analysis – Voltage Transfer Characteristic

DC analysis is performed by gradually varying the input voltage and observing the corresponding output voltage.

The resulting graph is known as the **Voltage Transfer Characteristic (VTC)**.

For the DC sweep, the input voltage is varied from 0 V to 1.8 V.

### Screenshot 1 – DC Netlist

<img width="1917" height="1078" alt="Screenshot 2026-12-22 160936" src="https://github.com/user-attachments/assets/2693c5bc-3aaa-4a55-b1b4-2a8ed9bf5ec8" />

### 2.4 Running the DC Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Check the available files:

```bash
ls
```

Run the DC netlist:

```bash
ngspice <dc_netlist_filename>
```

Inside Ngspice, execute the simulation if required:

```spice
run
```

Plot the Voltage Transfer Characteristic:

```spice
plot v(out) vs v(in)
```

### Screenshots 2 - DC VTC Plot

<img width="1917" height="1078" alt="Screenshot 2026-12-22 173653" src="https://github.com/user-attachments/assets/d2dfc158-357c-4c32-b738-811e37333779" />

### Observations

1. When the input voltage is low, the PMOS transistor conducts and the NMOS transistor remains OFF.
2. As a result, the output voltage stays close to the supply voltage.
3. When the input voltage increases, the NMOS starts conducting and the PMOS gradually becomes weaker.
4. Around the transition region, both transistors conduct simultaneously.
5. When the input becomes high, the NMOS pulls the output towards ground.

The VTC curve demonstrates the voltage inversion behavior of the CMOS circuit.

The transition point is particularly important because it helps determine the switching threshold of the inverter.

## 2.5 CMOS Inverter Transient Analysis

Transient analysis is used to study how the output voltage changes over time when a time-varying input signal is applied.

For this experiment, a pulse waveform is provided at the input of the CMOS inverter.

An example input definition is:

```spice
Vin in 0 PULSE(0 1.8 0 0.1ns 0.1ns 2ns 4ns)
```

The transient simulation can be performed using:

```spice
.tran 1n 10n
```

### Screenshot 3 – Transient Netlist

<img width="1915" height="1078" alt="Screenshot 2026-12-22 173740" src="https://github.com/user-attachments/assets/2c6270da-8747-4c04-9cb0-e1e40d7fb2e0" />

### 2.6 Running the Transient Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Run the transient netlist:

```bash
ngspice <transient_netlist_filename>
```

Execute the simulation if required:

```spice
run
```

Plot the input and output waveforms:

```spice
plot v(in) v(out)
```

### Screenshot 4 - Transient Simulation Results

<img width="1917" height="1078" alt="Screenshot 2026-12-22 175403" src="https://github.com/user-attachments/assets/bd8323a7-b074-4e04-b80c-96709d55ed08" />


### Observations

- When the input switches from LOW to HIGH, the output changes from HIGH to LOW.
- When the input switches from HIGH to LOW, the output changes from LOW to HIGH.
- The output takes a finite amount of time to respond to the input transition.
- The load capacitance and transistor driving capabilities influence the output transition time.

This experiment helps us understand the dynamic behavior and timing characteristics of a CMOS inverter.

---

# 3. CMOS Inverter Switching Threshold

## 3.1 Concept of Switching Threshold

The switching threshold, represented by VM, is the input voltage at which the output voltage becomes equal to the input voltage.

At this particular operating point:

```
Vin = Vout = Vm
```

At the switching point, both PMOS and NMOS transistors conduct current.

The current balance condition is:

```
IDSp = − IDSn          →          IDSp + IDSn = 0
```

The switching threshold indicates the voltage level at which the inverter changes its logic state.

It is influenced by the relative driving strengths of the PMOS and NMOS transistors.

## 3.2 Switching Threshold Derivation

To determine the switching threshold, we use the current balance between the two transistors.

At the switching point:

```
Vin = Vout = Vm
```

Considering the saturation-region equations used in the lab derivation:

**NMOS drain current:**

```
IDSn = kn · [ (Vm − VTn)·VDSATn − VDSATn²/2 ]
```

**PMOS drain current magnitude:**

```
IDSp = kp · [ (Vm − VDD − VTp)·VDSATp − VDSATp²/2 ]
```

At the switching point, the magnitudes of both currents are equal.

```
|IDSp| = IDSn
```

After applying the current balance condition and rearranging the expressions, the switching threshold can be represented as:

```
Vm ≈ r · VDD / ( 1 + r )  
```

Where:

```
 r = ( kp · VDSATp ) / ( kn · VDSATn )
 ```

The transistor strength parameters depend on their respective dimensions:

```
kn = k'n.(wn/ln)
```

```
Kp=K'p.(wp/lp)
```

Therefore, the switching threshold depends on the PMOS and NMOS width-to-length ratios.

<img width="1917" height="917" alt="switching_threshold_vm_derivation" src="https://github.com/user-attachments/assets/fbf97a88-95e3-46bb-b204-7699e3d605e8" />


### Important Points

- A stronger PMOS transistor shifts the switching threshold towards a higher voltage.
- A stronger NMOS transistor shifts the switching threshold towards a lower voltage.
- When the transistor strengths are balanced, the switching threshold is generally closer to the middle of the supply voltage.

## 3.3 Influence of Transistor Sizing

The width-to-length ratio (W/L) determines the driving strength of a MOSFET.

By changing the PMOS width while maintaining the NMOS dimensions, we can observe how the switching point changes.

From the switching threshold equation:

```
Vm ≈ r · VDD / ( 1 + r )  
```

Rearranging:

```
r=Vm/VDD-Vm
```

Substituting the transistor strength relationship:

```
(Wp/Lp)     k'n · VDSATn · ( Vm − VTn − VDSATn/2 )
-----------  =  ---------------------------------------------------------
(Wn/Ln)       k'p · VDSATp · ( VDD − Vm + VTp + VDSATp/2 )
```

### W/L Ratio Calculation

<img width="1642" height="945" alt="wp_lp_wn_ln_calculation" src="https://github.com/user-attachments/assets/7193ede8-331e-4b44-af60-857a2418eba4" />

This relationship helps us determine the PMOS-to-NMOS sizing ratio required to obtain a desired switching threshold.

By increasing the PMOS width, its pull-up strength increases, causing the switching threshold to move towards a higher voltage.

---

# 4. Effect of W/L Ratio on Inverter Delay

The dynamic performance of a CMOS inverter is influenced by the driving capabilities of its PMOS and NMOS transistors.

Two important timing parameters are:

**Rise Delay:** The time required for the output voltage to rise during a LOW-to-HIGH transition.

**Fall Delay:** The time required for the output voltage to fall during a HIGH-to-LOW transition.

To understand the effect of transistor sizing, different PMOS-to-NMOS W/L ratios are considered while keeping the NMOS dimensions constant.

The following configurations are studied:

1. PMOS W/L = 1 × NMOS W/L
2. PMOS W/L = 2 × NMOS W/L
3. PMOS W/L = 3 × NMOS W/L
4. PMOS W/L = 4 × NMOS W/L
5. PMOS W/L = 5 × NMOS W/L

### Effect on Rise Delay

When the PMOS width increases, its pull-up driving strength becomes greater.

As a result, the output load capacitance charges more quickly, reducing the rise delay.

### Effect on Fall Delay

During a falling transition, the NMOS transistor discharges the output capacitance.

Increasing the PMOS strength can oppose this discharge during the switching interval.

Consequently, the fall delay gradually increases.

Thus, changing the transistor sizing ratio affects the rise and fall timing characteristics differently.

---

# 5. Simulation Results and Observations

The following table represents the results recorded during the transistor sizing experiment.

### PMOS and NMOS Sizing Comparison

| PMOS/NMOS W/L Ratio | Rise Delay | Fall Delay | VM |
|---|---:|---:|---:|
| 1:1 | 148 ps | 71 ps | 0.99 V |
| 2:1 | 80 ps | 76 ps | 1.20 V |
| 3:1 | 57 ps | 80 ps | 1.25 V |
| 4:1 | 45 ps | 84 ps | 1.35 V |
| 5:1 | 37 ps | 88 ps | 1.40 V |

### Analysis of Results

1. For equal PMOS and NMOS W/L ratios, the rise delay is higher than the fall delay.
2. When the PMOS strength is doubled, the rise delay decreases considerably.
3. Further increasing the PMOS width continues to reduce the rise delay.
4. The fall delay increases gradually as the PMOS pull-up strength becomes stronger.
5. The switching threshold also increases with increasing PMOS strength.

### Important Result

For a PMOS-to-NMOS W/L ratio of 2:1:

```
T_{rise}=80ps
```

```
T_{fall}=76ps
```

The difference between the rise and fall delays is relatively small.

Therefore, this configuration provides a more balanced switching response compared with the other configurations studied.

A balanced rise and fall response is useful in designing CMOS inverters and buffers for digital circuits.

---

# 6. Learning Outcomes

After completing Day 3 of the CMOS Circuit Design workshop, I gained practical knowledge of the following concepts:

1. Understood the construction and working of a CMOS inverter using SPICE.
2. Learned how to define MOSFET devices, voltage sources and load capacitance in a SPICE netlist.
3. Performed DC sweep analysis using NGSPICE.
4. Obtained and interpreted the Voltage Transfer Characteristic of a CMOS inverter.
5. Performed transient analysis to study input and output voltage waveforms.
6. Understood the switching threshold voltage and its significance in CMOS inverter operation.
7. Studied the current balance between PMOS and NMOS transistors at the switching point.
8. Derived the switching threshold relationship using transistor current equations.
9. Analysed how PMOS and NMOS W/L ratios affect the switching threshold.
10. Compared rise and fall delays for different transistor sizing configurations.
11. Identified a sizing ratio that provides approximately balanced rise and fall delays.

## Conclusion

Day 3 provided a practical understanding of CMOS inverter switching behavior and dynamic performance through NGSPICE simulations.

The DC and transient analyses helped in understanding the voltage transfer characteristics and time-dependent response of the inverter.

The switching threshold derivation and transistor sizing experiments demonstrated how the relative strengths of PMOS and NMOS devices influence the inverter's switching point and propagation delays.

Overall, this session strengthened my understanding of CMOS inverter characterization and its importance in digital circuit design.
