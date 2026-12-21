# Day 2 – CMOS Circuit Design: Velocity Saturation and Voltage Transfer Characteristics

## Overview

Day 2 focuses on understanding the electrical behavior of MOSFET transistors and the operating characteristics of CMOS circuits using SPICE simulations.

The main objective of this session was to investigate the effect of transistor dimensions on drain current, understand velocity saturation in short-channel MOSFETs, and explore the Voltage Transfer Characteristics (VTC) of a CMOS inverter.

Practical simulations were performed using the SKY130 transistor models and NGSPICE to analyze the relationship between drain current, gate voltage and drain voltage.

The session was divided into two major parts:

- **Part 1 – NMOS Characterization:** Studying velocity saturation and analyzing ID–VDS and ID–VGS characteristics.
- **Part 2 – CMOS Inverter VTC:** Understanding inverter operation through NMOS and PMOS characteristics and load curves.

---

## 1. Introduction and Objectives

The second day of the CMOS Circuit Design workshop introduced the practical behavior of MOSFETs under different operating conditions.

The experiments were performed to understand how transistor width, channel length and applied voltages influence device characteristics.

### Objectives

- Understand the concept of carrier velocity and electric field.
- Study velocity saturation in short-channel MOSFETs.
- Compare long-channel and short-channel transistor behavior.
- Investigate the influence of transistor dimensions on drain current.
- Generate and analyze NMOS ID–VDS characteristics.
- Generate and analyze NMOS ID–VGS characteristics.
- Determine the threshold voltage from simulation results.
- Understand the operation of a CMOS inverter.
- Study the relationship between NMOS and PMOS load curves.
- Understand the formation of the CMOS Voltage Transfer Characteristic.

### Tools and Technologies

| Component | Description |
|---|---|
| Simulator | NGSPICE |
| PDK | SKY130 |
| Device Model | sky130_fd_pr__nfet_01v8 |
| Simulation Type | DC Analysis |
| Operating Temperature | 27°C |
| Environment | Ubuntu / WSL |
| Editor | Vim |

---

## 2. Velocity Saturation in MOSFETs

Velocity saturation is an important effect in MOSFETs, particularly when the channel length becomes smaller.

When a voltage is applied between the drain and source terminals, an electric field is established along the channel. This field causes electrons to move from the source towards the drain.

At lower electric field strengths, electron velocity increases approximately proportionally with the electric field.

However, at higher electric field strengths, carrier scattering limits the increase in electron velocity. Eventually, the velocity approaches a maximum value known as saturation velocity.

This behavior is called **Velocity Saturation**.

### 2.1 Carrier Velocity and Electric Field

The carrier velocity can be expressed using the relationship:

\[
v_n=\frac{\mu_n E}{1+E/E_c}
\]

Where:

- \(v_n\) – Electron drift velocity.
- \(\mu_n\) – Electron mobility.
- \(E\) – Electric field.
- \(E_c\) – Critical electric field.

When the electric field becomes sufficiently high, carrier velocity approaches its saturation value.

### 2.2 Long-Channel and Short-Channel Behavior

**Long-Channel MOSFET:**

- Carrier velocity remains mobility-controlled over a wider operating range.
- The conventional square-law model provides a useful approximation.
- Drain current exhibits the expected quadratic dependence on gate overdrive under ideal saturation conditions.

**Short-Channel MOSFET:**

- A higher electric field develops because of the reduced channel length.
- Carrier velocity reaches saturation more easily.
- The conventional square-law relationship becomes less accurate.
- Drain current is influenced by velocity saturation.

---

## 3. Effect of Transistor Dimensions on Drain Current

To investigate the influence of transistor dimensions, two NMOS devices with different width and length values were considered.

### Device Comparison

| Parameter | Device 1 | Device 2 |
|---|---:|---:|
| Width (W) | 1.8 µm | 0.375 µm |
| Length (L) | 1.2 µm | 0.25 µm |
| W/L Ratio | 1.5 | 1.5 |
| Peak Drain Current | ≈ 410 µA | ≈ 210 µA |

Although both devices have the same W/L ratio, their drain-current characteristics are different.

The larger device exhibits a higher peak current, whereas the smaller device shows the influence of short-channel effects.

### Simulation Comparison

<img width="1917" height="890" alt="velocity_saturation_comparison" src="https://github.com/user-attachments/assets/d1632920-99f1-4659-909b-bfee4d9b94f9" />


### Observations

1. Initially, the NMOS transistor was simulated with a width of 1.8 µm and a length of 1.2 µm.
2. The transistor dimensions were then reduced to 0.375 µm and 0.25 µm.
3. Both devices maintained the same W/L ratio of 1.5.
4. The peak drain current decreased from approximately 410 µA to 210 µA.

**Inference:** Maintaining the same W/L ratio does not guarantee identical drain-current characteristics when the channel dimensions change. Short-channel effects, particularly velocity saturation, influence the current behavior.

---

## 4. Lab 1 – NMOS ID vs VDS Characteristics

### Objective

To examine the relationship between drain current (ID) and drain-to-source voltage (VDS) of an NMOS transistor using the SKY130 PDK model and NGSPICE simulator.

The experiment helps in understanding how drain current responds to changes in drain voltage under different gate-to-source voltage conditions.

### 4.1 Simulation Setup

The NMOS transistor was configured using the SKY130 device model.

During the DC sweep analysis:
- The drain voltage (VDS) was varied over the selected voltage range.
- Multiple gate voltage (VGS) values were considered.
- The resulting drain current was observed for each gate voltage.

### 4.2 Creating the SPICE Netlist

The simulation netlist was created using the Vim text editor.

```bash
vim day2_nfet_idvds_L015_W039.spice
```

The netlist contains the NMOS device definition, SKY130 model library, voltage sources and DC sweep instructions.

**Screenshot – ID–VDS Netlist**

<img width="1367" height="831" alt="Screenshot 2026-12-21 201908" src="https://github.com/user-attachments/assets/de8f1989-2552-4db8-bb37-3289d74d2d8d" />

### 4.3 Executing the Simulation

Navigate to the directory containing the SPICE netlist:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Start the simulation using:

```bash
ngspice day2_nfet_idvds_L015_W039.spice
```

After the simulation starts, execute the required plotting command:

```spice
plot -vdd#branch
```

The resulting graph displays the drain-current response for different drain and gate voltage combinations.

### 4.4 Simulation Waveform

**Screenshot – NMOS ID vs VDS Characteristics**

<img width="1917" height="1078" alt="Screenshot 2026-12-21 202410" src="https://github.com/user-attachments/assets/c76ec854-c3c9-426a-8904-f51d7251c975" />

### 4.5 Observations

1. Drain current increases with drain voltage in the initial operating region.
2. Different gate voltages generate separate drain-current curves.
3. Higher gate voltage results in increased drain current.
4. The curves demonstrate the transition from linear operation towards saturation.
5. Velocity saturation influences the current characteristics of short-channel devices.

**Result:** The NMOS ID–VDS characteristics were successfully generated using NGSPICE, and the effect of gate voltage on drain current was studied.

---

## 5. Lab 2 – NMOS ID vs VGS Simulation

### Objective

To investigate how the drain current of an NMOS transistor varies with gate-to-source voltage using the SKY130 transistor model.

This experiment helps identify the threshold region and understand how the applied gate voltage controls channel formation and current conduction.

### 5.1 Simulation Setup

For this DC analysis:
- The drain-to-source voltage (VDS) was maintained at a constant value.
- The gate-to-source voltage (VGS) was swept across the selected range.
- The corresponding drain current was measured and plotted.

### 5.2 Creating the SPICE Netlist

The second simulation netlist was prepared using Vim.

```bash
vim day2_nfet_idvgs_L015_W039.spice
```

The circuit configuration is similar to the previous experiment, but the DC sweep instruction is modified to vary the input voltage.

**Screenshot – ID–VGS Netlist**

<img width="1917" height="1078" alt="Screenshot 2026-12-21 202507" src="https://github.com/user-attachments/assets/b65052bc-57e2-42e2-8879-3625cdd118bc" />

### 5.3 Running the NGSPICE Simulation

Execute the following command:

```bash
ngspice day2_nfet_idvgs_L015_W039.spice
```

At the NGSPICE prompt, generate the drain-current plot:

```spice
plot -vdd#branch
```

This produces the ID–VGS characteristic showing the change in drain current as gate voltage increases.

### 5.4 Simulation Waveform

**Screenshot – NMOS ID vs VGS Characteristics**

<img width="1917" height="1078" alt="Screenshot 2026-12-21 202732" src="https://github.com/user-attachments/assets/8b93c0f8-b1e3-4d98-a43d-4208e78c6e57" />


### 5.5 Observations

1. At lower gate voltages, the drain current remains very small.
2. Current begins to increase as the gate voltage approaches the threshold region.
3. Increasing VGS strengthens the inversion channel.
4. The drain current increases with the applied gate voltage.
5. The short-channel transistor exhibits deviations from the ideal long-channel square-law behavior due to velocity saturation.

**Result:** The NMOS ID–VGS characteristic was successfully obtained using NGSPICE, and the influence of gate voltage on transistor conduction was analyzed.

## 6. CMOS Inverter Voltage Transfer Characteristics (VTC)

A CMOS inverter is one of the basic building blocks of digital electronics. It uses complementary NMOS and PMOS transistors to produce an output that is the logical inverse of the input.

A CMOS inverter consists of:

- One PMOS transistor connected to the positive supply voltage (\(V_{DD}\)).
- One NMOS transistor connected to the ground supply (\(V_{SS}\)).
- The gates of both transistors connected together to form the input (\(V_{IN}\)).
- The drains of both transistors connected together to form the output (\(V_{OUT}\)).

The relationship between input and output is:

\[
V_{OUT} = \overline{V_{IN}}
\]

### 6.1 MOSFET as a Switch

A MOSFET can be represented as a voltage-controlled switch to understand the basic operation of digital circuits.

**OFF condition**

- For an NMOS, the transistor remains OFF when \(V_{GS}\) is below its threshold voltage \(V_{TN}\).
- For a PMOS, the transistor remains OFF when the source-to-gate voltage \(V_{SG}\) is below the magnitude of its threshold voltage \(|V_{TP}|\).
- In the ideal switch model, the channel behaves like an open circuit.

**ON condition**

- An NMOS turns ON when \(V_{GS}\) exceeds \(V_{TN}\).
- A PMOS turns ON when \(V_{SG}\) exceeds \(|V_{TP}|\).
- In the ideal switch model, the channel behaves like a closed switch.

**Note:** A practical ON-state MOSFET has finite resistance. Its current depends on the applied voltages and its operating region.

### 6.2 Working of a CMOS Inverter

The operation of a CMOS inverter depends on the input voltage applied to the common gate terminal of the NMOS and PMOS transistors.

**Case 1: Input LOW (\(V_{IN}=0\text{ V}\))**

- The PMOS transistor turns ON.
- The NMOS transistor turns OFF.
- The output is connected to \(V_{DD}\) through the PMOS transistor.
- The load capacitance (\(C_L\)) charges.
- The output voltage rises approximately to \(V_{DD}\).

Therefore, the output is HIGH.

**Case 2: Input HIGH (\(V_{IN}=V_{DD}\))**

- The NMOS transistor turns ON.
- The PMOS transistor turns OFF.
- The load capacitance discharges through the NMOS transistor.
- The output voltage falls approximately to ground.

Therefore, the output is LOW.

**CMOS Inverter Truth Table**

| Input (\(V_{IN}\)) | PMOS | NMOS | Output (\(V_{OUT}\)) |
|---|---|---|---|
| 0 V | ON | OFF | \(V_{DD}\) (HIGH) |
| HIGH | OFF | ON | 0 V (LOW) |

**Observation:** The CMOS inverter produces the logical complement of the applied input signal.

<img width="1440" height="726" alt="inverter_operation" src="https://github.com/user-attachments/assets/420d13b0-fce1-43f4-b670-8bb62bf3afd5" />

### 6.3 NMOS and PMOS Output Characteristics

Before analyzing the complete CMOS inverter, the output characteristics of the individual NMOS and PMOS transistors are considered.

Both transistors are connected to the same input and output nodes. Their terminal voltages can be expressed using the common input and output voltages.

**NMOS voltage relationships**

\[
V_{GSN}=V_{IN}-V_{SS}
\]

\[
V_{DSN}=V_{OUT}-V_{SS}
\]

**PMOS voltage relationships**

\[
V_{GSP}=V_{IN}-V_{DD}
\]

\[
V_{DSP}=V_{OUT}-V_{DD}
\]

For the selected current reference directions, the current relationship is:

\[
I_{DSP}=-I_{DSN}
\]

The negative sign indicates that the PMOS and NMOS drain currents have opposite reference directions.

**NMOS \(I_D\) versus \(V_{DS}\) characteristics**

The NMOS output characteristics show the variation of drain current with drain-to-source voltage for different gate-to-source voltages.

- The gate voltage is varied to obtain different characteristic curves.
- As \(V_{GSN}\) increases, the drain current increases.
- The curves illustrate the linear and saturation operating regions.

**PMOS \(I_D\) versus \(V_{DS}\) characteristics**

The PMOS output characteristics represent the variation of drain current with drain-to-source voltage for different gate-to-source voltages.

- The PMOS characteristics use negative voltage and current values under the selected reference convention.
- Increasing the magnitude of the PMOS gate-to-source voltage increases the magnitude of its drain current.
- These characteristics are used along with the NMOS curves to analyze inverter operation.

**Combined characteristics**

The NMOS and PMOS output characteristics are considered together using their common input and output voltage relationships. This provides the basis for the load-line analysis of the CMOS inverter.

<img width="1915" height="1078" alt="Screenshot 2026-12-21 214714" src="https://github.com/user-attachments/assets/4b7e4fc6-8fc3-429e-b63b-cb2a35d50d50" />

### 6.4 Load-Line Analysis

Load-line analysis is used to determine the output voltage corresponding to a particular input voltage.

For a selected input voltage, the NMOS and PMOS characteristics are represented using the common output voltage.

### For the NMOS:

\[
V_{GSN}=V_{IN}-V_{SS}
\]

\[
V_{DSN}=V_{OUT}-V_{SS}
\]

### For the PMOS:

\[
V_{GSP}=V_{IN}-V_{DD}
\]

\[
V_{DSP}=V_{OUT}-V_{DD}
\]

Since both transistors are connected to the same output node, they must have a common output voltage.

At DC equilibrium, the current through the PMOS balances the current through the NMOS:

\[
I_{DSP}=-I_{DSN}
\]

The corresponding NMOS and PMOS characteristic curves are superimposed. Their intersection represents the operating point for the selected input voltage.

This process is repeated for different input voltages:

- \(V_{IN}=0\text{ V}\)
- \(V_{IN}=0.5\text{ V}\)
- \(V_{IN}=1\text{ V}\)
- \(V_{IN}=1.5\text{ V}\)
- \(V_{IN}=2\text{ V}\)

The output voltage at each operating point is obtained from the intersection of the corresponding characteristics.


### 6.5 Voltage Transfer Characteristics (VTC)

The Voltage Transfer Characteristic describes how the output voltage of a CMOS inverter changes with respect to its input voltage.

After determining the output voltage at different input voltages using load-line analysis, the corresponding values are plotted with:

- Input voltage (\(V_{IN}\)) on the X-axis.
- Output voltage (\(V_{OUT}\)) on the Y-axis.

The resulting graph is called the CMOS inverter Voltage Transfer Characteristic (VTC).

**Load-Line Intersections and VTC**

The analysis includes:

- NMOS and PMOS load-line characteristics.
- Intersection points for selected input voltages.
- Corresponding output voltage values.
- The final inverter VTC curve.

<img width="1920" height="1080" alt="cmos_inverter_vtc" src="https://github.com/user-attachments/assets/54469f52-ab3d-43b4-9821-1184af687724" />

**VTC Observation Table**

For the simulation with \(V_{DD}=2\text{ V}\), the following approximate operating conditions are observed:

| \(V_{IN}\) (V) | \(V_{OUT}\) (V) | PMOS Region | NMOS Region |
|---:|---:|---|---|
| 0 | 2 | Linear | OFF |
| 0.5 | 1.5–2 | Linear | Saturation |
| 1 | 1 | Saturation | Saturation |
| 1.5 | 0–0.5 | Saturation | Linear |
| 2 | 0 | OFF | Linear |

**Explanation of Operating Points**

**1. When \(V_{IN}=0\text{ V}\)**

- PMOS is ON.
- NMOS is OFF.
- Output voltage is approximately 2 V.
- The PMOS operates in the linear region according to the observed table.

**2. When \(V_{IN}=0.5\text{ V}\)**

- PMOS operates in the linear region.
- NMOS operates in saturation.
- Output voltage is approximately between 1.5 V and 2 V.

**3. When \(V_{IN}=1\text{ V}\)**

- Both PMOS and NMOS operate in saturation.
- Output voltage is approximately 1 V.
- This operating point is near the switching region of the inverter.

**4. When \(V_{IN}=1.5\text{ V}\)**

- PMOS operates in saturation.
- NMOS operates in the linear region.
- Output voltage is approximately between 0 V and 0.5 V.

**5. When \(V_{IN}=2\text{ V}\)**

- PMOS is OFF.
- NMOS is ON.
- Output voltage is approximately 0 V.
- The NMOS operates in the linear region according to the observed table.

**Overall Observation**

As the input voltage increases from 0 V to 2 V, the output voltage decreases from approximately 2 V to 0 V.

This confirms the inverting operation of the CMOS inverter and demonstrates how the NMOS and PMOS characteristics determine its Voltage Transfer Characteristic.

## 7. Results and Observations

The following results summarize the important observations obtained during the Day 2 experiments.

| Experiment | Result / Observation |
|---|---|
| Velocity Saturation | Carrier velocity approaches a maximum value at high electric fields. |
| Device 1 | Peak current ≈ 410 µA. |
| Device 2 | Peak current ≈ 210 µA. |
| ID–VDS Analysis | Drain current was studied for different gate voltages. |
| ID–VGS Analysis | Drain current increased with gate voltage. |
| Threshold Extraction | VTH ≈ 0.77 V for the corresponding extraction setup. |
| CMOS Inverter | Complementary switching behavior of NMOS and PMOS was studied. |
| VTC Analysis | Relationship between input and output voltages was examined. |

## 8. Key Learning Outcomes

- Understood the physical concept of velocity saturation.
- Identified the differences between long-channel and short-channel MOSFETs.
- Studied the effect of transistor width and length on drain current.
- Practiced generating DC characteristic curves using NGSPICE.
- Learned how to interpret ID–VDS and ID–VGS plots.
- Understood threshold voltage extraction from transistor characteristics.
- Studied the switching operation of a CMOS inverter.
- Learned how transistor load characteristics contribute to CMOS VTC formation.

---

## 9. Conclusion

Day 2 provided practical knowledge of MOSFET electrical characteristics and CMOS inverter operation using SKY130 device models and NGSPICE simulations.

The experiments demonstrated that transistor dimensions have a significant influence on drain current and that velocity saturation becomes important in short-channel devices.

The ID–VDS and ID–VGS characteristics helped in understanding the operating regions of an NMOS transistor and estimating its threshold voltage.

The session also introduced CMOS inverter behavior through the complementary operation of NMOS and PMOS transistors and the analysis of their load characteristics.

Overall, this session strengthened the understanding of MOSFET device behavior, SPICE-based circuit analysis and the fundamental operation of CMOS circuits.

---

**Tools Used:** NGSPICE | SKY130 PDK | Ubuntu | Vim

