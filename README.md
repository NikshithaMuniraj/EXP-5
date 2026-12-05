# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Nikshitha M | **Reg. No.:** | 26009747 |
|---|---|---|---|
| **Date:** | 29.11.2026 | **Batch / Section:** | 26ODJ121 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1280" height="603" alt="WhatsApp Image 2026-12-05 at 18 43 36" src="https://github.com/user-attachments/assets/feea1244-448d-4350-aacb-596898bb04f2" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="787" alt="WhatsApp Image 2026-12-05 at 18 43 58" src="https://github.com/user-attachments/assets/26a7b9a5-4c0a-4a12-b509-5a2e1e9bc6bc" />



**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1042" height="542" alt="{FB8CADF6-D3AD-4749-840C-A212B5EBE83B}" src="https://github.com/user-attachments/assets/32d4712a-9579-4ade-bd3c-0b7b2b878826" />



**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1550" height="818" alt="{B2E67189-8370-4FA5-ABD5-856E1C286198}" src="https://github.com/user-attachments/assets/5b5e07b9-a972-4e17-8d95-25762086a6f5" />



**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 100 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10.0|5.00 |
| 2 |12.0 |6.00|
| 3 |14.0|6.24 |
| 4 |15.0 |6.26 |
| 5 |17.0|6.28|
| 6 |18.0 |6.28
| 7 |19 |6.29 |
| 8 |20|6.29 |

### B. Load regulation (Vin = 18 V, constant; VNL =  V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |5.00|
| 2 |150|6.00|
| 3 |200|6.22 |
| 4 |250|6.24|
| 5 |280|6.25 |
| 6 |300|6.25 |
| 7 |350|6.25 |
| 8 |380|6.25 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="784" alt="WhatsApp Image 2026-12-05 at 18 42 33" src="https://github.com/user-attachments/assets/906103c0-878c-45b7-ae33-e85699fb9f39" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="723" alt="WhatsApp Image 2026-12-05 at 18 42 55" src="https://github.com/user-attachments/assets/be3104a1-5945-422b-93f7-9a99dd3830d5" />



**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
