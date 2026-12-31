
# Product Requirements Document (PRD)

## Project Name
Guardians of the Cold Chain

## Problem
Vaccine refrigerators may experience power failures, temperature changes or sensor failures. These problems can go unnoticed and damage vaccines.

## Users
- Health workers at village health centres
- District cold chain officers

## Goal
Build a monitoring system that detects refrigerator temperature problems and alerts the responsible person.

## Features
1. Receive refrigerator temperature readings.
2. Identify safe and unsafe temperatures.
3. Send WARNING alerts after 30 minutes outside the safe range.
4. Send CRITICAL alerts immediately below 0°C.
5. Send SENSOR LOST alerts after 30 minutes without readings.
6. Prevent duplicate alerts.
7. Allow new alerts after a safe reading.

## Out of Scope
- Vaccine ordering
- Patient records
- Repair booking

## Success Criteria
All acceptance tests pass, including temperature boundaries and alert timing.

## Important Decisions
1. Exactly 30 minutes outside the safe range triggers WARNING.
2. A safe reading resets the unsafe timer.
3. A WARNING is not sent after a CRITICAL alert for the same problem.
