# Reheat Rankine Cycle Simulation (Aspen HYSYS)

## Overview
This repository contains a steady-state Aspen HYSYS (v12.1) simulation of an **ideal Reheat Rankine Cycle** using pure water as the working fluid (`1 lb/hr` basis) and the **ASME Steam** property package.

The model covers the closed steam power loop—pumping, steam generation, high-pressure expansion, constant-pressure reheating, low-pressure expansion, and condensation—assuming zero pressure drop across heat exchangers and 100% isentropic efficiency for rotating equipment.

## Objectives
- Build a converged closed-loop Reheat Rankine Cycle flowsheet in Aspen HYSYS.
- Automate thermal efficiency calculation directly inside the flowsheet using the HYSYS Spreadsheet tool.
- Link reheater inlet and outlet pressures dynamically so the effect of intermediate (reheat) pressure on cycle efficiency and turbine exit steam quality can be tested without manual re-specification.

## Process Summary & Key Results

| Stream / Unit | Key Operating Data |
|---|---|
| **Boiler (`E-100`)** | `193.7°F → 600.0°F` at `600 psia` \| Duty (`q1`): `1127.6 Btu/hr` |
| **HP Turbine (`K-101`)** | `600 psia → 200 psia` \| Work (`wt1`): `102.6 Btu/hr` \| Outlet Vapor Frac: `0.9875` |
| **Reheater (`E-101`)** | `381.8°F → 600.0°F` at `200 psia` \| Duty (`q2`): `134.9 Btu/hr` |
| **LP Turbine (`K-100`)** | `200 psia → 10 psia` \| Work (`wt2`): `251.5 Btu/hr` \| Outlet Vapor Frac: `0.9265` |
| **Condenser (`E-102`)** | `10 psia` (`VF: 0.9265 → 0.0`) \| Duty (`Q-103`): `910.2 Btu/hr` |
| **Pump (`P-100`)** | `10 psia → 600 psia` \| Work (`wp`): `1.812 Btu/hr` |

- **Net Work Output:** `352.3 Btu/hr`
- **Total Heat Input:** `1262.4 Btu/hr`
- **Thermal Efficiency:** **27.90%**
- **Overall Energy Imbalance:** `0.00%`

## Project Highlights
- **Dynamic Pressure Coupling (`SET-1`):** Stream 3 pressure is tied to Stream 2 pressure (`Multiplier = 1.0`, `Offset = 0 psi`), keeping the reheater isobaric whenever the intermediate pressure is varied.
- **Automated Efficiency Tracking (`SPRDSHT-1`):** Imports all turbine, pump, and heater duties (`wt1`, `wt2`, `wp`, `q1`, `q2`) and calculates cycle thermal efficiency via `=(wt1 + wt2 - wp) / (q1 + q2)`.
- **Steam Quality Check:** Reheating at `200 psia` keeps the LP turbine exhaust at `92.65%` vapor quality (`7.35%` moisture), avoiding excessive wetness at the low-pressure stage.
- **Accurate Water/Steam Thermodynamics:** Uses the `ASME Steam` package rather than general cubic equations of state, which is the standard choice for pure steam power cycles.

## Notes & Assumptions
- Simulated on a `1 lb/hr` mass flow basis (specific values scale linearly with mass flow rate).
- Ideal cycle assumptions: 100% adiabatic efficiency for turbines and pump; `0 psi` pressure drop in boiler, reheater, and condenser.
- *(Optional: If you ran a Case Study on reheat pressure, add the plot/table here.)*

## Files
- `reheat_rankine_cycle.hsc` — Aspen HYSYS v12.1 simulation case
- `report.txt` — Exported HYSYS input/output summary