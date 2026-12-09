# PATCHLOG.md — Jesseb342/NoNF

## Baseline (Cycle 0)
- **Target binary:** `Payload/Storyteller.app/Frameworks/NetflixGames.framework/NetflixGames` (arm64 slice)
- **Asset:** `com.netflix.NGP.Storyteller-1.9.9-Decrypted.ipa`
- **Access question:** `_ngp_request_player_access` (expects JSON with `playerAccessInfo.membershipStatus`)
- **Current rig (`.github/workflows/12.yml`):** Appends `__EXEC_PATCH` segment, assembles an AArch64 stub emitting the canned reply (`membershipStatus: 3`), and branches to it at entry.
- **Status:** Static patch passes (`MATCH=ok`), but installed IPA force-closes silently on launch.

## Cycle History
| Cycle | Hypothesis / Change | Log Stop Point | Result |
| :--- | :--- | :--- | :--- |
| 0 | Baseline `12.yml` (`__EXEC_PATCH` + entry branch to `membershipStatus: 3` stub) | `=== STATIC VERIFICATION PASSED ===` (`report.txt`) | Built and patched (`MATCH=ok`), but force-closes on device launch with no logs |
| 1 | Diagnostic checkpoint: capture on-device launch symptom + inspect `.github/workflows/12.yml` | User report + `12.yml` pasted | Confirmed silent force-close on launch; `12.yml` recorded |
| 2 | Change `__EXEC_PATCH` `initprot` from `7` (`rwx`) to `5` (`r-x`) in `add_seg.py` | Pending next Actions run + device launch | Pending |
