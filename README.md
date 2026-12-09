# SCADACore Live — RP2040 Underground Water Leakage Detection SCADA

A web-based **SCADA (Supervisory Control and Data Acquisition)** monitoring dashboard for an **RP2040-based Underground Water Leakage Detection System** using **two water flow sensors** (Inlet Flow Sensor `FT-101` and Outlet Flow Sensor `FT-102`), a pressure transducer, and solenoid valve control (`XV-101`).

---

## Key Features & Monitored Parameters

- **Dual Water Flow Sensor Differential Monitoring (`FT-101` & `FT-102`):** Compares inlet flow rate (`L/min`) against outlet flow rate (`L/min`) to detect underground water loss between two pipeline points.
- **Line Pressure (`Bar`):** Monitors pipeline pressure drops that typically accompany underground leaks or bursts.
- **Total Water Volume (`L` & `m³`):** Tracks cumulative water passed with a 3D cylindrical tank visual and counter reset option.
- **Flow Pulses (`Hz` & Total IRQ Pulses):** Displays Hall-effect flow sensor pulse frequency and cumulative interrupt counts from the RP2040.
- **Pipeline Status & Alarm Visualization:** Automatically switches between `NORMAL` and `LEAKAGE` states with visual alarms on the top bar, GIS map pin, Web HMI, and node summary table.
- **Normal vs. Leakage Live Chart:** Real-time dual-axis chart comparing pressure, inlet flow, and outlet flow trends.
- **Solenoid Valve Control (`XV-101`):** Interactive open/close control in the Web HMI and RP2040 register monitor.

---

## Project Structure

```text
rp2040-water-leakage-scada/
├── index.html      # Main SCADA dashboard layout, KPIs, GIS map, 3D tank & Web HMI
├── style.css       # Custom SCADA card styles, pipe flow animations & alarm states
├── script.js       # Dual flow sensor telemetry logic, Chart.js graph & RP2040 connector
└── README.md       # Project documentation
