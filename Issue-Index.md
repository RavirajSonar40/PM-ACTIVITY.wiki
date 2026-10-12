# Issue Index

All 5 QA issues logged during Activity 2, with final status and fix commit.

| Issue | Title | Severity | Type | Status | Fix Commit | Branch |
|---|---|---|---|---|---|---|
| [#1](https://github.com/RavirajSonar40/PM-ACTIVITY/issues/1) | Blocking `delay(200)` in the main loop stalls LCD and servo | High | bug | ✅ Closed | `43b846c` | `fix/issue-1-delay-to-millis` |
| [#2](https://github.com/RavirajSonar40/PM-ACTIVITY/issues/2) | Barrier/LED stutter at distance threshold due to missing hysteresis | High | bug | ✅ Closed | `e4cb6d2` | `fix/issue-2-hysteresis` |
| [#3](https://github.com/RavirajSonar40/PM-ACTIVITY/issues/3) | PIR false triggers from stray thermal pulses (no debounce) | Medium | bug | ✅ Closed | `ef917c4` | `fix/issue-3-pir-debounce` |
| [#4](https://github.com/RavirajSonar40/PM-ACTIVITY/issues/4) | Ultrasonic echo timeout freezes the state machine | High | bug | ✅ Closed | `109c782` | `fix/issue-4-echo-timeout` |
| [#5](https://github.com/RavirajSonar40/PM-ACTIVITY/issues/5) | LCD backlight stays on permanently, wasting power | Low | enhancement | ✅ Closed | `061affc` | `fix/issue-5-lcd-power-save` |

Bench-test evidence for each row: [[QA-Test-Log]] (also in-repo at `testing/QA_test_log.md`).
