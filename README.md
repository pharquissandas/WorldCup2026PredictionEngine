# ⚽ FIFA World Cup 2026 Prediction Engine

An interactive machine-learning inspired football analytics dashboard for predicting FIFA World Cup 2026 matches using statistical modelling, Elo ratings and Monte Carlo simulation.

Built entirely using **HTML**, **CSS**, and **JavaScript**, the application provides an interactive dashboard capable of analysing individual matches, tournament outcomes and player performance.

---

## Features

### Match Predictor

Predict any World Cup fixture using:

- Dixon-Coles Bivariate Poisson model
- Elo-adjusted expected goals (xG)
- Scoreline probability matrix
- Win / Draw / Loss probabilities
- Most likely score predictions

---

### Tournament Simulator

Simulates the entire 48-team FIFA World Cup.

Features include:

- 10,000+ Monte Carlo simulations
- Championship probabilities
- Round-by-round progression
- Stage survival rates
- Interactive tournament statistics

---

### Group Stage Dashboard

Displays:

- Official 2026 World Cup groups
- Team Elo ratings
- Qualification overview

---

### Player Form Analysis

Ranks players using:

- Rolling form index
- Expected Goals (xG/90)
- Goals
- Assists
- Team impact score

---

### Elo Rating Explorer

Includes:

- All World Cup teams
- Current Elo ratings
- Rating distribution graphs
- Elo update equations

---

### Mathematical Methodology

Documents the statistical models used throughout the application, including:

- Dixon-Coles Bivariate Poisson Model
- Poisson Goal Distribution
- Elo Rating System
- Monte Carlo Tournament Simulation
- Expected Goals (xG)
- Exponentially Weighted Moving Average (EWMA)

---

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6)
- Chart.js

No backend or framework is required.

---

## Mathematical Models

The prediction engine combines several statistical techniques.

### Dixon-Coles Model

Used for football score prediction with low-score correlation correction.

### Poisson Distribution

Models expected goals for each team.

### Elo Ratings

International team strength estimation.

### Monte Carlo Simulation

Used to simulate thousands of complete tournaments.

### Expected Goals (xG)

Models attacking strength.

### Player Form Index

Uses exponentially weighted moving averages to capture recent performance.

---

## Project Structure

```
WorldCup2026PredictionEngine/
│
├── index.html
├── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/WorldCup2026PredictionEngine.git
```

Open the folder

```bash
cd WorldCup2026PredictionEngine
```

Simply open

```
index.html
```

inside your browser.

No installation is required.

---

## Future Improvements

- Live API integration
- Real FIFA rankings
- Historical match database
- Team comparison mode
- Mobile optimisation
- Backend prediction service
- Player injury modelling
- Real-time tournament updates

---

## Educational Purpose

This project demonstrates concepts in:

- Probability Theory
- Machine Learning
- Predictive Analytics
- Statistical Modelling
- Football Analytics
- Monte Carlo Methods
- Data Visualisation

---

## License

MIT License