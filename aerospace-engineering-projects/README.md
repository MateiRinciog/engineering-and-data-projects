# Aerospace Engineering Projects

This folder contains academic and personal projects related to aerospace engineering, aircraft systems, thermodynamics, propulsion, and technical calculations.

## Projects

### Rotax 914 Thermodynamic Cycle Analysis

A technical aerospace engineering project focused on the intake process, compression process, and ideal thermodynamic cycles of the Rotax 914 aircraft piston engine, comparing naturally aspirated and turbocharged operating cases.

## Topics Covered

- Aerospace engineering
- Aircraft propulsion
- Thermodynamics
- Piston engines
- Intake and compression processes
- Ideal thermodynamic cycles
- Technical calculations
- Python-based numerical calculations
- Handwritten engineering work

---

## Aircraft Flight Data Analyzer

A Python-based aerospace engineering project focused on analyzing a complete aircraft flight profile using data processing, atmospheric calculations, flight mechanics, visualization, and automated testing.

The application processes a synthetic flight dataset representing:

**GROUND → CLIMB → CRUISE → DESCENT → GROUND**

### Topics Covered

- Aerospace engineering
- Flight data analysis
- Atmospheric calculations
- Air density
- Speed of sound
- Mach number
- Dynamic pressure
- Rate of climb and descent
- Automatic flight phase detection
- Data validation
- Data visualization
- Automated testing with pytest
- Modular Python project structure

### Technologies

- Python
- pandas
- NumPy
- Matplotlib
- pytest

[View Aircraft Flight Data Analyzer repository](https://github.com/MateiRinciog/aircraft-flight-data-analyzer)

---

## ADS-B Air Traffic Analyzer

A Python-based air traffic analysis project that collects live ADS-B aircraft data from the OpenSky Network API, cleans and validates the data, reconstructs short aircraft trajectories, and calculates flight and movement statistics.

### Topics Covered

- ADS-B surveillance data
- REST API integration
- JSON processing
- Real-time aircraft state vectors
- Data cleaning and validation
- Aircraft flight-state classification
- Multi-snapshot data collection
- Aircraft trajectory reconstruction
- Haversine distance calculation
- Ground velocity estimation
- Vertical rate estimation
- pandas `groupby`, `shift`, and `agg`
- Data visualization
- Automated testing with pytest
- Modular Python project structure

### Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Requests
- pytest
- OpenSky Network API

[View ADS-B Air Traffic Analyzer repository](https://github.com/MateiRinciog/adsb-air-traffic-analyzer)

---

## Air Traffic Conflict Detector

A Python-based air traffic conflict detection project that uses live ADS-B aircraft data from the OpenSky Network API to identify potential losses of separation between aircraft.

The system converts geographic positions into a local Cartesian reference frame, calculates relative motion, predicts the Closest Point of Approach (CPA), and evaluates horizontal and vertical separation within a defined look-ahead interval.

### Topics Covered

- Live ADS-B aircraft data
- OpenSky Network REST API
- Geographic bounding-box filtering
- Data cleaning and validation
- Python dataclasses for aircraft states
- Equirectangular geographic projection
- Aircraft velocity decomposition
- Relative position and relative velocity
- CPA — Closest Point of Approach
- TCPA — Time to Closest Point of Approach
- Horizontal separation monitoring
- Vertical separation prediction
- Pairwise aircraft conflict detection
- Aircraft trajectory prediction
- Air traffic visualization
- Conflict trajectory visualization
- Altitude prediction
- NumPy vector operations
- Automated testing with pytest
- Modular Python project structure

### Technologies

- Python
- NumPy
- pandas
- Matplotlib
- Requests
- Pytest
- OpenSky Network API

[View Air Traffic Conflict Detector repository](https://github.com/MateiRinciog/air-traffic-conflict-detector)

---

## Turbofan Performance Surrogate Model

A Machine Learning mini-project for predicting turbofan TSFC using Linear Regression and Random Forest Regression.

### Topics Covered

- Regression
- Feature scaling
- Random Forest
- Feature importance
- Cross-validation
- Hyperparameter tuning
- MAE and R² evaluation

[View Turbofan Performance Surrogate Model repository](https://github.com/MateiRinciog/turbofan-performance-surrogate-model)

---

## Radar Aircraft Tracker

A Python-based 2D aircraft radar tracking project that simulates aircraft motion, generates noisy radar measurements, and estimates aircraft position and velocity using a Kalman Filter implemented from scratch.

The system applies a constant-velocity motion model, Gaussian measurement noise, and Kalman prediction and update equations. Tracking performance is evaluated by comparing the true aircraft trajectory, radar measurements, and Kalman estimates using position errors and RMSE.

### Topics Covered

- 2D aircraft motion simulation
- Constant-velocity kinematic model
- Gaussian radar measurement noise
- State-space representation
- Linear Kalman Filter
- State transition and measurement matrices
- Process and measurement noise covariance
- Kalman prediction and update equations
- Kalman Gain
- Aircraft position and velocity estimation
- Object-Oriented Programming (OOP)
- NumPy matrix operations
- Tracking error analysis and RMSE
- Aircraft trajectory visualization
- Automated testing with pytest

### Technologies

- Python
- NumPy
- Matplotlib
- Pytest

[View Radar Aircraft Tracker repository](https://github.com/MateiRinciog/radar-aircraft-tracker)

---

### Flight Analyzer

A Flask web application for aircraft flight data analysis, developed as an extended version of an earlier Python-based Aircraft Flight Data Analyzer.

The application processes flight measurements, calculates relevant atmospheric and flight parameters, classifies flight phases, generates graphical results, and stores previous analyses in a local database.

Main features include:
- Air density, speed of sound, Mach number and dynamic pressure calculations
- Rate of climb calculation
- Flight phase classification: PARKED, GROUND, CLIMB, CRUISE and DESCENT
- Flight statistics and graphical visualization
- SQLite analysis history
- Automated testing with pytest — 30 tests passed

**Technologies:** Python, Flask, SQLAlchemy, SQLite, NumPy, Matplotlib, HTML, CSS, Bootstrap, pytest

[View Flight Analyzer Repository](https://github.com/MateiRinciog/aircraft-flight-analysis-app)
