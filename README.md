# Formally Verified Multicolor Ramsey Lower Bounds in Lean 4: $R(3,3,4) \ge 30$ and $R(3,3,5) \ge 45$

**Author:** Ivan Antsipau (Independent Researcher, Lida, Belarus)  
**Lean Toolchain:** `leanprover/lean4:v4.35.0`

## Overview
This repository contains standalone, machine-checked formal proofs in **Lean 4** establishing lower bounds for two classical three-color Ramsey numbers:
1. **$R(3, 3, 4) \ge 30$** via an explicit 3-coloring witness of $K_{29}$ (`proofs/Verify334_N29.lean`).
2. **$R(3, 3, 5) \ge 45$** via an explicit 3-coloring witness of $K_{44}$ (`proofs/Verify335_N44.lean`).

Both proofs are self-contained and verified directly by the Lean 4 kernel (`native_decide`) without external dependencies or unproven axioms.

## Quick Verification
To reproduce the formal verification locally using Lean 4 (`v4.35.0`):

```bash
lean proofs/Verify334_N29.lean
lean proofs/Verify335_N44.lean
```
A clean exit with zero output and exit code `0` confirms the mathematical validity of both certificates.

---

## Описание на русском языке
Репозиторий содержит автономные формальные доказательства в системе **Lean 4.35.0** для нижних границ трёхцветных чисел Рамсея:
* **$R(3, 3, 4) \ge 30$** — граф-свидетель на 29 вершинах без одноцветных клик $K_3, K_3, K_4$ (`proofs/Verify334_N29.lean`).
* **$R(3, 3, 5) \ge 45$** — граф-свидетель на 44 вершинах без одноцветных клик $K_3, K_3, K_5$ (`proofs/Verify335_N44.lean`).

**Автор:** Иван Антипов (Ivan Antsipau), независимый исследователь, Лида, Беларусь.
[![DOI](https://zenodo.org)](https://doi.org/10.5281/zenodo.24254848

## Public Goods Funding & Verification
- **Giveth Verified Page:** https://giveth.io/project/ramsey-lean4-proofs-multicolor-ramsey-bounds
- **Drips Protocol:** Configured via `FUNDING.json`
