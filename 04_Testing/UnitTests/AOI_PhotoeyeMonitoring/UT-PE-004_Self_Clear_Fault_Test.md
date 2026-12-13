# UT-PE-004 - Self Clear Fault Test

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.1] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the fault will deactivate after sensor input is desenergized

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
| 1 | Toggle bit Begin_Test to 0 | After the input sensor goes to 0 the fault bit will deactivate |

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
| 1 | The fault bit deactivated after input returned to 0 | PASS |

**Overall result:** PASS

**Evidence:**
- UT-PE-004_R1/Trend_Self_Clear_Fault_Test.png
- UT-PE-004_R1/Test_Logic.png