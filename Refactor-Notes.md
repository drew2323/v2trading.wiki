# Research

- **Multi-Timeframe, Multi-Account**
- **BT (Backtesting)**
  - Vector-based
  - Event-based
- Live pluggable
- Param optimization & robust testing
- Cross-validation
- Result visualization
- Strategy grouping / portfolio → Results
- Multi-step support
  - Screener selection
  - Continuous model retraining
- Run modes
  - Daily
  - Continuous
- Quick prototyping
  - Enablers (classes, TOML conf, ML support/suggestions, config, new data feeds)
  - FE visual mngmt
- App monitoring (framework status, components status), Devops monitoring
- Live insights (visualization of realt ime
---

# Dev Guidelines

- Understand architecture and components
- Strict Inputs / outputs of components

---

# Architecture

- Multi-process
- Vector/event support

# Fronted

## Data
Enables to fetch data from various sources from various resolutions (tick to aggregated) given by profile, also can be either created based on existing (resample from aggdata, generated from tickdata, or fetched remotely)
Cache support

- market conf

- data source conf profile - source mapping(fetched, populated), conditions etc.

- cache support 
- automated continuous loader (automate adding new data )



## Research
## LIVE
## MONITORING
## CONF
Market conf - trading hours cont vs 5/8 or market cal function)