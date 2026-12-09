# PATCHLOG.md — Jesseb342/NoNF

## Baseline (Cycle 0)
- **Target binary:** `Payload/Storyteller.app/Frameworks/NetflixGames.framework/NetflixGames` (arm64 slice)
- **Asset:** `com.netflix.NGP.Storyteller-1.9.9-Decrypted.ipa`
- **Access question:** `_ngp_request_player_access` (expects JSON with `playerAccessInfo.membershipStatus`)
- **Current rig (`.github/workflows/12.yml`):** Appends `__EXEC_PATCH` segment, assembles an AArch64 stub emitting the canned reply (`membershipStatus: 3`), and branches to it at entry.
- **Status:** Reverting `0x66e7c` while keeping `0x64c30` stubbed still showed splash then black screen; switching to inspect login/access symbols.

## Cycle History
| Cycle | Hypothesis / Change | Log Stop Point | Result |
| :--- | :--- | :--- | :--- |
| 0 | Baseline `12.yml` (`__EXEC_PATCH` + entry branch to `membershipStatus: 3` stub) | `=== STATIC VERIFICATION PASSED ===` (`report.txt`) | Built and patched (`MATCH=ok`), but force-closes on device launch with no logs |
| 1 | Diagnostic checkpoint: capture on-device launch symptom + inspect `.github/workflows/12.yml` | User report + `12.yml` pasted | Confirmed silent force-close on launch; `12.yml` recorded |
| 2 | Change `__EXEC_PATCH` `initprot` from `7` (`rwx`) to `5` (`r-x`) in `add_seg.py` | `MATCH=ok stub@0x3a7c730 branch@0x64c30` (`report_2.txt`) | Same result: silent force-close on launch with no logs |
| 3 | Switch layer: replace entry of `_ngp_request_player_access` with `ret` (`0xD65F03C0`), no `__EXEC_PATCH` or stub | `RET_PROBE=ok entry@0x64c30` (`report_3.txt`) | No longer force-closes immediately; shows brief splash screen then black screen, no logs |
| 4 | Set `x0=0` then `ret` at `0x64c30` and log direct `bl` callers in `report.txt` | `ZERO_RET_PROBE=ok entry@0x64c30` (`bl callers: [] total: 0`) | Same result: splash followed by black screen and no logs |
| 5 | Switch layer: scan `adrp`+`add` and 8-byte pointer references to `0x64c30` in `scan_refs.py` | `SCAN_REFS=ok` (`ptr refs: [('__LINKEDIT', '0x40a92b0')] total: 1`) | Moved past splash and black screen to login prompt; still no logs |
| 6 | Inspect NGP access/membership/login/session symbols in `NetflixGames` (`inspect_syms.py`) | `INSPECT_SYMS=ok` (`matched symbols: 1933`) | Listed NGP access/profile/login symbols including `0x64bbc` and `0x66e7c` |
| 7 | Switch layer: stub `_ngp_show_netflix_access_ui_if_necessary` (`0x64bbc`) with `mov x0, #0; ret` | `UI_GATE_STUB=ok va=0x64bbc foff=0x64bbc` | Unchanged: still asking for account info |
| 8 | Switch layer: stub `_ngp_profiles_get_current_profile` (`0x66e7c`) and `_ngp_request_player_access` (`0x64c30`) with `mov x0, #0; ret` | `PROFILE_STUB=ok req@0x64c30 prof@0x66e7c` | Reverted to splash screen then black screen, no logs |
| 9 | Undo only the `0x66e7c` stub while keeping `mov x0, #0; ret` at `0x64c30` | `REQ_STUB_ONLY=ok req@0x64c30` | Splash then black screen, no logs |
| 10 | Switch layer: inspect login/signin/access/auth symbols in `NetflixGames` (`inspect_login.py`) | Pending next Actions run | Pending |
