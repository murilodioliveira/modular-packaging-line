# UT-PE-003 - Stuck Fault Test

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.1] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the fault will activate after sensor input is energized for t>=CFG_StuckTime_ms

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
| 1 | Toggle bit Begin_Test to 1 | After the timer of Stuck product finishes the fault bit will activate |

---
## Run 1
| Field | Value |
|---|---|
| Date / Tester | 12/12/26 / Murilo Oliveira |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | 4ff1c9cf0b453253f255fed838474c3573ba387d |
| AOI revision | v0.1 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | After the 2 seconds (CFG_StuckTime_ms) the Fail status energized | PASS |

**Overall result:** PASS

**Evidence:**
- UT-PE-003_R1/Trend_Fault_Test.png
- UT-PE-003_R1/Test_Logic.png