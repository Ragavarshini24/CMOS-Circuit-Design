# Day 4 – Noise Margin Analysis of CMOS Inverter

## Index

1. [Introduction to Noise Margin](#1-introduction-to-noise-margin)
2. [Ideal and Practical Voltage Transfer Characteristics](#2-ideal-and-practical-voltage-transfer-characteristics)
3. [Actual Input/Output Characteristics](#3-actual-inputoutput-characteristics)
4. [Noise Margin and Logic-Level Regions](#4-noise-margin-and-logic-level-regions)
5. [Noise Bump Analysis](#5-noise-bump-analysis)
6. [Effect of Transistor Sizing on Noise Margins](#6-effect-of-transistor-sizing-on-noise-margins)
7. [SKY130 SPICE Simulation](#7-sky130-spice-simulation)
8. [Learning Outcomes](#8-learning-outcomes)

---

## 1. Introduction to Noise Margin

Noise margin is an important parameter in CMOS circuit design. It represents the maximum unwanted noise voltage that a digital circuit can tolerate without incorrectly interpreting a logic HIGH or logic LOW signal.

In a CMOS inverter, noise margin determines the reliability of digital signals when unwanted voltage disturbances are present.

The two important noise margin parameters are:

- **NMH (Noise Margin High):** Measures the noise tolerance of a logic HIGH signal.
- **NML (Noise Margin Low):** Measures the noise tolerance of a logic LOW signal.

A higher noise margin indicates better immunity against unwanted noise.

## 2. Ideal and Practical Voltage Transfer Characteristics

The Voltage Transfer Characteristic (VTC) represents the relationship between the input voltage (VIN) and output voltage (VOUT) of a CMOS inverter.

<img width="1120" height="808" alt="01_ideal_vs_practical_vtc" src="https://github.com/user-attachments/assets/2b589350-b52d-4944-b32d-c533a661df6b" />

### 2.1 Ideal VTC

An ideal CMOS inverter has a sharp transition at its switching threshold.

- The output remains at VDD for a LOW input.
- The output changes immediately to 0 V when the input crosses the switching threshold.
- The transition slope is theoretically infinite.

The switching voltage is approximately:

```
Vm = VDD/2
```

### 2.2 Practical VTC

In a practical CMOS inverter, the transition is not instantaneous.

- The VTC has a finite slope.
- The output gradually changes from VOH to VOL.
- The switching characteristics depend on the transistor dimensions and electrical properties.

The practical VTC is used to determine the voltage limits required for noise margin calculations.

## 3. Actual Input/Output Characteristics

The actual input/output characteristics of a CMOS inverter are represented by a practical VTC curve.

<img width="1052" height="735" alt="02_actual_inverter_vtc" src="https://github.com/user-attachments/assets/ccf57a06-9a6a-4d37-9ed1-745d5d7d6480" />


Four important voltage parameters are identified:

- **VIL:** Maximum input voltage recognized as logic LOW.
- **VIH:** Minimum input voltage recognized as logic HIGH.
- **VOH:** Minimum output voltage recognized as logic HIGH.
- **VOL:** Maximum output voltage recognized as logic LOW.

The input transition limits VIL and VIH are determined from the points where the slope of the VTC is equal to -1.

```
dv_OUT/dv_IN=-1
```

These two points define the boundaries of the undefined input voltage region.

## 4. Noise Margin and Logic-Level Regions

Noise margins are calculated using the voltage limits obtained from the practical VTC.

<img width="1065" height="751" alt="03_noise_margin_regions" src="https://github.com/user-attachments/assets/0199bf6f-c513-4abf-bd21-3199d91e507d" />


### 4.1 Noise Margin High (NMH)

Noise Margin High is the difference between the minimum output HIGH voltage and the minimum input HIGH voltage.

```
NMH = VOH - VIH
```

### 4.2 Noise Margin Low (NML)

Noise Margin Low is the difference between the maximum input LOW voltage and the maximum output LOW voltage.

```
NML = VIL - VOL
```

### 4.3 Logic-Level Voltage Regions

The voltage levels are classified as follows:

| Voltage range | Logic interpretation |
|---|---|
| 0 to VOL | Output LOW level |
| VOL to VIL | Noise Margin Low (NML) region |
| VIL to VIH | Undefined region |
| VIH to VOH | Noise Margin High (NMH) region |
| VOH to VDD | Output HIGH level |

The undefined region is the voltage range in which a digital signal cannot be reliably interpreted as either logic 0 or logic 1.

A signal within the NML range is recognized as logic 0, whereas a signal within the NMH range is recognized as logic 1.

## 5. Noise Bump Analysis

Noise bump analysis is used to understand how unwanted voltage disturbances affect the logic state of a CMOS inverter.

<img width="1122" height="718" alt="04_noise_bump_analysis" src="https://github.com/user-attachments/assets/91d727a9-fea8-4de2-ae54-8eacbaee16f4" />

Three different noise bump conditions are considered:

### Case 1 – Noise Bump Within NML

- The noise bump remains within the Noise Margin Low region.
- The signal is correctly recognized as logic 0.
- The circuit maintains its LOW logic state.

### Case 2 – Noise Bump Within the Undefined Region

- The noise bump falls between VIL and VIH.
- The signal cannot be reliably interpreted as logic 0 or logic 1.
- The logic state becomes undefined.

### Case 3 – Noise Bump Within NMH

- The noise bump remains within the Noise Margin High region.
- The signal is correctly recognized as logic 1.
- The circuit maintains its HIGH logic state.

Therefore, noise margin determines the amount of unwanted voltage disturbance that a digital circuit can tolerate while maintaining reliable logic operation.

## 6. Effect of Transistor Sizing on Noise Margins

Transistor sizing plays an important role in determining the switching threshold and noise margins of a CMOS inverter.

By changing the NMOS width while keeping the PMOS dimensions constant, the effect of transistor sizing on the inverter characteristics can be studied.

The following table summarizes the simulation observations:

| PMOS W/L ratio | NMOS W/L scaling | NMH (V) | NML (V) | VM (V) |
|---|---|---:|---:|---:|
| Wp/Lp | Wn/Ln | 0.30 | 0.30 | 0.99 |
| Wp/Lp | 2Wn/Ln | 0.35 | 0.30 | 1.20 |
| Wp/Lp | 3Wn/Ln | 0.40 | 0.30 | 1.25 |
| Wp/Lp | 4Wn/Ln | 0.42 | 0.27 | 1.30 |
| Wp/Lp | 5Wn/Ln | 0.43 | 0.27 | 1.40 |

### Observations

1. Changing the NMOS transistor width affects the switching threshold of the CMOS inverter.
2. NMH increases from 0.30 V to 0.43 V as the NMOS scaling factor increases.
3. NML remains at 0.30 V initially and later decreases to 0.27 V.
4. The switching threshold (VM) shifts towards a higher voltage as the NMOS sizing factor increases.
5. Proper transistor sizing helps control the switching characteristics and noise margins of a CMOS inverter.

This analysis demonstrates the importance of transistor sizing in achieving suitable noise immunity and reliable digital circuit operation.

## 7. SKY130 SPICE Simulation

The noise margin characteristics of a CMOS inverter were studied using ngspice and the SKY130 PDK in the Ubuntu environment.

### 7.1 Simulation Setup

The CMOS inverter was implemented using SKY130 PMOS and NMOS transistor models.

The following parameters were used in the simulation:

| Parameter | Value |
|---|---|
| Technology | SKY130 |
| Supply voltage (VDD) | 1.8 V |
| Input voltage (VIN) | 0 V to 1.8 V |
| DC sweep step | 0.01 V |
| PMOS width (W) | 1 µm |
| PMOS length (L) | 0.15 µm |
| NMOS width (W) | 0.36 µm |
| NMOS length (L) | 0.15 µm |
| Load capacitance | 50 fF |
| Temperature | 27°C |

### 7.2 SPICE Netlist

The following SPICE netlist was used to perform the DC sweep analysis of the CMOS inverter.

```spice
* Model Description
.param temp=27

* Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation Commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc

.end
```
### Screenshot : Spice Netlist

<img width="1917" height="1020" alt="Screenshot 2026-12-22 223911" src="https://github.com/user-attachments/assets/9e825fac-9751-4536-a74a-700ad11e6f2d" />


### 7.3 Simulation Procedure

The following steps were performed:

1. Created the CMOS inverter SPICE netlist.
2. Included the SKY130 transistor model library.
3. Defined the PMOS and NMOS transistor dimensions.
4. Applied a supply voltage of 1.8 V.
5. Performed a DC sweep of the input voltage from 0 V to 1.8 V.
6. Executed the simulation using ngspice.
7. Plotted the output voltage against the input voltage to obtain the VTC.

### 7.4 SPICE Simulation Output

The ngspice simulation produced the Voltage Transfer Characteristic of the CMOS inverter.

The graph shows:

- When VIN is LOW, VOUT remains close to 1.8 V.
- As VIN increases, the output voltage begins to decrease.
- During the switching transition, VOUT drops rapidly.
- When VIN approaches 1.8 V, VOUT approaches 0 V.

The simulated VTC demonstrates the inverter's practical switching behaviour.

### Screenshot - Simulation Result:

<img width="1917" height="1078" alt="Screenshot 2026-12-22 224130" src="https://github.com/user-attachments/assets/56495ba2-d2b8-4283-97c3-cd1216f8403a" />


## 8. Learning Outcomes

Through Day 4, I learned:

1. Understood the concept and importance of noise margin in CMOS circuit design.
2. Studied the difference between ideal and practical Voltage Transfer Characteristics.
3. Learned how to identify VIL and VIH using the VTC slope condition.
4. Understood the definitions and equations of Noise Margin High (NMH) and Noise Margin Low (NML).
5. Analysed the valid logic HIGH, valid logic LOW and undefined voltage regions.
6. Studied how noise bumps affect the interpretation of digital signals.
7. Analysed the effect of NMOS transistor sizing on switching threshold and noise margins.
8. Practically performed CMOS inverter DC sweep simulation using ngspice and the SKY130 PDK.
9. Observed and analysed the Voltage Transfer Characteristic of a CMOS inverter.

---

## Conclusion

Day 4 provided an understanding of noise margin analysis and its importance in CMOS circuit reliability.

Through theoretical analysis and practical SKY130/ngspice simulation, the relationship between input voltage, output voltage, switching threshold and noise margins was studied.

The effect of transistor sizing on the switching characteristics and noise immunity of a CMOS inverter was also analysed.

This experiment demonstrated how proper transistor sizing and adequate noise margins contribute to reliable digital circuit operation.
