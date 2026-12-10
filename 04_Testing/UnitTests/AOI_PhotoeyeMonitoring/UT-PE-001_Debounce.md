# UT-PE-001 - Debounce Test

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.0] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the debounce filter works |

## Configuration under test
| Parameter | Value |
|---|---|
| CFG_Debounce_ms | 100 |
| CFG_StuckTime_ms | 2000 |

## Preconditions
- [X] Controler in Run mode, no active faults
- [X] Harness routine R00_Photoeye loaded, counters cleared

## Procedure
| Step | Action | Expected result |
|---|---|---|
| 1 | Toggle bit Begin_Test to 1 | Rise status will activate after 100 ms |

---
## Run [N]
| Field | Value |
|---|---|
| Date / Tester |  |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | 4ff1c9cf0b453253f255fed838474c3573ba387d |
| AOI revision | v0.0 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | Input signal debounced and Rise only activated after 100 ms | PASS |

**Overall result:** PASS

**Evidence:**
- UT-PE-001_R1/Trend_Debounce.png
- UT-PE-001_R1/Test_Logic.png