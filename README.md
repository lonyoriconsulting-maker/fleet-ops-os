# Fleet Operations OS

**Modular Fleet & Logistics Operations Manager operating system built for East African transport and safari operators.**  
Zero-dependency Python calculators and standardized operational templates covering weekly fleet KPIs, cost-per-km (CPK/TCO), fuel variance monitoring, and driver scorecards.

## Modules
- **`module-01/` — Weekly Operations One-Pager (`weekly_ops_onepager.csv`)**: Executive weekly KPI tracker covering fleet utilisation, CPK, fuel variance %, preventive maintenance (PM) compliance, safety incident rates, and compliance expiries.
- **`module-02/` — CPK & Total Cost of Ownership (`cpk_tco_calculator.py`)**: Deterministic calculator for cost per kilometer (fuel, maintenance, tyres, driver, insurance, depreciation, overheads, permits), annual TCO, and repair-vs-replace thresholds.
- **`module-03/` — Fuel Variance Monitor (`fuel_variance_monitor.py`)**: Detects abnormal fuel burn and potential siphoning between expected vs. actual litres consumed per route.
- **`module-04/` — Driver Scorecard (`driver_scorecard.py`, `driver_scorecard_input.csv`)**: Composite driver performance scoring across fuel efficiency, harsh braking/acceleration, overspeeding, idling %, and safety incidents.

## Quickstart
```bash
python3 module-02/cpk_tco_calculator.py
python3 module-03/fuel_variance_monitor.py
python3 module-04/driver_scorecard.py
```

## Ecosystem Integration
- Consumed alongside [`telematics-safety-engine`](https://github.com/lonyoriconsulting-maker/telematics-safety-engine) and [`fleet-quote-twin`](https://github.com) to power live fleet risk scoring and commercial quoting.
