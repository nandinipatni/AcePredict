# AcePredict — ATP Tennis Match Prediction & Analytics

**An end-to-end machine learning engineering project exploring ATP tennis match prediction through historical match data, player performance analytics, Elo ratings and feature engineering.**

[GitHub Repository](https://github.com/nandinipatni/AcePredict)

---

## Overview

AcePredict is a tennis analytics and match prediction platform designed to estimate ATP match outcomes using historical match data and tennis-specific performance indicators.

The project combines machine learning experimentation with software engineering concepts, including data processing, feature engineering, model development, backend API design and interactive analytics.

Rather than relying exclusively on player rankings, AcePredict explores multiple dimensions of player performance:

- ATP rankings and ranking points
- Overall and surface-specific Elo ratings
- Recent match form
- Surface-specific performance
- Historical head-to-head records
- Tournament performance
- Player activity and match frequency

The broader objective is to develop a reproducible prediction pipeline that transforms historical tennis data into structured features, model predictions and interpretable player analytics.

## Why AcePredict?

Tennis matches are influenced by more than a player's ranking. Surface conditions, recent performance, historical matchups and tournament context can all contribute to the outcome.

AcePredict explores how these variables can be transformed into meaningful predictive features.

The project also serves as an opportunity to explore the engineering lifecycle of an ML-powered application:

1. Historical data acquisition and processing.
2. Relational data modelling and storage.
3. Domain-specific feature engineering.
4. Elo rating calculation.
5. Machine learning model development.
6. Backend prediction services.
7. Interactive analytics and visualisation.

## System Architecture

The intended system separates data preparation, feature engineering, prediction and application delivery.

```text
       Jeff Sackmann ATP Dataset
                  |
                  v
          Data Ingestion
                  |
                  v
       Data Cleaning & Processing
                  |
                  v
             PostgreSQL
                  |
                  v
        Feature Engineering
                  |
          +-------+-------+
          |               |
          v               v
      Elo Ratings    Match Features
          |               |
          +-------+-------+
                  |
                  v
             XGBoost
                  |
                  v
          FastAPI Services
                  |
                  v
        Frontend / Analytics
```

*This represents the target architecture; individual components are being developed and integrated incrementally.*

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python, JavaScript |
| Data Processing | Pandas, NumPy |
| Machine Learning | XGBoost, Scikit-learn |
| Backend | FastAPI |
| Frontend | Next.js, React |
| Database | PostgreSQL |
| Version Control | Git, GitHub |

## Feature Engineering

AcePredict explores tennis-specific features across several categories.

### 1. Ranking Features

- Player ATP ranking
- Opponent ATP ranking
- Ranking difference
- Ranking points

### 2. Elo Rating Features

- Overall player Elo
- Surface-specific Elo
- Elo difference between opponents

### 3. Recent Form

- Wins in the last five matches
- Wins in the last ten matches
- Recent win rate
- Performance trends

### 4. Surface Performance

- Hard-court win rate
- Clay-court win rate
- Grass-court win rate
- Surface-specific experience

### 5. Head-to-Head Statistics

- Historical wins and losses
- Head-to-head win rate
- Previous matchup information

### 6. Tournament Performance

- Tournament-specific win rate
- Historical tournament results
- Tournament context

### 7. Player Activity

- Days since the previous match
- Matches played in the previous 14 days
- Matches played in the previous 30 days

Feature availability and historical calculations are being refined as the data pipeline develops.

## Dataset

**Primary source:** [Jeff Sackmann — Tennis ATP Data](https://github.com/JeffSackmann/tennis_atp)

The dataset provides historical ATP match information, including:

- Match results
- Tournament metadata
- Court surfaces
- Player identifiers
- Rankings and ranking points
- Available match statistics

The dataset serves as the foundation for data processing, feature generation and model experimentation.

## Repository Structure

```text
AcePredict/
│
├── assets/
│   └── branding/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── features/
│
├── docs/
│   ├── architecture.md
│   ├── database_design.md
│   ├── data_pipeline.md
│   ├── feature_store.md
│   ├── engineering_decisions.md
│   └── ...
│
├── frontend/
├── frontend_old/
├── generated_frontend/
│
├── models/
├── notebooks/
├── src/
│
├── README.md
└── LICENSE
```

The repository contains earlier frontend iterations alongside the current frontend structure. These directories are retained during the ongoing migration and consolidation process.

## Current Development Status

AcePredict is under active development. The repository contains an initial V1 prediction-engine implementation and subsequent work on player analytics, head-to-head functionality and frontend integration.

| Component | Status |
|---|---|
| Project vision and technical specifications | Documented |
| Architecture and engineering decisions | Documented |
| V1 prediction engine | Initial implementation |
| Player profile functionality | API development present |
| Head-to-head analysis | Engine and API development present |
| Frontend | Initial implementation and migration |
| Data ingestion pipeline | Further development required |
| Feature engineering pipeline | Further development required |
| Elo calculation pipeline | Further integration required |
| Model evaluation and validation | Ongoing |
| End-to-end application integration | In progress |

The status above distinguishes existing repository components from the broader target architecture. It does not imply that the complete application is deployed or production-ready.

## Engineering Roadmap

### Phase 1 — Data Engineering
- Build a reproducible ATP dataset ingestion pipeline.
- Validate and clean historical match records.
- Establish consistent player and tournament identifiers.
- Design relational database schemas.

### Phase 2 — Feature Engineering
- Implement historical Elo calculations.
- Develop surface-specific performance features.
- Build recent-form and head-to-head calculations.
- Prevent temporal data leakage during feature generation.

### Phase 3 — Machine Learning
- Establish baseline prediction models.
- Train and evaluate XGBoost models.
- Compare feature sets and model configurations.
- Evaluate using chronological train, validation and test splits.
- Examine precision, recall, F1-score and ROC-AUC.

### Phase 4 — Backend Engineering
- Develop FastAPI prediction endpoints.
- Integrate model inference with structured player data.
- Implement input validation and error handling.
- Add automated API and integration tests.

### Phase 5 — Frontend & Analytics
- Complete the React/Next.js application.
- Develop player profiles and matchup comparisons.
- Visualise performance trends and prediction outputs.
- Integrate frontend components with backend APIs.

### Phase 6 — Reliability & Deployment
- Add reproducible development and deployment workflows.
- Introduce CI checks and automated testing.
- Document environment configuration.
- Evaluate deployment and monitoring options.

## Design Principles

The project is being developed around several engineering principles:

- **Reproducibility:** Keep data processing and model experiments repeatable.
- **Temporal correctness:** Avoid using information that would not have been available before a historical match.
- **Modularity:** Separate ingestion, feature engineering, model logic and API services.
- **Maintainability:** Keep project documentation and engineering decisions alongside the implementation.
- **Evaluation discipline:** Assess models using chronological validation rather than relying solely on random data splits.

## Learning Objectives

Through AcePredict, I am exploring practical applications of:

- Machine learning engineering
- Data engineering and pipeline design
- Relational database modelling
- Feature engineering
- Model evaluation
- Backend API development
- Full-stack application development
- Software architecture and engineering workflows

## Contributing

AcePredict is currently maintained as an individual engineering project. The repository is structured to support incremental development, documentation and future improvements.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**AcePredict** — Exploring the intersection of tennis analytics, machine learning and software engineering.
