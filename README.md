# Airline Boarding Process Optimization

Monte Carlo simulations and dynamic modeling of aircraft boarding strategies in Python, demonstrating up to **39% reduction** in boarding times compared to industry-standard Back-to-Front methods.

## Overview

Airlines lose significant revenue from excessive boarding times — every extra minute at the gate increases fuel burn, delays downstream flights, and erodes customer satisfaction. This project uses discrete-event simulation and Monte Carlo trials to quantify the efficiency of different boarding strategies and identify optimal approaches for two aircraft types.

The project was developed in two phases:

**Phase 1** modeled a **Boeing 737-800** (single-aisle, 172 seats) and compared five boarding strategies head-to-head. **Phase 2** scaled the simulation to a **Boeing 787-9** (wide-body, dual-aisle, 347 seats), introducing real-world disruption scenarios such as oversized luggage, slow-moving passengers, family groups, and priority boarding.

## Key Results

### Phase 1 — Boeing 737-800 (50 Monte Carlo Trials)

| Strategy | Mean Steps | vs. Back-to-Front |
|---|---|---|
| Random | 297.0 | -31.3% |
| WILMA (Steffen-staggered) | 339.6 | -21.4% |
| WILMA (Window-Middle-Aisle) | 350.3 | -18.9% |
| WILMA (7-Group, ours) | 378.0 | -12.5% |
| Back-to-Front (5-row blocks) | 432.1 | baseline |

Our custom 7-Group WILMA strategy balances theoretical efficiency with real-world operational feasibility (clear group assignments, manageable gate announcements) while still achieving a meaningful 12.5% improvement over the industry-standard approach.

### Phase 2 — Boeing 787-9 (50 Monte Carlo Trials per Scenario)

| Scenario | WILMA (steps) | Back-to-Front (steps) | Improvement |
|---|---|---|---|
| Control | 567.6 | 929.1 | 38.9% |
| Oversized Luggage | 573.1 | 936.0 | 38.8% |
| Slow Mover | 574.7 | 929.4 | 38.2% |
| Family Boarding | 567.5 | 929.3 | 38.9% |
| Priority Boarding | 572.1 | 932.1 | 38.6% |

WILMA's advantage holds consistently (~39%) across all disruption scenarios, demonstrating robustness under realistic operating conditions.

## Methodology

The simulation engine models boarding as a discrete-event process:

1. **Seat map generation** — Programmatic construction of aircraft cabin layouts (single-aisle 3-3 for the 737; dual-aisle 3-3-3 with 1-2-1 Business for the 787).
2. **Passenger generation** — Each passenger is assigned a seat, a randomized dwell time (simulating luggage stowage), and a boarding group based on the active strategy.
3. **Aisle simulation** — Passengers enter through the aircraft door, walk along the aisle, and experience realistic interference (aisle congestion, seat-type blocking when inner passengers must pass seated outer passengers).
4. **Monte Carlo evaluation** — Each strategy is run across 50 independent trials with different random seeds to produce statistically robust mean boarding times with confidence intervals.
5. **Scenario testing** (Phase 2) — Controlled injection of disruptions (oversized luggage with 5x dwell time, half-speed passengers, family groups requiring same-group boarding, priority pre-boarders) to stress-test strategy robustness.

## Project Structure

```
airline-boarding-optimization/
├── README.md
├── data/
│   └── 737-800_seatmap.csv
├── phase-1-737/
│   ├── phase1_737_boarding_simulation.ipynb   # Full Phase 1 notebook
│   └── phase1_presentation.pdf                # Phase 1 project presentation
└── phase-2-787/
    ├── phase2_787_boarding_simulation.ipynb    # Full Phase 2 notebook (787-9 WILMA + animation)
    ├── phase2_boarding_trials.ipynb            # Monte Carlo trials with 5 disruption scenarios
    └── phase2_presentation.pdf                # Phase 2 project presentation
```

## Tech Stack

- **Python 3** — NumPy, Pandas, Matplotlib
- **Simulation** — Custom discrete-event engine with aisle/seat interference modeling
- **Statistical analysis** — Monte Carlo trials with confidence intervals
- **Visualization** — Animated boarding sequences (Matplotlib FuncAnimation), radar charts, seat map renderings

## How to Run

1. Clone the repository
2. Install dependencies: `pip install numpy pandas matplotlib`
3. Open either Phase notebook in Jupyter and run all cells

The Phase 1 notebook runs a full comparison of all five strategies and produces an animated boarding visualization. The Phase 2 notebook generates the 787-9 seat map, runs the WILMA simulation with animated Door-2 boarding, and executes Monte Carlo trials across all disruption scenarios.

## Business Impact

- **Fuel savings** — Reduced gate time directly lowers auxiliary power unit (APU) fuel consumption
- **On-time performance** — Faster boarding creates buffer against cascading delays
- **Customer experience** — Shorter, more structured boarding reduces passenger frustration and improves loyalty
- **Scalability** — The simulation framework generalizes to any aircraft layout and boarding policy, enabling airlines to test strategies before operational deployment
