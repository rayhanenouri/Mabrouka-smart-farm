# Mabrouka's Smart Farm (WiEmpower 2.0 hackathon)

Smart irrigation prototype for small-scale farmers, built in two days at the WiEmpower 2.0
hackathon (1-2 November 2025, SUP'COM, Technopole El Ghazela; organised by IEEE WIE Affinity
Group Sup'Com).

**Team:** FaraTech, Rayhane Nouri, Maram Hammami, Asma Hmaied, Rayen Romdhane, Ouday Bouazzi

## Problem

Farmers like Mabrouka water by habit. The prototype combines a simulated soil-moisture sensor,
weather forecasts and a simple model to decide when the crops (tomatoes, onions, mint) need
water, and switches a pump automatically.

## What is in this repository

| Folder | Mission | Content |
|---|---|---|
| `Mission 1/` | Soil moisture monitoring | `soildryness.py`: estimates how fast the soil dries from current weather (OpenWeatherMap API) |
| `Mission 2/`, `backend/` | Smart pump control | Flask API (`/api/sensor_in`, `/api/pump_command`, `/api/status`) with the pump decision logic; `test_sequence.py` simulates sensor readings |
| `Mission 4/` | Watering plan and model | `app4.py`: tonight's or tomorrow's watering plan from the forecast and crop water needs; `clean_data.py` and `train_model.py`: a logistic regression irrigation classifier |

Mission 3 (the remote dashboard) was demonstrated at the event and is not in this repository.

## Run

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export OPENWEATHER_API_KEY=...          # free key from openweathermap.org

python backend/app.py                    # pump control API on port 5000
python "Mission 2/test_sequence.py"      # send simulated sensor readings to it
python "Mission 4/app4.py"               # watering plan from the forecast
python "Mission 4/clean_data.py" && python "Mission 4/train_model.py"
```

## The irrigation model, honestly

- **Data:** one year of hourly weather (2024) exported from meteoblue. The export covers Basel,
  Switzerland, and was used as sample data during the hackathon; `backend/data/nasa-zaghouan.csv`
  (NASA POWER, Zaghouan) is included for a local version.
- **Label:** `water_needed` is a rule, not an observation: temperature above 25 °C, humidity below
  60 % and no rain. The model's inputs are those same three variables.
- **Result:** 98.9% accuracy on a 20% hold-out (F1 0.91 on the "water" class), against 94.0% on the same hold-out for
  always predicting "no water". The model learns to reproduce the rule; it is a placeholder for
  real labels from soil-moisture measurements.

## Fixed after the event

- The column mapping in `clean_data.py` read wind speed as humidity; corrected and model retrained.
- The OpenWeatherMap key was hard-coded; it is now read from the environment.
- `requirements.txt` was malformed and missing the ML dependencies.
