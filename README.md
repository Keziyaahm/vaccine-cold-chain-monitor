
# Guardians of the Cold Chain – Vaccine Refrigerator Monitoring System

## Project Overview

A Python-based vaccine cold chain monitoring system that monitors refrigerator temperatures and generates alerts when temperatures become unsafe.

## Features

- Monitors vaccine refrigerator temperature readings.
- Safe temperature range: 2°C to 8°C.
- Generates a WARNING alert when temperature stays outside the safe range for 30 minutes.
- Generates an immediate CRITICAL alert when temperature falls below 0°C.
- Detects sensor disconnection.
- Prevents duplicate alerts.
- Rejects old temperature readings.

## Project Structure

- `monitor.py` – Main monitoring logic.
- `demo.py` – Demonstration of the monitoring system.
- `test_monitor.py` – Automated test cases.
- `PRD.md` – Product Requirements Document.
- `SPEC.md` – System specifications.
- `AGENTS.md` – Project instructions.
- `activity_diagram.puml` – Activity diagram.
- `class_diagram.puml` – Class diagram.
- `sequence_diagram.puml` – Sequence diagram.
- `use_case.puml` – Use case diagram.

## Technologies Used

- Python
- Pytest
- PlantUML
- Git and GitHub

## Run the Project

```bash
python demo.py
```

## Run Tests

```bash
python -m pytest -q
```

## Test Results

All 10 automated tests passed successfully.

## Project Status

Completed classroom prototype.
