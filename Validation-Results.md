# Validation Results

## SPARC (175 galaxies)
The dark matter effects equation (DME), with no free parameter (the 
acceleration scale aₛ is fixed from ρₛ, and the mass-to-light ratio is held 
at the standard Υ = 0.5), gives:
- Shape agreement: 92.0%
- Flat-rotation-curve classification: 98.8%
- Median outer relative residual: 0.096

## KiDS-1000 (four weak-lensing mass bins)
The same law, with the same fixed aₛ, reproduces the observed lensing signal 
across all four mass bins with no additional tuning.

## CODATA 2022
Every derived constant is checked against the CODATA 2022 recommended value:
- ħ_vss: agrees with the measured ħ to 0.00048%
- α_vss: agrees with the measured α to 0.00048%
- Electron mass: agrees to 0.0019%
- W boson mass: 80.066 GeV against the measured 80.369 GeV (0.38%)
- Z boson mass: 91.396 GeV against the measured 91.188 GeV (0.23%)
- Higgs mass: 124.75 GeV against the measured 125.20 GeV (0.36%)

## Carrier equation
The static solution of the carrier equation is verified against the equation 
it solves at 60-digit precision, giving a relative residual of order 10⁻⁵⁰, 
which is zero to the working precision of the check.

## Reproducing these numbers
Every figure above is generated live by `python -m bfut.runner_v1`, using the 
bundled data files under `data/`, not pre-computed or cached.