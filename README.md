# OGD Zürich Gastro Survival Prediction

Prediction-Projekt zur Frage, ob bestehende Gastwirtschaftsbetriebe in Zürich im Folgejahr noch bestehen.

## Ziel

Aus historischen OGD-Daten werden Merkmale erstellt, um den Fortbestand von Gastwirtschaftsbetrieben vorherzusagen.

## Projektstruktur

- `data/raw`: Originaldaten
- `data/processed`: Modellfähige Daten
- `notebooks`: Exploration und Prototyping
- `src/ogd_gastro`: Wiederverwendbarer Python-Code
- `models`: trainierte Modelle
- `reports/figures`: Visualisierungen

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt