# UT-PE-002 - Debounce at Fall Test

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.0] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the debounce for fal edge filter works |

## Configuration under test
| Parameter | Value |
|---|---|
| CFG_Debounce_ms | 100 |
| CFG_StuckTime_ms | 10000 |

## Preconditions
- [X] Controler in Run mode, no active faults
- [X] Harness routine R00_Photoeye loaded, counters cleared

## Procedure
| Step | Action | Expected result |
|---|---|---|
| 1 | Toggle bit Begin_Test to 1 | Fall and ~~Blocked~~ Present status will de-activate after 100 ms |

---
## Run 1
| Field | Value |
|---|---|
| Date / Tester | 10/12/26 / Murilo Oliveira |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | 4ff1c9cf0b453253f255fed838474c3573ba387d |
| AOI revision | v0.0 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | Blocked deactivated while in debounced state and Fall status deactivated after 100 ms | FAIL |

**Overall result:** FAIL

**Evidence:**
- UT-PE-002_R1/Trend_Debounce_Fall.png
- UT-PE-002_R1/Test_Logic.png

**Defect ref:** DEF-001

**Notes:** The Blocked status deactivated while in the debounce state of input. Make changes in the AOI logic. Also change the tag STS_Blocked to STS_Present, to better represent that a product is present in the sensor.

## Run 2
| Field | Value |
|---|---|
| Date / Tester | 11/12/2026 / Murilo Oliveira |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | c8e3ca2e638cb771b19ab27a04313688b8809f91 |
| AOI revision | v0.1 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | The Present bit only deactivated after the stabilization | PASS |

**Overall result:** PASS

**Evidence:**
- UT-PE-002_R2/Trend_Debounce_Fall.png

**Notes:** The Fall and Rise bits were changed to only generate a pulse signal (ONS).