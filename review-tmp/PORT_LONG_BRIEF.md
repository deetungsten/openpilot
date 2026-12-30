# TASK: Port sunnypilot's forced openpilot longitudinal control for radar-equipped Fords

SANDBOX RULES (non-negotiable):
- All file writes stay INSIDE this repo. Use relative paths only (`review-tmp/...`, `selfdrive/...`). Absolute paths and /tmp are auto-rejected and will kill the run. On ANY permission rejection: do not retry that path, do not stop — keep working with relative paths inside the repo.
- Create the report file `review-tmp/port_long_report.md` EARLY (right after reading this brief) and rewrite it after every major step. A run that ends without the report file is a failed run.
- Do NOT `git push`. Do NOT `git add` unrelated files (there are __pycache__ dirs untracked — leave them).

## Context (verified, do not re-derive)
- Repo: this FrogPilot fork, branch `staging-c3-new`, HEAD `c6d8f7c87` ("Port Ford radar support and features from sunnypilot C3"). The user's car is a Ford Escape MK4 with Delphi MRR radar; his radar port is already working (panel shows Radar Support: Yes).
- Goal: replicate sunnypilot's behavior where a radar-equipped Ford gets openpilot DIRECT longitudinal control (openpilot commands accel/brake via the factory ACC module's CAN messages, safety flag LONG_CONTROL) WITHOUT the user enabling any setting.
- sunnypilot staging-tici `opendbc_repo/opendbc/car/ford/interface.py` reference (verbatim):
```python
    ret.alphaLongitudinalAvailable = ret.radarUnavailable
    if alpha_long or not ret.radarUnavailable:
      ret.safetyConfigs[-1].safetyParam |= FordSafetyFlags.LONG_CONTROL.value
      ret.openpilotLongitudinalControl = True
```
- Current state of THIS fork's `selfdrive/car/ford/interface.py` (already verified):
```python
    ret.experimentalLongitudinalAvailable = True
    if experimental_long:
      ret.safetyConfigs[-1].safetyParam |= Panda.FLAG_FORD_LONG_CONTROL
      ret.openpilotLongitudinalControl = True
```
So the LONG_CONTROL plumbing exists but is gated behind the `experimental_long` argument. The port: when radar is available (`not ret.radarUnavailable`), force the same two lines regardless of `experimental_long` — exactly sunnypilot's `if alpha_long or not ret.radarUnavailable:` semantics. Radar-less Fords must keep current behavior (VOACC unless experimental_long is set).

## Steps (in order)
1. Write stub report file `review-tmp/port_long_report.md` with the plan.
2. Investigate and RECORD in the report:
   a. How `experimental_long` reaches `_get_params` in this fork (grep callers: `selfdrive/car/interfaces.py`, `selfdrive/controls/`, `frogpilot/` — find where FrogPilot's per-car longitudinal-control setting feeds it).
   b. Whether `Panda.FLAG_FORD_LONG_CONTROL` exists in this fork's panda (`grep -rn FLAG_FORD_LONG_CONTROL panda/` and the board headers) — it must, since the existing code references it.
   c. `selfdrive/car/ford/carcontroller.py`: confirm it handles `CP.openpilotLongitudinalControl` (sends ACC driver-demand messages under long control instead of VOACC set-speed). If FrogPilot modified it in a way that breaks direct-long for Ford, ADAPT it minimally and document.
   d. Grep `frogpilot/` for assumptions that Ford is VOACC-only (e.g. code keyed on `pcmCruise` / `openpilotLongitudinalControl` / frogpilotPlan long-control gating). Report conflicts; only fix if it is needed for the forced-long path to work.
3. Implement in `selfdrive/car/ford/interface.py` — minimal diff, mirror sunnypilot semantics:
```python
    ret.experimentalLongitudinalAvailable = True
    if experimental_long or not ret.radarUnavailable:
      ret.safetyConfigs[-1].safetyParam |= Panda.FLAG_FORD_LONG_CONTROL
      ret.openpilotLongitudinalControl = True
```
   Keep a short comment naming the sunnypilot origin. Do NOT touch the radar-port lines, steering lines, dashcamOnly logic, or any other car brand.
4. Verify (record every command + result in the report):
   - `python3 -m py_compile selfdrive/car/ford/interface.py` (and carcontroller.py if touched).
   - Import-level check if the environment allows it; if the full openpilot import chain fails on macOS for unrelated reasons, say so and rely on py_compile + careful diff review — do not fight the environment.
   - Re-read your final diff with `git diff` and confirm: ONLY the intended hunk(s) changed; radar-less Fords (radarUnavailable=True) still get openpilotLongitudinalControl=False when experimental_long is False; radar Fords get the safety flag AND openpilotLongitudinalControl=True unconditionally.
5. Commit ONLY the changed source file(s): `git add selfdrive/car/ford/interface.py` (plus carcontroller.py if you had to touch it) then `git commit -m "Port sunnypilot forced openpilot longitudinal control for radar-equipped Fords"`. NEVER `git add -A` or `git add .` (untracked __pycache__ must stay out). Do NOT push.
6. Finalize `review-tmp/port_long_report.md`: findings from step 2, the exact diff, verification outputs, commit SHA, and any residual risk for the Escape (e.g. FrogPilot UI still showing "factory longitudinal" while openpilot actually controls — note it if true). The report MUST end with exactly one line: `DONE: all-done` or `DONE: partial: <what is missing>`.

## Hard constraints
- Safety-critical code: when in doubt, choose the smaller, more conservative diff and flag the doubt in the report instead of improvising.
- Do not change behavior for any non-Ford brand.
- Do not modify radar parsing, radarDelay, or the existing radar-port commit's work.
- No push, no force, no rebase, no branch changes.
