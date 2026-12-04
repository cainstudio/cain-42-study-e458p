# e458p-cause-set-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The cause set: four records that decided it.

| | |
|---|---|
| OMEGA seal | OMEGA-000000763 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T13:27:19Z |
| Merkle root | `bde380a68ffd1f77ba2203cba39081f02790c7b12c56b315696ce18ff55e58ec` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CAUSE_SET_PROVENANCE_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e458p-cause-set-2026-11-28/`.

## Contents

- `E458P_ACCEPTANCE_REGISTRY.json`
- `E458P_DEVIATIONS.json`
- `E458P_EXTERNAL_REVIEW_STATUS.json`
- `E458P_FINAL_REPORT.md`
- `E458P_LIMITATIONS.md`
- `E458P_MANIFEST.json`
- `E458P_NEXT_PLAN.md`
- `E458P_OMEGA_SEAL.json`
- `E458P_PREREGISTRATION.json`
- `E458P_PREREGISTRATION_FREEZE.json`
- `E458P_PUBKEY.pem`
- `E458P_PUBLIC_SUMMARY.md`
- `E458P_RUN_REPORT.json`
- `E458P_SIGNED_BODY.json`
- `E458P_TAMPER_RESULTS.json`
- `E458P_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e458p_offline.py`
