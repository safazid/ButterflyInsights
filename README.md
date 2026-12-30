
# ButterflyInsights 🦋

## Project Overview
ButterflyInsights is an ecological data analysis and simulation project focusing on butterfly observations in the Haifa District, Israel, between 2015 and 2025.

The project investigates relationships between environmental factors and butterfly observation patterns using statistical analysis, machine learning, and environmental scenario simulations.

## Team Members
- Safa Zidan
- Aya Hoshan

## Data Sources
- **GBIF:** Butterfly observation records.
- **ESA WorldCover:** Land cover and urbanization data.
- **OpenTopography:** Elevation data.
- **Open-Meteo:** Temperature and precipitation data.

## Methods
- Principal Component Analysis (PCA)
- Negative Binomial Regression
- Random Forest Regression
- Environmental Scenario Simulation
- Interactive Gradio Interface

## Simulation Scenarios
1. **Baseline:** Original environmental conditions.
2. **Pressure:** Temperature increase of 1°C and urbanization increase of 10 percentage points.
3. **Restoration:** Urbanization decrease of 10 percentage points.

## Main Results
- The first two PCA components explained **70.31%** of environmental variance.
- The Pressure scenario produced a **16.82% decrease** in predicted observation records.
- The Restoration scenario produced a **0.23% increase** in predicted observation records.

These results represent model-based scenario responses, not verified changes in actual butterfly populations.

## Google Colab Notebook
[Open ButterflyInsights in Google Colab](https://colab.research.google.com/drive/1nLQtGNCxkcUfQVK4vZZ2JbOfI3YP2Oib?usp=sharing)

## Repository Contents
- `HW2_ButterflyInsights.docx` – Project report.
- `Haifa_Butterflies_Safa_Aya.ipynb` – Python analysis and simulation notebook.
- Environmental datasets and supporting files.

## Course
Ecological Models Laboratory – Homework 2
