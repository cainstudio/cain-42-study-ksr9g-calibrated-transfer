# ksr9g-calibrated-transfer-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001611 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T22:03:20Z |
| Merkle root | `2230776d04c43d0a5e1340d981887b85a3a84f593aae5e9fbf17702c0b586a14` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **INCONCLUSIVE** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9g-calibrated-transfer-2026-12-01/`.

## Contents

- `KSR9G_HYPOTHESES.json`
- `KSR9G_REPORT.json`
- `KSR9G_REPORT.md`
- `KSR9G_RESULTS.json`
- `KSR9G_TAMPER.json`
- `KSR9G_VERIFICATION.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9g_offline.py`
