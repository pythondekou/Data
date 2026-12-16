# Simulation data: effects of corruption and taxation on enterprises

This repository contains the simulation data behind Figures 3, 4 and 5 of a research article on how corruption and taxation affect enterprises. The data come from an agent-based model built in NetLogo, which follows enterprises over ten years as they become formal, become informal or close.

These are simulated data. They do not describe real, identifiable enterprises.

## File

`Data__ABM_Corruption_Tax_excelDecember_2026.xlsx`

| Sheet | Content |
|---|---|
| `Fig3_Type1_yearly` | Yearly number of type 1 enterprises (micro-enterprises) by status and scenario, years 0 to 10 |
| `Fig4_Type2_yearly` | Yearly number of type 2 enterprises (SMEs) by status and scenario, years 0 to 10 |
| `Fig5_Status_year10` | Status of the enterprises of each type after ten years, by scenario |

Each sheet also contains the corresponding charts.

## Scenarios

| Scenario | Corruption rate | Tax rate | Name in `Fig5_Status_year10` |
|---|---|---|---|
| Baseline | 33% | 33% | Baseline (33/33) |
| High corruption | 75% | 33% | Corruption 75% |
| High tax | 33% | 75% | Tax 75% |
| High corruption and high tax | 75% | 75% | Both 75% |

Each scenario includes 500 enterprises of each type.

## Variables

| Variable | Description |
|---|---|
| Year | Simulated year, from 0 (start) to 10 |
| Formal | Number of enterprises classified as formal |
| Informal | Number of enterprises classified as informal |
| Closed | Number of enterprises classified as closed |
| Not reclassified | Number of enterprises that met none of the decision rules: 500 − (formal + informal + closed) |
| Total | Sum of the four categories (500 for each type) |

In the `Fig3_Type1_yearly` and `Fig4_Type2_yearly` sheets, the data are arranged in three blocks: (a) formal, (b) informal and (c) closed enterprises. Each block has one row per year and one column per scenario.

## Contact

Paul Python Ndekou Tandong
Department of Computer Engineering, Higher Institute of Technology of Mamou (ISTM), Guinea
GitHub: [pythondekou](https://github.com/pythondekou)
