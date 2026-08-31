# CNT-CP ML Work

This folder contains the control-plane and machine-learning work for the SDN / network optimization project. It combines:

- Mininet topology setup for a small OpenFlow network
- Ryu controller logic for basic switching and packet flow management
- A dedicated ML pipeline for predictive traffic engineering and link utilization forecasting

## Project Structure

```text
cnt_cp/
├── README.md                    # Project overview and usage notes
├── basic_switch.py              # Simple Ryu learning switch controller
├── path_switch_controller.py    # Path/controller logic for traffic flow decisions
├── topology.py                 # Basic Mininet topology
├── topology_v2.py              # Updated or variant topology setup
├── cnt-ml/                     # Machine learning pipeline for predictive SDN forecasting
│   ├── README.md
│   ├── src/
│   ├── data/
│   ├── models/
│   ├── results/
│   └── run_all_phases.sh
└── ...
```

## ML Focus

The ML work under [cnt-ml/README.md](cnt-ml/README.md) is focused on predicting future link utilization in an SDN environment.

Main goals:

- Forecast link utilization 5 seconds ahead
- Detect possible congestion before it happens
- Support proactive rerouting in a software-defined network
- Compare baseline and advanced models

### Models used

- Persistence baseline
- Linear regression
- XGBoost / Gradient Boosting regressor
- GRU-based recurrent neural network

### Key ML workflow

1. Generate synthetic or real telemetry data
2. Validate data schema and quality
3. Clean and interpolate missing values
4. Engineer time-window features and target labels
5. Split data chronologically to avoid leakage
6. Train and evaluate models
7. Save model artifacts and performance metrics
8. Use predictions for network decisions or rerouting logic

## Running the ML pipeline

From the `cnt-ml` folder:

```powershell
cd cnt-ml
python src/generate_synthetic_data.py
python src/validate_schema.py
python src/clean_data.py
python src/build_features.py
python src/split_data.py
python src/train_baselines.py
python src/train_xgboost.py
python src/evaluate.py
```

Or use the batch runner:

```powershell
cd cnt-ml
bash run_all_phases.sh --yes
```

## Notes

- The ML pipeline is designed for network telemetry with fields such as:
  - timestamp
  - link_id
  - utilization
  - throughput
  - delay
  - packet_loss
  - queue_occupancy
  - active_flows
- Model artifacts are saved under the `cnt-ml/models/` folder.
- Evaluation results are saved under the `cnt-ml/results/` folder.

## SDN / Controller context

The controller scripts in this repository provide the network-side environment for the ML logic:

- `basic_switch.py` implements a basic learning switch in Ryu
- `path_switch_controller.py` is intended for traffic-aware or path-based control decisions
- `topology.py` and `topology_v2.py` define the Mininet network layout

This lets the project move from raw packet forwarding to intelligent, prediction-assisted traffic engineering.

## Summary

This repository is a practical SDN + ML project where network telemetry is analyzed to predict congestion and support proactive control decisions. The machine-learning component is the most important part of the intelligent routing work and is organized under the [`cnt-ml`](cnt-ml) directory.
