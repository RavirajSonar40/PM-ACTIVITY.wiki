# Automatic Gate Barrier Control System — QA Protocol Wiki

Welcome to the wiki for **[Automatic Gate Barrier Control System](https://github.com/RavirajSonar40/PM-ACTIVITY)** — the Activity 2 submission for *Project Management (2307476T)*, MIT AOE.

**Author:** Raviraj Sonar · PRN 202301070167 · Batch B4 · Division C

## What this project is

An Arduino UNO boom-barrier controller: PIR motion sensor detects a vehicle, an HC-SR04 ultrasonic sensor measures the clear distance under the boom arm, and an SG90 servo raises/lowers the barrier. A 16x2 I2C LCD shows live state; green/red LEDs indicate lane status.

## Repository map

| Artifact | Location |
|---|---|
| Production firmware | `gate_barrier_system.ino` |
| Hardware pinout & architecture | `README.md` |
| QA issue template | `.github/ISSUE_TEMPLATE/QA_issue_template.md` |
| Bench-test evidence | `testing/QA_test_log.md` |
| Issue bodies (offline copies) | `evidence/issue-1.md` … `evidence/issue-5.md` |
| Screenshot capture guide | `evidence/evidence-screenshots-guide.md` |

## QA Protocol

All defects follow a structured GitHub-based QA workflow defined in [[QA-Protocol]]. Issue index: [[Issue-Index]].

## Milestones

| Phase | Deliverable | Status |
|---|---|---|
| M1 Requirements & pin mapping | Pinout tables | ✅ |
| M2 Baseline prototype | `65de664` happy-path firmware | ✅ |
| M3 QA review & issue logging | Issues #1–#5 | ✅ |
| M4 5-Why root cause analysis | Issue bodies | ✅ |
| M5 Defect resolution | 5 fix-branch merges (`43b846c`…`4578a9c`) | ✅ |
| M6 Documentation & reporting | README, wiki, Activity report | ✅ |
