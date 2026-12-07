# Smart Pumping Station

I developed a two-pump station that keeps a tank between two water levels. A Siemens S7-1200 alternates the duty pump, switches to the standby pump on a fault and reports operating status through WinCC. I tested the control and data chain on a PLCSIM and WinCC bench.

[Français](README.fr.md) · [Video demonstration](https://youtu.be/cKYuNFylUhU) · [Technical report (PDF)](08_report/report_final.pdf)

![WinCC overview of the pumping station](04_hmi/screens/overview.png)

## How the station works

The PLC starts the duty pump at the low level and stops it at the high level. After a normal cycle, priority alternates. In an acceptance test, a running pump was faulted, the standby pump took over and WinCC displayed the alarm. A read-only OPC UA collector records the signals used by the dashboard and the anomaly rules. Each flag reports the measured values and the threshold that triggered it.

| Result | Evidence |
| --- | --- |
| **48 requirements traced to 69 recorded tests** | [Traceability matrix](01_requirements/requirements_traceability_matrix.csv) and [final test summary](06_tests/test_report_final.md) |
| **Five WinCC screens and 13 configured alarms** | [Operator guide](04_hmi/operator_guide.md) and [alarm matrix](02_design/alarm_matrix.csv) |
| **Six datasets and six explainable anomaly rules** | [Datasets](05_iiot_data/datasets/README.md), [dashboard preview](08_report/images/dashboard_live.png) and [detection results](05_iiot_data/anomaly_results.md) |

## Explore or run the project

- [PLC sources and TIA Portal notes](03_plc/notes_tia_portal.md) · [P&ID](02_design/diagrams/pid_simplified.pdf) · [I/O list](02_design/io_list.csv)
- [Data architecture](docs/data_architecture.md) · [KPI definitions](docs/kpi_definitions.md) · [Test and defect log](06_tests/defect_log.md)
- [Startup guide](docs/runbook.md) · [v1.0.0 release](https://github.com/HoraEmbedded/smart-pumping-station/releases/tag/v1.0.0) · [Troubleshooting](TROUBLESHOOTING.md)

[MIT license](LICENSE)
