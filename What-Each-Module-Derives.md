# What Each Module Derives

All derivation code lives in `bfut/v1/derivations.py`. Each function below is 
independently callable and independently testable.

| Function | What it computes |
|---|---|
| `coefficients()` | The four condensation-functional coefficients A, B, C, D, and the four-unit parameters J, λ, α, D_s |
| `R0()` | The condensation radius R₀, the unique positive root of the functional's stationarity condition |
| `E_unit()` | The model energy unit, E_unit = mₚc²/π |
| `particle()` | ħ_vss, α_vss, the electron mass, the electron radius, the field-energy density, and the Spaticle equilibrium density ρₛ |
| `electroweak()` | N_reconfig, the factor 256, Vol(SO(3)) = π², the W and Z masses, the weak mixing quantity, λ_H, v_vss, and the Higgs mass |
| `lepton_operator()` | The Koide norm law Q = 2/3, the lepton phase θ, the on-site scale a², and the electron/muon/tau masses from that operator |
| `koide()` | The Koide quantity Q computed directly from the measured PDG lepton masses, as an independent check |
| `four_unit()` | The four-unit partition energies E(3+1), E(2+2), E(4+0), and the two predicted configuration resonances |
| `gravity()` | ρₛ, the carrier pressure pₛ, the acceleration scale aₛ (by three independent routes), and the carrier length Lₛ |
| `f1_cov_equilibrium()` | Confirms the static carrier equation's equilibrium condition |
| `f1_cov_static_solution()` | Verifies the exact static solution δΨ = −GM e^(−μₛr)/r to 60-digit precision |

`bfut/constants.py` holds every physical input (CODATA 2022 values, PDG 2024 
comparison values) in one place, so every module reads from a single source 
of truth.

`bfut/v1/report.py` assembles the outputs of all the functions above into the 
structured report that `runner_v1.py` prints and that the CD21 paper's tables 
are generated from directly.