# PubChem Lookup Fallback Logic

This document explains how the system’s automatic **PubChem lookup fallback** works and how it is validated through unit tests.

The core idea is simple:

When a user provides a **common chemical name**, the system should intelligently attempt a **PubChem lookup**.  
If the lookup fails or the system is offline, it should **gracefully fall back to helpful error handling**, without requiring environment variables or manual flags.

This behavior is verified through unit tests that check the **observable outcomes of the fallback logic**.

---

# Overview

The PubChem fallback mechanism is designed to:

- Detect when the user input is **not SMILES and not a known alias**
- Automatically attempt an **online PubChem lookup**
- Handle both **success and failure cases cleanly**
- Provide a **clear offline error message** when there is no internet connection
- Avoid requiring special environment variables  
  (older versions required `LLM_HPC_ALLOW_PUBCHEM=1`)

The tests validate that the system behaves correctly **without relying on environment configuration**.

---

# Test Cases

## Case D — Verifying the Attempt (PubChem Not Found)

**Test:** `test_pubchem_not_found`  
**Input:** `"ethylenglicol_typo_xyz123"` (intentionally invalid)

### What it proves

- The system recognized the input as a **common name**, not a SMILES string
- It **automatically attempted a PubChem lookup**
- PubChem returned **no results**
- The system raised a `ValueError` containing:

```
"PubChem couldn't find"
```
or
```
"SMILES"
```

This confirms that the **fallback logic was triggered automatically** and that the failure was reported cleanly.

---

## Case E — Verifying Success (PubChem Lookup Works)

**Test:** `test_pubchem_online`  
**Input:** `"naphthalene"` (valid common name, not in alias list)

### What it proves

- The system correctly identified `"naphthalene"` as a **name requiring lookup**
- It **queried PubChem automatically**
- PubChem returned a **valid molecular structure**
- The test verifies the returned molecule contains atoms

This confirms the fallback path works **end‑to‑end when online**.

---

## Case C — Verifying Robustness (Offline Behavior)

**Test:** `test_offline_error`  

Mock:

```
patch.object(molecules, '_is_connected', return_value=False)
```

### What it proves

- The system detects **offline mode before attempting a network request**
- It avoids **low‑level network exceptions**
- It raises a **clean, user‑friendly error message** mentioning:

```
"internet connection"
```
or

```
"SMILES"
```

This ensures the fallback logic behaves **safely and predictably when offline**.

---

# Summary

The automatic PubChem fallback was validated by:

- Removing the need for environment variables
- Relying entirely on **default system behavior**
- Testing the three critical execution paths

| Case | Scenario | What It Confirms |
|-----|-----|-----|
| D | Invalid name | Automatic lookup attempted → clean failure |
| E | Valid common name | Automatic lookup success |
| C | Offline | Lookup skipped → helpful error |

These tests confirm the agent behaves **predictably, safely, and user‑friendly across all conditions**.
