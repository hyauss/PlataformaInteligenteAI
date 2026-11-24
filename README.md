<div align="center">

# Plataforma Inteligente AI

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Predictive machine learning microservice for urban emergency response fleet health monitoring and vehicle failure prevention.

</div>

## Table of Contents

- [About](#about)
- [Features](#features)
- [API Endpoints](#api-endpoints)
- [Built With](#built-with)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Team](#team)
- [License](#license)

## About

**Plataforma Inteligente AI** is the predictive artificial intelligence microservice of the Smart Urban Emergency Management Platform, developed as an academic capstone project (TCC) under the Mackenzie Smart Cities initiative. The service exposes a REST API built with Flask that receives real-time vehicle telemetry data (OBD-II and mechanical sensor signals) collected from operational ambulances.

> **Academic Disclaimer:** This project is an academic prototype inspired by Brazilian public emergency response workflows (SAMU 192 / CRU) and has no official affiliation with SAMU or the Brazilian Ministry of Health.

Using a pre-trained **Random Forest** classifier (`random_forest_ai4i_obd2.pkl`), the API predicts mechanical failure probabilities, computes a vehicle health score (`OPERACIONAL`, `ATENÇÃO`, `CRÍTICO`), and flags emergency vehicles requiring preventative maintenance before critical en-route breakdown happens.

## Features

- **Predictive Failure Scoring:** Real-time inference calculating failure probability from live OBD-II diagnostic parameters (`air_temperature`, `process_temperature`, `rpm`, `torque`).
- **Strict Telemetry Preprocessing:** Validates required fields, numeric types, and physical consistency bounds without silent fallback values.
- **Lightweight High-Throughput REST API:** Built with Flask for rapid response times in emergency dispatch decision flows.
- **Health Check & Diagnostics:** Dedicated endpoint for orchestration monitoring and service readiness.

## API Endpoints

- `GET /` — API health check and operational status.
- `POST /predict` — Submits OBD-II telemetry features (`air_temperature`, `process_temperature`, `rpm`, `torque`) and receives failure probability, health score, operational status, and threshold.

## Dataset & Attribution

The pre-trained model (`modelo/random_forest_ai4i_obd2.pkl`) was trained using features derived from the **AI4I 2020 Predictive Maintenance Dataset**, hosted on the UCI Machine Learning Repository and licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**:

> Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C

## Built With

- **Python 3.10+**
- **Flask** & **Flask-CORS** for REST API services
- **Scikit-Learn (`1.6.1`)** for the Random Forest classifier
- **Pandas & NumPy** for feature transformations and matrix calculations
- **Joblib** for high-efficiency model persistence and deserialization

## Getting Started

### Requirements

- Python 3.10 or later
- `pip` package manager

### Installation & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/hyauss/PlataformaInteligenteAI.git
   cd PlataformaInteligenteAI
   ```

2. Create and activate a virtual environment:
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   - **Windows:**
     ```bash
     python -m venv venv
     venv\Scripts\activate
     ```

3. Install dependencies (`scikit-learn==1.6.1` is pinned to match the serialized `.pkl` artifact):
   ```bash
   pip install -r requirements.txt
   ```

4. Launch the API server:
   ```bash
   python app.py
   ```

The API will be available at `http://localhost:5001`. Optional environment variables:
- `PORT` (default: `5001`)
- `FLASK_DEBUG` (default: `false`; set to `true` only for local development)
- `CORS_ORIGINS` (default: `*`; accepts comma-separated origins, e.g. `http://localhost:3000,http://localhost:8080`)

## Project Structure

```
PlataformaInteligenteAI/
├── app.py                      Flask application entry point and routing
├── requirements.txt            Python dependencies (pinned scikit-learn==1.6.1)
├── modelo/
│   └── random_forest_ai4i_obd2.pkl Trained Random Forest classification model
└── services/
    ├── preprocessing.py        Input feature sanitization, bounds checking and transformation
    └── prediction_service.py   Model execution and probability scoring service
```

## Team

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <a href="https://github.com/RafaelMRos"><img src="https://github.com/RafaelMRos.png" width="90" alt="Rafael M. Ros"/></a>
        <br/><sub><b>Rafael M. Ros</b></sub><br/><br/>
        <a href="https://github.com/RafaelMRos"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
      </td>
      <td align="center" width="25%">
        <a href="https://github.com/hyauss"><img src="https://github.com/hyauss.png" width="90" alt="Vinicius Marques"/></a>
        <br/><sub><b>Vinicius Marques</b></sub><br/><br/>
        <a href="https://github.com/hyauss"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
        <a href="https://www.linkedin.com/in/vinicius-marques-966918274/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
      </td>
    </tr>
  </table>
</div>

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Rafael M. Ros and Vinicius Marques.
