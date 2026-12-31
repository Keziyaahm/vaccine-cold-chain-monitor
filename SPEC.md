
# System Specification

## Project
Vaccine Refrigerator Monitoring System

## Temperature Rules

1. Safe temperature: 2.0°C to 8.0°C inclusive.
2. WARNING: Temperature outside the safe range continuously for 30 minutes.
3. CRITICAL: Temperature below 0°C immediately.
4. SENSOR LOST: No temperature reading for 30 minutes.
5. Each problem sends an alert only once.
6. A safe reading resets the unsafe period and allows future alerts.
7. A CRITICAL alert replaces the WARNING for the same ongoing problem.
8. Old temperature readings must be rejected.

## Technology
- Python
- Pytest
- GitHub

## Constraints
- No real patient data.
- No unnecessary libraries.
- Follow the acceptance tests.
