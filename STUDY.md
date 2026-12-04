# e265-exact-structure-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000221 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:15:45Z |
| Merkle root | `9ba221f4c259ff38867731e8eebdf67e8cd12777f4a1b2c23782e9726bfee236` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e265-exact-structure-2026-11-25/`.

## Contents

- `E265X_DESIGNATION.json`
- `E265_ACCEPTANCE_REGISTRY.json`
- `E265_EXTERNAL_REVIEW_STATUS.json`
- `E265_FINAL_REPORT.md`
- `E265_LIMITATIONS.md`
- `E265_MANIFEST.json`
- `E265_NEXT_RESEARCH_PLAN.md`
- `E265_OMEGA_SEAL.json`
- `E265_PREREGISTRATION.json`
- `E265_PREREGISTRATION_FREEZE.json`
- `E265_PUBLIC_SUMMARY.md`
- `E265_RUN_REPORT.json`
- `E265_SALT_REVEALED.json`
- `E265_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e265_offline.py`
