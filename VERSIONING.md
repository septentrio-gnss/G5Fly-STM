# Hardware versioning

This file lists every hardware version of the G5Fly STM board.
A released version never changes: any hardware change requires a new version (see [GUIDELINES.md](GUIDELINES.md)).

| Version | Directory | Git tag | Status | Date |
|---|---|---|---|---|
| v1 | [`hardware/versions/v1`](hardware/versions/v1) | `v1.0` | Validated | 2026-09 |

Status values: 
- `Prototype` (validation in progress)
- `Validated` (tested and working)
- `Released` (published for production)
- `Obsolete` (replaced)

---

## v1 (current)

**Status:** Validated

### Main features
- 30.5 x 30.5 mm FPV mounting pattern, with a removable V-cut extension (30.5 x 40 mm)
- Septentrio mosaic-G5 GNSS receiver, dual MMCX antenna connectors (MAIN / AUX)
- STM32G473RCT6 running AP_Periph (DroneCAN), TJA1462 CAN transceiver
- LIS2MDL magnetometer
- USB-C (USB 2.0 and power)
- JST-GH connectors: CAN (x2), GNSS UART, MCU I2C
- Antenna supply selected with JP1 (3.3 V or 5 V)
- DF40 connector for the NXP MR-MCXN-T1 hub

### Manufacturing
- JLCPCB, September 2026: 5 bare PCBs and 2 assembled boards
- 6-layer FR-4 TG135, 1.6 mm, OSP finish, 1 oz outer / 0.5 oz inner copper, epoxy filled & capped vias, black solder mask
- V-cut requested with the remark `PCB Requirement: User.1 layer should be used as the V-cut guide layer.`
- mosaic-G5 (`U1`) consigned to JLCPCB
- Full order parameters and procedure: [PRODUCTION.md](PRODUCTION.md)

### Changes after manufacturing (no electrical change)
- Silkscreen: ST logo on both sides, I2C labels updated (November–December 2026).
- Production files regenerated from the KiCad project (December 2026). The LCSC part numbers chosen during the order were copied into the `LCSC Part` field of the schematic, the test points were excluded from the BOM, and the V-cut line was restored on `User.1`. Copper, drill, mask, paste, outline and placement are identical to the September 2026 order.

### Assembly notes
- R30 and R31 (0 Ω, marked `SHUNT`) are not populated.
- JP1: solder the bridge for the antenna supply voltage (see [DESIGN.md](DESIGN.md)).

### Known issues
- The copper zones cross the V-cut line (GND on F.Cu, B.Cu, In1 to In3; +3.3V_DIG on In4). A future revision should keep copper away from the line.
- Some footprints and symbols still come from external libraries (EasyEDA, legacy).
- Some 3D models are missing (3D view only, no impact on manufacturing).

## Template for a new version

Copy this block above the previous version:

    ## vX

    **Status:**

    ### Changes from vX-1
    - Added:
    - Changed:
    - Fixed:
    - Removed:

    ### Manufacturing
    -

    ### Known issues
    -

    ### Validation
    Test results: `hardware/versions/vX/G5Fly_STM_test_plan.xlsx`