![100 VA transformer • Electrical machines](./cover.svg)

**220 V / 22 V · 50 Hz · Single phase**

The secondary measured **22 V at no load** and **20 V under rated load**. Using the loaded voltage as the reference gives (22 − 20) / 20 = **10% regulation**.

**Course:** Energy Conversion Laboratory (EEE206)  
**Department:** Electrical & Electronics Engineering, United International University  
**Team:** Group 03

[Read the laboratory report](Energy%20project%20report.pdf)

---

## Overview

This project covers the full workflow of building a transformer: calculating design parameters (turns, current ratings, VA capacity), winding and assembling the core, and verifying performance with standard laboratory tests (no-load, load, rated-load, short-circuit).

## Specifications

| Parameter | Value |
|---|---|
| Rating | 100 VA |
| Primary voltage | 220 V AC |
| Secondary voltage | 22 V AC |
| Frequency | 50 Hz |
| Rated primary current | 0.455 A |
| Rated secondary current | 4.55 A |
| Type | Single-phase, step-down |
| Core | Laminated iron core |
| Cooling | Natural air |

## Components

- Laminated iron core and bobbin (former)
- Enamel-coated copper wire (primary and secondary windings)
- Insulation paper / tape, core clamps / screws
- Varnish (insulation, noise and vibration reduction)
- Terminal block and connecting wires
- Variac, multimeters, wattmeter, ammeter, load resistor / load bank
- Digital storage oscilloscope (UNI-T UTD2072CL)

## Construction

1. Selected a laminated core to reduce eddy-current losses.
2. Wound the **primary (220 V)** first on the bobbin.
3. Wound the **secondary (22 V)** on top to minimize leakage flux.
4. Insulated between layers to prevent turn-to-turn shorts.
5. Assembled the core, clamped it, and applied varnish for insulation, reduced humming, and thermal stability.

## Tests Performed

| Test | Purpose | Key readings |
|---|---|---|
| No-load | Core losses, voltage ratio | Vp = 220 V, Vs = 22 V |
| Load (100 Ω resistive) | Voltage, current, power under load | See report |
| Rated load | Behavior at design limit | Vp = 220 V, Vs = 20 V, Ip = 0.4 A, Is = 4.35 A, Pin = 70 W, Pout = 66 W |
| Short-circuit | Copper losses, equivalent impedance | Vsc = 26 V, Isc = unverified |

The secondary output was verified on an oscilloscope as a clean sinusoid at ≈ 50 Hz.



## Results

**Voltage regulation**

```
VR = (V_no-load − V_full-load) / V_full-load × 100
   = (22 − 20) / 20 × 100 ≈ 10 %
```

**Efficiency**

```
η = P_out / P_in × 100 = 66 / 70 × 100 ≈ 94.3 %
```

| Metric | Result |
|---|---|
| Voltage regulation | ≈ 10 % |
| Efficiency (rated load) | ≈ 94.3 % |
| Output frequency | ≈ 50 Hz |

## Safety Precautions

- Supply voltage applied gradually using a variac to avoid inrush current.
- Reduced voltage only during the short-circuit test.
- Tight, secure connections; instruments with suitable ranges.
- Transformer kept within rated limits and cooled between tests.

## Applications and Limitations

**Applications:** power supplies, battery chargers, control circuits.
**Limitations:** natural air cooling limits power density; manual winding can cause slight flux imbalance.


## Group 03

Hasan Rayhan Rabbe · Sabbir Ahmed · Ashikur Rahman · Md. Mahbubur Rahman · Faysal Mahmud · Jannatun Mawa Simu

The original project notes specify the MIT License for educational use.

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
