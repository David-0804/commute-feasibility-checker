# 🚦 Commute Checker

A simple Python script that determines whether commuting is possible based on distance, weather conditions, and available transport options.

## 📋 Description

This script uses conditional logic to evaluate different commuting scenarios. Given a distance and a set of transport-related variables, it prints `True` if commuting is feasible or `False` if it is not.

## 🚀 How to Run

Make sure you have Python installed, then run:

```bash
python commute_checker.py
```

## ⚙️ Variables

You can modify the following variables at the top of the script to test different scenarios:

| Variable | Type | Description |
|---|---|---|
| `distance_mi` | `float` | Distance to travel in miles |
| `is_raining` | `bool` | Whether it is currently raining |
| `has_bike` | `bool` | Whether the user has a bicycle |
| `has_car` | `bool` | Whether the user has a car |
| `has_ride_share_app` | `bool` | Whether the user has a ride-share app |

## 🔍 Logic

The script evaluates commuting feasibility based on the following rules:

- **No distance (`0` or falsy)** → `False`
- **Distance ≤ 1 mile** → `True` only if it is **not raining**
- **Distance > 1 mile and ≤ 6 miles** → `True` only if the user **has a bike** and it is **not raining**
- **Distance > 6 miles** → `True` if the user **has a car** or **has a ride-share app**

## 🧪 Example

```python
distance_mi = 5
is_raining = False
has_bike = True
has_car = False
has_ride_share_app = True
```

**Output:**
```
True
```

## 📚 Concepts Used

- Variables and data types (numbers, booleans)
- Conditional statements (`if`, `elif`, `else`)
- Logical operators (`and`, `or`, `not`)

## 📁 File Structure

```
commute_checker.py   # Main script
README.md            # Project documentation
```