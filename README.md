# Microgrid Operational Data with Multi-Horizon Forecasting and Fault Scenarios

[![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Dataset](https://img.shields.io/badge/Dataset-CSV-blue.svg)]()
[![Python](https://img.shields.io/badge/Python-3.8%2B-green.svg)]()

## Overview

This dataset addresses a critical gap in microgrid AI research by providing **integrated operational data** that combines realistic multi-horizon forecasting targets, comprehensive fault scenarios, and complete operational context. Unlike existing datasets that treat forecasting, fault detection, and control optimization as separate problems, this dataset captures all three dimensions simultaneously.

## Key Features

- **Temporal Resolution**: 15-minute intervals
- **Total Features**: 33 columns
- **Format**: CSV time-series data
- **Fault Types**: 7 categories (normal, sensor_failure, inverter_trip, grid_problem, battery_fault, heat_wave, cyber_attack)
- **Forecasting Horizons**: 15min, 1hr, 4hr, 24hr ahead for solar, load, and net load
- **Power Range**: Solar (0-500 kW), Load (60-450 kW), Battery (±100 kW)

## Dataset Structure

### Power Measurements
- `solar_power_kw`: Solar PV generation (0-500 kW)
- `load_demand_kw`: Electrical load demand (60-450 kW)
- `battery_power_kw`: Battery charging/discharging (-100 to +100 kW)
- `grid_power_kw`: Grid import/export (bidirectional)
- `net_load`: Load minus solar generation

### Battery Storage
- `battery_soc_percent`: State of Charge (0-100%)
- `battery_soh`: State of Health (95-100%)
- `battery_temp_c`: Battery temperature
- `soc_at_limit`: SOC boundary indicator

### Forecasting Targets (4 horizons each)
- **Solar**: `solar_target_15min`, `solar_target_1hr`, `solar_target_4hr`, `solar_target_24hr`
- **Load**: `load_target_15min`, `load_target_1hr`, `load_target_4hr`, `load_target_24hr`
- **Net Load**: `netload_target_15min`, `netload_target_1hr`, `netload_target_4hr`, `netload_target_24hr`

### Operational Context
- Grid voltage and frequency
- Environmental conditions (temperature, irradiance)
- Equipment temperatures (PV, battery, inverter)
- Time-of-use pricing ($0.08-$0.15/kWh)
- Data quality indicators

### Fault Scenarios
| Fault Type | Description |
|------------|-------------|
| `normal` | Normal operation (no faults) |
| `sensor_failure` | Sensor malfunction or measurement error |
| `inverter_trip` | Inverter protection activation |
| `grid_problem` | Grid voltage/frequency disturbances |
| `battery_fault` | Battery management system faults |
| `heat_wave` | Extreme temperature conditions |
| `cyber_attack` | Simulated cybersecurity incident |

## Quick Start

### Loading the Data

**Python (pandas):**
```python
import pandas as pd

# Load dataset
data = pd.read_csv('microgrid_data_realistic.csv')

# Parse timestamp
data['timestamp'] = pd.to_datetime(data['timestamp'])

# Set timestamp as index
data.set_index('timestamp', inplace=True)

# Filter high-quality data only
clean_data = data[data['data_quality'] == 1]

# Handle missing forecasts (-500.0 placeholder)
forecast_cols = [col for col in data.columns if 'target' in col]
data[forecast_cols] = data[forecast_cols].replace(-500.0, pd.NA)
```

**R:**
```r
# Load dataset
data <- read.csv('microgrid_data_realistic.csv')

# Parse timestamp
data$timestamp <- as.POSIXct(data$timestamp)

# Filter high-quality data
clean_data <- data[data$data_quality == 1, ]
```

**MATLAB:**
```matlab
% Load dataset
data = readtable('microgrid_data_realistic.csv');

% Parse timestamp
data.timestamp = datetime(data.timestamp, 'InputFormat', 'yyyy-MM-dd HH:mm:ss');

% Filter high-quality data
clean_data = data(data.data_quality == 1, :);
```

## Research Applications

### 1. Forecasting & Prediction
- Short-term to day-ahead solar and load forecasting
- Multi-horizon probabilistic forecasting
- Deep learning models (LSTM, GRU, Transformers)
- Forecast accuracy under fault conditions

### 2. Fault Detection & Diagnosis
- Supervised fault classification
- Unsupervised anomaly detection
- Early warning systems using pre-fault signatures
- Cybersecurity threat detection

### 3. Energy Management Optimization
- Battery charging/discharging strategies
- Economic dispatch with time-of-use pricing
- Reinforcement learning for control
- Model Predictive Control (MPC)

### 4. Integrated AI Systems
- Multi-task learning (forecasting + fault detection + optimization)
- Transfer learning across operational regimes
- Robust models maintaining performance during disturbances

### 5. Additional Applications
- Time-series analysis (ARIMA, seasonal decomposition)
- Causal inference and Granger causality
- Digital twin development
- Battery degradation studies
- Power quality assessment
- Educational coursework

## Example Scripts

This repository includes example analysis scripts:

- **`forecasting.py`**: Multi-horizon forecasting models
- **`anomaly_detection.py`**: Fault detection algorithms
- **`optimization_and_results.py`**: Energy management optimization
- **`visualization.py`**: Data visualization and exploratory analysis
- **`Random_Forest_Regressor_prediction_solar_power_generation.ipynb`**: Jupyter notebook example

## Important Notes

### Data Quality Considerations
- **Forecasting placeholders**: -500.0 indicates unavailable forecasts
- **Class imbalance**: ~85-90% normal operation, ~10-15% fault scenarios
- **Data quality flag**: Filter by `data_quality=1` for high-quality data only
- **Simulation-based**: Generated from models, not physical hardware

### Sign Conventions
- `battery_power_kw`: Negative = discharging, Positive = charging
- `grid_power_kw`: Negative = export to grid, Positive = import from grid

### Physical Constraints
- Battery SOC constrained at 0-100% (indicated by `soc_at_limit`)
- Grid voltage typically 0.95-1.05 pu (deviates during `grid_problem` faults)
- Grid frequency typically 49.8-50.2 Hz

## Documentation

Detailed documentation is available in the following files:

- **`Dataset_Abstract_Concise.txt`**: Concise abstract for IEEE DataPort
- **`IEEE_DataPort_Abstract.txt`**: Comprehensive dataset description
- **`Records_and_Storage.txt`**: File structure and column descriptions
- **`Data_Structure_and_Storage.txt`**: Storage format and specifications
- **`Insights_and_Notes.txt`**: Caveats, limitations, and usage recommendations

## Citation

If you use this dataset in your research, please cite:

```bibtex
@dataset{microgrid_forecasting_fault_2024,
  title={Microgrid Operational Data with Multi-Horizon Forecasting Targets and Fault Scenarios},
  author={[Your Name]},
  year={2024},
  publisher={IEEE DataPort},
  url={https://github.com/GRACENGARI/PES-FINAL-DATASET}
}
```

## License

This dataset is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to:
- **Share**: Copy and redistribute the material
- **Adapt**: Remix, transform, and build upon the material

Under the following terms:
- **Attribution**: You must give appropriate credit and indicate if changes were made

## Contact

For questions, issues, or collaboration opportunities, please:
- Open an issue on this GitHub repository
- Contact: [Your Email]

## Acknowledgments

This dataset was developed to address the critical gap between laboratory AI performance and real-world microgrid deployment, enabling researchers to develop robust, integrated AI systems for next-generation smart grids.

---

**Keywords**: Microgrid, Renewable Energy, Solar Forecasting, Load Forecasting, Fault Detection, Battery Storage, Energy Management, Machine Learning, Time Series, Smart Grid, Anomaly Detection, Optimization
