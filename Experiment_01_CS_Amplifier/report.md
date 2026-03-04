# Common Source (CS) Amplifier Using NMOS
## 180nm Technology Design Report

---

## 1. Objective

To design and analyze a Common Source (CS) amplifier using an NMOS transistor with:

- Technology Node: 180 nm
- Supply Voltage (VDD): 1.8 V
- Maximum Power: 20 µW
- Required Gain: 10
- Drain Current (ID): 10 µA

---

## 2. Given Data

Channel Length (L) = 180 nm  
Channel Width (W) = 483 nm  
Supply Voltage (VDD) = 1.8 V  
Threshold Voltage (VT) = 0.36 V  
Drain Current (ID) = 10 µA  
Load Resistance (RD) = 90 kΩ  
Process Transconductance (kn') = 230 µA/V²  
Oxide Thickness (tox) = 4.1 nm  
Electron Mobility (μn) = 27.3809 m m²/V·s  
Maximum Power (Pmax) = 20 µW  

---

## 3. Power Verification

P = VDD × ID  
P = 1.8 × 10 µA  
P = 18 µW  

Since 18 µW < 20 µW, power constraint is satisfied.

---

## 4. DC Operating Point Analysis

### 4.1 Drain Voltage

VD = VDD − (ID × RD)  
VD = 1.8 − (10 µA × 90 kΩ)  
VD = 1.8 − 0.9  
VD = 0.9 V  

VDS = 0.9 V  

---

### 4.2 Aspect Ratio

W/L = 483 / 180  
W/L = 2.683  

---

### 4.3 Overdrive Voltage (VOV)

Using:

ID = (1/2) kn' (W/L) VOV²  

10 µA = (1/2)(230 µA/V²)(2.683)VOV²  
10 µA = 308.545 µA/V² × VOV²  

VOV = 0.18 V  

---

### 4.4 Gate Voltage

VGS = VT + VOV  
VGS = 0.36 + 0.18  
VGS = 0.54 V  

---

### 4.5 Saturation Condition Check

VDS > VOV  
0.9 V > 0.18 V  

Therefore, transistor operates in Saturation Region.

---

## 5. Small Signal Analysis

### 5.1 Transconductance (gm)

gm = 2ID / VOV  
gm = 2(10 µA) / 0.18  
gm = 111 µS  

---

### 5.2 Voltage Gain (Av)

Av = −gm RD  
Av = −(111 µS)(90 kΩ)  
Av = −10  

Required gain of 10 is achieved.

---
# DC Sweep Analysis – Common Source NMOS Amplifier (180nm)

## Objective
To perform DC sweep analysis of the NMOS Common Source amplifier 
by sweeping the gate voltage (VGS) and observing the drain current (ID) 
and drain voltage (VD).

---

## Circuit Parameters

Channel Length (L) = 180 nm  
Channel Width (W) = 483 nm  
VDD = 1.8 V  
RD = 90 kΩ  
VT = 0.36 V  
kn' = 230 µA/V²  
tox = 4.1 nm  

---

## LTspice Netlist for DC Sweep

spice
* DC Sweep of Common Source NMOS Amplifier

VDD vdd 0 1.8
VGS gate 0 0

RD vdd drain 90k

M1 drain gate 0 0 NMOS W=483n L=180n

.model NMOS NMOS (
+ VTO=0.36
+ KP=230u
+ TOX=4.1n
)

.dc VGS 0 1.2 0.01

.print dc V(drain) I(M1)

.end <img width="1904" height="925" alt="experiment  1 dc sweep" src="https://github.com/user-attachments/assets/98610692-f334-4ce0-8268-0cd6b4cbee01" />


## 6. Oxide Capacitance Calculation

Cox = εox / tox  

Where:  
εox = 3.45 × 10⁻¹¹ F/m  
tox = 4.1 × 10⁻⁹ m  

Cox = 8.41 mF/m²  

Verification:

kn' ≈ μn Cox  

Matches approximately with given kn' = 230 µA/V².

---

## 7. Final Results Summary

Operating Region = Saturation  
Drain Voltage (VD) = 0.9 V  
Overdrive Voltage (VOV) = 0.18 V  
Gate Voltage (VGS) = 0.54 V  
Transconductance (gm) = 111 µS  
Voltage Gain (Av) = −10  
Power Dissipation = 18 µW  

---

## 8. Conclusion

The designed Common Source NMOS amplifier in 180nm technology:

- Satisfies gain requirement (Av ≈ 10)
- Operates within power limit (18 µW < 20 µW)
- Maintains proper saturation biasing
- Achieves stable DC operating point

Design requirements are successfully met.

