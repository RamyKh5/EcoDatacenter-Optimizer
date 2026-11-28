# EcoDataCenter-Optimizer

**Machine Learning-Based Data Center Temperature Forecasting and Cooling Energy Optimization**

EcoDataCenter-Optimizer is a machine learning project that explores how predictive models can support more energy-efficient cooling strategies in data centers.

The system uses historical temperature and power-consumption measurements to forecast average room temperature 60 minutes ahead. Its predictions are then used in a simulated cooling-control strategy to evaluate potential energy savings.

## Project Overview

The project combines three main components:

- **Machine Learning:** Data preprocessing, feature engineering, LightGBM regression, and hyperparameter optimization using Optuna.
- **Backend API:** A FastAPI application that loads the trained model and exposes prediction and energy-simulation endpoints.
- **Frontend Application:** A React dashboard that communicates with the backend and presents predictions, model performance, and simulation results.

## Key Results

The final optimized LightGBM model was evaluated on a chronological test set containing 6,534 observations.

| Model | Test MAE |
|---|---:|
| Persistence baseline | 0.4480°C |
| Original LightGBM | 0.3455°C |
| Optimized LightGBM (Optuna) | **0.3205°C** |

The optimized model achieved a 7.24% reduction in MAE compared with the original LightGBM model.

The energy-management component also evaluates simulated cooling strategies. These results are retrospective simulations based on historical data and should not be interpreted as measured real-world HVAC energy savings.

## Dataset

The project uses the **AAU Temperature and Power Use** dataset.

The original measurements include:
- 48 temperature sensors.
- 3 power-consumption channels.
- Time-series measurements collected at one-second intervals.

The preprocessing pipeline aggregates the temperature sensors, resamples the measurements to one-minute intervals, and generates features for forecasting.

**Note:** Raw and processed datasets are not included in the repository. They must be obtained separately and placed in their corresponding directories.

## Machine Learning Pipeline

The forecasting workflow includes:

1. Exploratory data analysis.
2. Data cleaning and preprocessing.
3. Feature engineering and lag generation.
4. Chronological train/test splitting to avoid temporal leakage.
5. Baseline LightGBM model training.
6. Hyperparameter optimization using 30 Optuna trials.
7. Final model evaluation using Mean Absolute Error (MAE).
8. Model serialization for backend integration.

**Prediction target:** Average room temperature 60 minutes ahead.

## Energy Simulation

The energy-management component evaluates a predictive cooling strategy using strict and relaxed temperature targets.

The model's forecast helps determine whether the simulated controller can relax the cooling target. Energy consumption is then estimated using predefined mathematical cost functions.

The simulation is intended as an experimental evaluation framework. It does not represent a validated physical HVAC model or guarantee actual energy savings in an operational data center.

## Technology Stack

| Component | Technologies |
|---|---|
| Machine Learning | Python, Pandas, NumPy, Scikit-learn |
| Forecasting Model | LightGBM |
| Hyperparameter Optimization | Optuna |
| Backend | FastAPI, Uvicorn |
| Frontend | React, Vite, Recharts |
| Model Serialization | Joblib |
| Development | Jupyter Notebook, Git, GitHub |

## Repository Structure

```text
EcoDataCenter-Optimizer/
│
├── backend/                 # FastAPI application
├── ecodatacenter-app/       # React frontend
├── data/
│   ├── raw/                 # Original dataset (not tracked)
│   └── processed/           # Processed datasets (not tracked)
├── notebooks/               # Data analysis and ML experiments
├── src/                     # Reusable Python code
├── models/                  # Trained model artifacts
├── reports/                 # Project reports and figures
├── tests/                   # Tests
├── requirements.txt         # Root Python dependencies
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/RamyKh5/EcoDataCenter-Optimizer.git
cd EcoDataCenter-Optimizer
```

### 2. Set up the Python environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install the root dependencies:

```bash
pip install -r requirements.txt
```

### 3. Run the Backend

Open a terminal:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

The API will be available at:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

The backend requires the trained model artifact in the expected project location. Endpoints that depend on historical test data also require the processed dataset.

### 4. Run the Frontend

Open another terminal:

```bash
cd ecodatacenter-app
npm install
npm run dev
```

The frontend will be available at the local address displayed by Vite.

## API Endpoints

| Endpoint | Description |
|---|---|
| `/health` | Backend health and model availability |
| `/predict` | Generate a temperature forecast |
| `/model-info` | Retrieve model information |
| `/actual-vs-predicted` | Compare actual and predicted temperatures |
| `/energy-simulation` | Evaluate the simulated cooling strategy |

## Reproducibility

The notebooks document the project's experimentation process, including preprocessing, feature engineering, model training, hyperparameter optimization, and evaluation.

The trained model is provided in the repository. However, the original and processed datasets are excluded and must be obtained separately to reproduce the complete experimental pipeline.

## Limitations

- The forecasting model is evaluated on a historical dataset from a limited observation period.
- Energy savings are estimated through retrospective simulations rather than real HVAC measurements.
- The simulation does not include a complete physical thermal model or real-time feedback from cooling equipment.
- Results should be validated using additional datasets and real operational measurements before deployment.

## Team

- **Khelfaoui Ramy**
- **Gariti Feriel**

---
