# UT-PE-005 - False Fall edge at Startup

| Field | Value |
|---|---|
| Test level | Unit / FAT |
| Component under test | AOI_PhotoeyeMonitoring, Rev [0.1] |
| Requirement refs | FDS-001 $6.1 |
| Objective | Check if the Fall edge will be activated if the PLC is initialized with product not present at sensor |

## Configuration under test
| Parameter | Value |
|---|---|
| CFG_Debounce_ms | 100 |
| CFG_StuckTime_ms | 2000 |

## Preconditions
- [X] Controler in Run mode, no active faults
- [X] Harness routine R00_Photoeye loaded, counters cleared
- [X] The Begin_Test[0] and input from sensor are active in Run Mode

## Procedure
| Step | Action | Expected result |
|---|---|---|
| 1 | Put PLC in Program Mode | All data stays the same |
| 2 | Toggle the Begin_Test[0] and input from sensor | All data stays the same |
| 3 | Put PLC in Run Mode | The Num_Flicks2 should not count any activation from Fall edge  |

---
## Run 1
| Field | Value |
|---|---|
| Date / Tester | 22/12/26 / Murilo Oliveira |
| Logix Designer / Emulate version | v32 / v32 |
| Git commit SHA | d1e1535f4ca7d4ebb83e9412245052c56342b614 |
| AOI revision | v0.1 |

| Step | Actual result | Pass/Fail |
|---|---|---|
| 1 | The Fall bit wasn't activated when putting PLC in Run | PASS |

**Overall result:** PASS

**Evidence:**
- UT-PE-006_R1/Test_Logic_and_Result.png

**Defect ref:** 

**Notes:** 

