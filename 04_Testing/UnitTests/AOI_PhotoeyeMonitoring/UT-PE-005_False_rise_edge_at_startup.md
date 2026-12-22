# UT-PE-005 - False Rise edge at Startup

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.1] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the Rise edge will be activated if the PLC is initialized with product present at sensor |

## Configuration under test
| Parameter | Value |
|---|---|
| CFG_Debounce_ms | 100 |
| CFG_StuckTime_ms | 2000 |

## Preconditions
- [X] Controler in Program mode, no active faults
- [X] Harness routine R00_Photoeye loaded, counters cleared
- [X] The Begin_Test[0] and input from sensor are active

## Procedure
| Step | Action | Expected result |
|---|---|---|
| 1 | Put PLC in Run | The counter Num_Flicks should not count any activation from Rise edge |

---
## Run 1
| Field | Value |
|---|---|
| Date / Tester | 12/12/26 / Murilo Oliveira |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | d1e1535f4ca7d4ebb83e9412245052c56342b614 |
| AOI revision | v0.1 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | The Rise bit was activated when putting PLC in Run | FAIL |

**Overall result:** FAIL

**Evidence:**
- UT-PE-005_R1/Test_Logic_and_Result.png

**Defect ref:** DEF-002

**Notes:** After consideration, the false rise edge at the machine startup is irrelevant due to low propability and impact of this error.

