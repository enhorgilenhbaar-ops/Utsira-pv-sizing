# Utsira PV and battery sizing

UiS project TNU100, Aug–Dec 2026. Supervisors: Mohammad Mansouri (UiS) and Aleksi Mankonen (LUT).

An hourly model of a PV plant with battery storage that covers the electricity demand of Utsira, a Norwegian island municipality (about 220 inhabitants, 3.29 GWh in 2025), without supply from the mainland. Python, pandas, pvlib, Jupyter.

Status: `Scaling_first.ipynb` is the last version of the notebook (saved 1 Dec 2026). The numbers below were reproduced from a clean run on 7 Dec 2026 and match the outputs stored in the notebook. Unit prices are placeholders and some supplier data is still open (see "Limits and open items").

## Result in short

| Item | Value |
|---|---|
| Demand 2025 | 3,292.5 MWh a year; peak 660.9 kW, mean 375.9 kW |
| Tilt | 0° (flat), chosen from 13 tilts (0–60°) and 2 orientations with an energy-per-land-use index (Landen: 268.5 at 0°, 23.5 at 40°, 10.7 at 60°; higher is better) |
| PV field | 199 tables (first estimate without losses: 145), 398 strings of 24 modules, 9,552 modules of 450 W, 4.30 MWp |
| PV energy | 4,543.5 MWh DC at the modules; 4,131.5 MWh used in the battery simulation, after cable loss (0.34 %), MPPT (99 %), inverter (96 %) and other operating losses (4 %) |
| Inverters | 17 × Solis 250K-PLUS (4,250 kVA), DC/AC ratio 1.01, no clipping in 2025; 4,483.7 MWh AC with the datasheet efficiency (98.7 %) |
| Battery | 1,992 MWh nominal, 1,594 MWh usable (10–90 % state of charge), converter 3,000 kW (24 × 125 kW) |
| Island operation, second simulated year | 0 kWh unserved, 179.8 MWh of PV curtailed, battery discharges 2,177 MWh, battery temperature 1.6–18.7 °C, stored energy at the end of the year equals the start (+0.5 MWh) |

Reading: PV is strongest in May (766 MWh against a demand of 239 MWh) and weakest in December (26 MWh against 328 MWh), so an island without a grid connection needs seasonal storage. The battery delivers about 1.4 times its usable capacity a year. In a first cost estimate with placeholder prices the battery is 99.5 % of the investment (400.3 M€ in total; levelised cost 10.97 €/kWh at a battery price of 200 €/kWh and 2.78 €/kWh at 50 €/kWh; discount rate 5 %, life 20 years, O&M 1 % of CAPEX a year). These prices are not quotes. The estimate shows which part dominates, not what the system would cost.

## Data

- **Demand:** 8,760 hourly values for 2025 in `UtsiraHC2025_1.xlsx`.
- **Weather and sunlight:** hourly air temperature, direct radiation, irradiance on the tilted plane and wind speed from Open-Meteo (reanalysis data) for 59.297 N, 4.898 E, 19 m, year 2025. There are 26 CSV files: tilts 0° to 60° in 5° steps, facing south (`open-meteo-59.30N4.90E19m{tilt}tilt.csv`) and north (`open-meteo-59.30N4.90E19m-{tilt}tilt.csv`).

## Method (`Scaling_first.ipynb`)

Each step has a note in the notebook with the reason, the formulas and the assumptions. Some notes still show numbers from earlier runs (for example in the first-result tables of the battery steps), and steps 11.1–11.2 (combiner boxes) are kept as the earlier layout. Where a note and the printed output of a cell differ, the output is the reference.

1. Hourly demand and weather data, and a simple PV power per m² for each tilt (module efficiency with a temperature coefficient).
2. Row spacing against shading at the winter solstice (pvlib solar position), panel area for the yearly demand, whole modules and strings, and a land-use index to compare tilts (#9).
3. Single-diode module model: solved by hand with least squares from the datasheet (#10.1) and with the pvlib De Soto model and Faiman cell temperature (#10.2).
4. Layout and DC cable model with temperature-dependent resistance (earlier combiner-box layout, #11.1–#11.2), then the final string-inverter layout with the Solis 250K-PLUS (#11.3–#11.4): cold open-circuit voltage, input current per MPPT input, number of inverters.
5. Battery sizing from the cumulative energy balance with a loss iteration (#12), then a battery temperature model (#13): lumped thermal model (Newton cooling), efficiency that depends on temperature, Arrhenius self-discharge and no charging below 1 °C.
6. Bisection search for the smallest battery that leaves no demand unserved, for the chosen number of tables (#14): two simulated years, judged on the second, and the year must close. Then the four most critical weeks (#15), inverter sizing (#16), monthly balance and plots (#17) and a first cost estimate (#18).

## Limits and open items

- **Prices:** unit prices, discount rate, life and O&M are placeholders. Replace them with quotes before any cost conclusion.
- **Battery data:** 240 kWh per cabinet and no charging below 1 °C are manufacturer values (LVFU) as cited in the notebook. The thermal parameters, the temperature dependence of the efficiency, the round-trip efficiency of 0.95 and the self-discharge (1 % per month at 25 °C, activation energy 40 kJ/mol) are proxy values or assumptions. A quick check with the notebook's own functions and the same battery (not a notebook cell): at 2 % per month 22.2 MWh stay unserved, at 3 % 45.3 MWh. Supplier data for self-discharge and cold operation would change the battery size most.
- **Weather and PV model:** one weather year (2025, reanalysis data). Front-side output only; the datasheet rear-side gain of 1.08 enters only the inverter input-current check. Snow, soiling, mismatch and ageing are covered only by one 4 % operating-loss factor, and there is no shading from objects.
- **Two loss bases:** the battery simulation uses MPPT 99 %, inverter 96 % and operating losses 4 %, and its cable loss still comes from the earlier combiner-box layout (15.3 MWh, 0.34 %). The inverter check (#16) uses the datasheet efficiency of 98.7 % and the cable loss of the final string-inverter layout (0.8 MWh, 0.017 %, with a placeholder cable run of 9.2 m), without the MPPT and operating factors. That is why its AC energy is higher than the PV energy of the battery simulation. The battery simulation is the more conservative of the two.
- **Inverter:** availability of the Solis 250K-PLUS in Norway is unconfirmed. The notebook names the 255K-PLUS (255 kVA, DC/AC ratio 0.99) as the fallback.
- **Tilt comparison:** the module count above 0° is overstated in the comparison (noted in #9). The 0° result is not affected.
- **System:** the plant is modelled as an island system. No grid connection is modelled.

## Run

1. Install the packages: `pip install -r requirements.txt`
2. Open `Scaling_first.ipynb` in Jupyter from this folder (the data files must be in the same folder).
3. Run **Kernel → Restart & Run All**. It takes about 2 minutes.

The clean run on 7 Dec 2026 used Python 3.13, NumPy 2.3, pandas 3.0, SciPy 1.18 and pvlib 0.16, took 122 seconds and finished without errors.

## Author

Enkhbayar Enkh-Orgil, LUT University (exchange studies at the University of Stavanger).
