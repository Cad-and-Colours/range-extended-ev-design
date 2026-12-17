# Range-Extended Electric Vehicle (REEV) for Intercity Operation

Design, sizing and simulation of a **series range-extended EV** built on a Nexon EV-class compact SUV with a **Maruti Suzuki K10C 1.0 L range extender**, for a **282 km Delhi–Jaipur** mission on NH48.

Course project for **ME F317 – Engines, Motors & Mobility**, BITS Pilani (Nov 2026)
**Team:** Abhik Pal · Lakshmanan Annamalai Ganapath · Aaryan Mohanty

---

## Problem

The battery-only version of the car runs out at **about 90 km**, leaving it **188 km short** of Jaipur. The goal was to add a range extender that completes the trip while keeping electric-only driving for city use and adding minimal mass.

## Powertrain (Series Architecture)

Fuel tank (25 L) → **K10C engine** (998 cc, 49 kW) → **Generator** (35 kW) → Rectifier → **350 V DC bus** ← **Battery** (19.3 kWh NMC)
DC bus → Inverter → **PMSM motor** (110 kW, 215 Nm) → 9:1 gear + differential → Front wheels

The engine has no mechanical link to the wheels, so it can run near its best efficiency point (**246 g/kWh, 33% efficient**) at any road speed.

---

## Design Targets

| Target | Required | Achieved |
|---|---|---|
| Electric-only range | ≥ 80 km | **88 km** |
| Total range | ≥ 340 km | **439 km** |
| 0–100 km/h (full load) | ≤ 12 s | **11.5 s** |
| Top speed | ≥ 140 km/h | **140 km/h** |
| 3% grade at 80 km/h on genset only | Sustain | **35 kW ≥ 27.1 kW** |
| Launch gradeability (25%) | 175 Nm | **215 Nm** |
| Added mass vs BEV | ≤ +200 kg | **+32 kg** |
| Fuel tank | ≤ 30 L | **25 L** |

## Mission Profile
- **City exit:** 21 km of ECE-15/MIDC urban cycles
- **NH48 highway:** 230 km at 80–100 km/h, with overtakes and 3 tolls
- **Aravalli hills:** ±3.5% grade over 15 km
- **City arrival:** 16 km urban
- **Mean speed:** 57 km/h; **trip time:** 4.9 h

---

## Modelling
- **Road load:** rolling resistance + aerodynamic drag + grade + inertia
- **Battery:** internal-resistance model with SoC integration and I²R heat
- **Engine:** BSFC map built from bmep/fmep relations and Barnes–Moss friction, fitted to K10C ratings
- **Simulink model:** four MATLAB Function blocks (drive cycle, vehicle + motor, genset controller, battery + fuel), 1 s fixed step, 60% regenerative braking

## Engine Control Strategies
| Strategy | Logic |
|---|---|
| **1 – Constant power** | Engine on at SoC < 0.20, off at SoC > 0.30; runs only at the best-BSFC point (25 kW) |
| **2 – Demand-following** | Engine follows load along the optimal BSFC line (8–35 kW) and holds SoC near 0.25 |

---

## Results

| Run | Case | Fuel (L) | L/100 km | Engine starts | Battery throughput (kWh) |
|---|---|---|---|---|---|
| R0 | Battery only | – (stops at 90.1 km) | – | 0 | 16.3 |
| R1 | Constant power, flat | 12.57 | 4.46 | 8 | 45.1 |
| R2 | Demand-following, flat | 14.45 | 5.13 | 2 | 20.3 |
| R3 | Constant power, hilly + full load | 13.76 | 4.88 | 7 | 46.3 |
| R4 | Demand-following, hilly + full load | 15.66 | 5.56 | 2 | 22.7 |

**Key takeaways**
- **Constant power uses about 13% less fuel** (12.6 L vs 14.5 L on the flat route)
- **Demand-following cuts battery throughput by 55%** and engine starts from 8 to 2, which is better for battery life and cold-start emissions
- The hills and a full load of 5 passengers add about **1.2 L** with either strategy

---

## Thermal Management
- **Engine radiator:** 38.6 kW duty, **0.54 m²** face area (coolant 82 °C, ambient 45 °C)
- **Low-temperature loop** (generator, motor, battery): 9 kW, 0.56 m²
- **Battery heat:** peaks at 4.4 kW during acceleration, averages about 0.1 kW
- **CFD (Ansys Fluent):** water-cooled 5×5 cell module keeps all cells between **298 and 301 K**, a spread of about 3 K, under the usual 5 K limit
- A/C at 3 kW raises fuel use by **27%** on the laden hill route

## Optimisation and Validation
- **Sizing sweep:** 40 of 77 battery–generator combinations were feasible. The binding limits are about 16.5 kWh (EV range) and about 27 kW (grade).
- **Benchmarked** against the BMW i3 REx and Mazda MX-30 R-EV
- **Three independent models** (Simulink, quasi-static, Willans) agree within 2–6% on Strategy 1 fuel use
- **DC-bus energy balance residual:** 0.000%

---

## CAD Packaging
A **Fusion 360** layout fits the full powertrain into a 3,993 × 1,811 × 1,606 mm SUV envelope (2,498 mm wheelbase): engine and generator ahead of the front axle, battery between the axles, tank ahead of the rear beam.

## Limitations
- Quasi-static model with constant component efficiencies
- K10C BSFC map estimated rather than measured
- One synthetic route, with no warm-up, ageing or thermal transients
- CFD covers a single steady module with uniform heat generation

## Tools
`MATLAB` `Simulink` `Ansys Fluent` `Fusion 360`
