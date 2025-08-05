# Brent Oil Market Events Analysis

## Project Overview

This project analyzes how major geopolitical events, OPEC decisions, and economic shocks affect Brent oil prices. The goal is to extract statistically significant insights that are valuable for oil market business decisions.

## Objectives

1. **Establish data analysis workflow**
2. **Comprehend model and data structure**
3. **Generate statistically valid business insights**

### Analysis Foundation

- **Data Analysis Workflow:**
  - Defined systematic steps for analyzing Brent oil price data
  - Compiled comprehensive dataset of major oil market events with dates and descriptions
  - Identified analysis assumptions and limitations, emphasizing correlation vs. causation
  - Determined communication channels and formats for stakeholder reporting

- **Model and Data Understanding:**
  - Reviewed relevant literature to understand project concepts and methodologies
  - Analyzed Brent oil price time series characteristics, including trends and stationarity
  - Explained change point models for detecting structural breaks in price patterns and their expected outputs

### Change Point Analysis and Insights

#### Primary Analysis

- **Change Point Model Implementation:** 
  - Applied Bayesian Change Point detection using PyMC3 to identify significant structural breaks in Brent oil prices
  
- **Change Point Identification:**
  - Interpreted model results to determine probable dates of significant price behavior changes

- **Causal Association:**
  - Correlated detected change points with researched events to develop hypotheses about price shift triggers

- **Impact Quantification:**
  - Measured quantitative effects of events linked to change points (e.g., average daily price movements)

#### Future Enhancements

- **Advanced Analysis:**
  - Integrate additional data sources (GDP, inflation rates)
  - Implement sophisticated models like VAR or Markov-Switching for dynamic relationship analysis

### Interactive Dashboard Development

**Planned Implementation:**

- **Dashboard Application:**
  - Develop Flask backend to serve analysis results
  - Create React frontend with interactive visualizations and user-friendly interfaces

**Technical Architecture:**
- **Backend (Flask):**
  - Build APIs for data access and potential real-time updates
  
- **Frontend (React):**
  - Design interactive features for exploring event-price correlations with filtering and date range selection capabilities
