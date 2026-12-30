# Port report: sunnypilot forced openpilot longitudinal control for radar-equipped Fords

Status: COMPLETE. Commit `0fd45239c336e727dd0b399295991129c2fbc58e` on `staging-c3-new` (not pushed).

## Plan
1. Stub report. DONE.
2. Investigate and record findings (below). DONE.
3. Minimal diff in `selfdrive/car/ford/interface.py`. DONE.
4. Verify: py_compile + semantic check + git diff review. DONE (full import chain not possible on macOS — see verification).
5. Commit only changed source file(s). DONE (single file, no push).
6. Finalize this report. DONE.

## Step 2 findings

### a. How `experimental_long` reaches `_get_params`
- `selfdrive/car/card.py:52`: `experimental_long_allowed = self.params.get_bool("ExperimentalLongitudinalEnabled")`
- Passed to `get_car(...)` → `selfdrive/car/car_helpers.py:219`:
  `CP = CarInterface.get_params(candidate, fingerprints, car_fw, experimental_long_allowed, frogpilot_toggles, docs=False)`
- → `selfdrive/car/interfaces.py:132/146`: `get_params` passes it straight into `cls._get_params(...)` (Ford's static method at `selfdrive/car/ford/interface.py:16`).
- Runtime control is keyed on `CP.openpilotLongitudinalControl`, NOT the param:
  - `selfdrive/controls/controlsd.py:661`: `CC.longActive = ... and self.CP.openpilotLongitudinalControl`
  - `selfdrive/car/ford/carcontroller.py:97`: sends the ACC driver-demand message only when `self.CP.openpilotLongitudinalControl`
- `controlsd.py:130-131` removes the `ExperimentalLongitudinalEnabled` param when `experimentalLongitudinalAvailable` is False; Ford keeps it True, so no interference.
- FrogPilot UI toggle visibility: `selfdrive/ui/qt/offroad/settings.cc:175-196` wires the `ExperimentalLongitudinalEnabled` toggle; for Ford it remains available (experimentalLongitudinalAvailable=True).

### b. `Panda.FLAG_FORD_LONG_CONTROL`
- Present: `panda/python/__init__.py:259` `FLAG_FORD_LONG_CONTROL = 1` (and `FLAG_FORD_CANFD = 2` at line 260).
- Note: this fork's `panda/board/` contains only prebuilt artifacts (`bootstub.panda.bin`, `panda.bin.signed`, etc. — source stripped in the "Compile FrogPilot" commits); the C safety implementation is baked into the signed firmware binaries and `selfdrive/pandad/pandad` is a prebuilt aarch64 ELF. Source-level verification of the firmware's Ford long-control support is not possible in this environment; it is verified by reference: the existing code path already set this flag when `experimental_long` was on (upstream openpilot's supported experimental Ford long path), and the compiled artifacts were produced from this tree (commit a22c47673 "Compile FrogPilot").

### c. Ford `carcontroller.py` long-control handling
- `selfdrive/car/ford/carcontroller.py:97-104`: when `CP.openpilotLongitudinalControl` is True it sends `fordcan.create_acc_msg(...)` (factory ACC driver-demand message) at 50Hz with gas/accel/stopping and `CC.longActive`; when False it sends nothing for longitudinal and the stock VOACC set-speed flow stays untouched.
- FrogPilot modifications in this file are lateral-only (steering pressed → pause lateral at carcontroller.py:73-79). Nothing breaks the direct-long path. NO adaptation needed.

### d. FrogPilot VOACC-only assumptions / conflicts
- Runtime FrogPilot toggle follows CP directly (no conflict):
  - `frogpilot/common/frogpilot_variables.py:1781`: `toggle.openpilot_longitudinal = CP.openpilotLongitudinalControl and (nidec/gm/disable toggle logic)` → becomes True for a radar Ford automatically.
- UI-only conflict (NOT fixed — see residual risk):
  - `frogpilot/common/frogpilot_utilities.py:348-355` `has_openpilot_longitudinal()`: for cars with `experimentalLongitudinalAvailable` (Ford), it reports based on the `ExperimentalLongitudinalEnabled` param, NOT `openpilotLongitudinalControl`. Used by `frogpilot/system/the_pond/vehicle.py:34` ("openpilot longitudinal" capability) and `frogpilot/system/the_pond/toggles.py:317`. So the Vehicle Info panel can show "No / factory longitudinal" while openpilot actually does direct long control (toggle off but radar present). Fixing it is not needed for the forced-long path to function, so per the brief it is left untouched.
- `frogpilot/common/frogpilot_utilities.py:248-255` `can_disable_openpilot_long()`: for Ford returns False (because `experimentalLongitudinalAvailable=True`), so the "Disable openpilot Longitudinal Control" toggle is not offered for Ford — consistent with the forced behavior.
- No `frogpilot/` code gates Ford longitudinal on `pcmCruise`; no conflicts found that would block forced long.

## Step 3: implementation

Exact diff committed (branch `staging-c3-new`, base `c6d8f7c87`):

```diff
diff --git a/selfdrive/car/ford/interface.py b/selfdrive/car/ford/interface.py
index 9f8d63053..0c2f8019e 100644
--- a/selfdrive/car/ford/interface.py
+++ b/selfdrive/car/ford/interface.py
@@ -30,7 +30,8 @@ class CarInterface(CarInterfaceBase):
     ret.safetyConfigs = cfgs

     ret.experimentalLongitudinalAvailable = True
-    if experimental_long:
+    # Ported from sunnypilot: force openpilot longitudinal control for radar-equipped Fords
+    if experimental_long or not ret.radarUnavailable:
       ret.safetyConfigs[-1].safetyParam |= Panda.FLAG_FORD_LONG_CONTROL
       ret.openpilotLongitudinalControl = True
```

This mirrors sunnypilot staging-tici semantics (`if alpha_long or not ret.radarUnavailable:`). Radar-port lines, steering lines, dashcamOnly logic, and all other brands untouched. Radar-less Fords (CANFD: F-150 Mk14, F-150 Lightning, Mach-E, Ranger Mk2) keep current behavior (VOACC unless `experimental_long`).

## Step 4: verification

Commands and results:

1. `python3 -m py_compile selfdrive/car/ford/interface.py` → **PY_COMPILE_OK** (carcontroller.py not modified, not re-compiled).
2. Full import-level check attempted (`uv run --python 3.12 ... import CarInterface`): **fails on macOS** for unrelated environment reasons — `opendbc/can/parser_pyx.so` is a prebuilt aarch64/Linux Cython artifact ("slice is not valid mach-o file"), after earlier resolving missing native deps (setproctitle, smbus2). Per the brief, environment was not fought; relied on py_compile + semantic check + diff review.
3. Targeted semantic check (mirror of the modified block driven by the real `DBC` map from `openpilot.selfdrive.car.ford.values`, which imports successfully on macOS) + real `Panda.FLAG_FORD_LONG_CONTROL`:
   - Radar Fords with `experimental_long=False` → flag=1, long control=True for: FORD_ESCAPE_MK4, FORD_EXPLORER_MK6, FORD_MAVERICK_MK1, FORD_BRONCO_SPORT_MK1, FORD_FOCUS_MK4, FORD_EDGE_MK2
   - Radar-less Fords with `experimental_long=False` → flag=0, long control=False for: FORD_F_150_MK14, FORD_F_150_LIGHTNING_MK1, FORD_MUSTANG_MACH_E_MK1, FORD_RANGER_MK2
   - Radar-less FORD_F_150_MK14 with `experimental_long=True` → flag=1, long control=True (existing behavior preserved)
   - Result: **SEMANTIC_CHECK_OK**
4. `git diff` review: exactly one hunk changed in `selfdrive/car/ford/interface.py`; `git status` shows no other modified tracked files (only untracked `__pycache__` dirs and `review-tmp/`, left alone per rules). Behavior table in 3 confirmed.

## Commit
- SHA: `0fd45239c336e727dd0b399295991129c2fbc58e`
- Message: "Port sunnypilot forced openpilot longitudinal control for radar-equipped Fords"
- Files: `selfdrive/car/ford/interface.py` only (1 file, +2 −1)
- Not pushed, no rebase, no branch changes.

## Residual risk for the Ford Escape MK4
1. **UI mismatch (known, unfixed):** the Vehicle Info "openpilot Longitudinal Support" panel (and dependent panel visibility in `the_pond`) uses `has_openpilot_longitudinal()`, which for Ford reads the `ExperimentalLongitudinalEnabled` param. With forced long active and that toggle off, the UI can claim factory/VOACC longitudinal while openpilot is actually sending ACC driver-demand messages. The on-road FrogPilot runtime toggle (`frogpilot_variables.py:1781`) correctly reads `CP.openpilotLongitudinalControl`, so control behavior is right; only that one panel text can mislead.
2. **Firmware trust:** panda safety firmware and `pandad` are prebuilt binaries in this fork (sources stripped). If the installed firmware predates Ford long-control support in safety_ford, the panda would reject/no-output on the LONG_CONTROL flag. Mitigation: user should flash the latest panda firmware that matches this tree before driving; behavior should be verified at low speed in a safe location first. This is safety-critical direct pedal/brake control on a newly forced path — recommend a supervised first drive with immediate attention to brake/gas response and the ability to disengage (cancel button/brake).
3. **No longitudinal tuning interplay tested on-device:** the Escape gets openpilot's default Ford long tuning; FrogPilot long toggles (personalities, jerk tuning) behave as for other openpilot-long cars. Not a code risk, but first-drive behavior should be observed.

## Addendum: follow-up fix for silent CEM/CSC/SLC activation

Field report after commit `0fd45239c`: on a radar-equipped Ford the UI briefly showed the boot screen mid-drive while steering kept working, then returned to normal — the signature of the `ui` process crashing/being restarted by the manager.

Root cause (code-verified): forcing `openpilotLongitudinalControl = True` flips `toggle.openpilot_longitudinal` to True, which silently activated FrogPilot features whose params default to ON and whose visibility was previously hidden for this car:

- `ConditionalExperimental` (CEM, default "1") — auto-toggles `controlsState.experimentalMode` mid-drive (blinker below 55 mph, navigation maneuvers, stop lights)
- `CurveSpeedController` (default "1")
- `SpeedLimitController` (default "1")

`controlsState.experimentalMode` had always been False on this car before the port (`controlsd.py:1025` gates it on `openpilotLongitudinalControl`, and `controlsd.py:132-133` wiped the `ExperimentalMode` param every start). With CEM active it flips mid-drive, which drives the prebuilt UI's wide/narrow camera stream switching at 10/15 m/s (`annotated_camera.cc:509-516`, compiled into `selfdrive/ui/ui` at the "Compile FrogPilot" commit). Mid-drive vision stream switching is a known `ui`-crash class (commaai/openpilot#29761, #27328) and matches the reported symptom.

Fix (`frogpilot/common/frogpilot_variables.py`): added a local `user_longitudinal` gate — on cars where longitudinal is user opt-in (`experimentalLongitudinalAvailable`), the three default-on features now require the `ExperimentalLongitudinalEnabled` param, mirroring the existing canonical `frogpilot_utilities.has_openpilot_longitudinal()` semantics used by the UI:

```python
user_longitudinal = not CP.experimentalLongitudinalAvailable or params.get_bool("ExperimentalLongitudinalEnabled")
toggle.conditional_experimental_mode = toggle.openpilot_longitudinal and user_longitudinal and ...
toggle.curve_speed_controller = toggle.openpilot_longitudinal and user_longitudinal and ...
toggle.speed_limit_controller = toggle.openpilot_longitudinal and user_longitudinal and ...
```

Verification: `py_compile`; semantic test driving the real Ford `_get_params` for all 10 platforms × 2 param states (forced-long intent and safety flags unchanged) plus the actual edited expressions — radar Fords only get CEM/CSC/SLC when the user enables experimental longitudinal, identical to pre-port toggle availability for every platform. No behavior change for cars with `experimentalLongitudinalAvailable == False` (GM, Honda Nidec, Toyota non-opt-in, etc.). The car still performs openpilot longitudinal control (forced) and lead markers/UI keyed on `openpilot_longitudinal` are unaffected.

Note: user-initiated experimental mode (the onroad button) still enables the mid-drive camera switching on this build; the fix stops the *automatic* mode flipping.

DONE: all-done

