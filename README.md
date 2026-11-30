# pybamm-spm-dfn-examples

Scripts written while learning [PyBaMM](https://pybamm.org) (Python Battery Mathematical Modelling): building and solving the Single Particle Model (SPM) and Doyle-Fuller-Newman (DFN) model, comparing models, changing parameter sets, running experiments, and writing custom ODE/PDE models.

## Contents

| Topic | Files |
|---|---|
| First steps | [`BasicCode.py`](BasicCode.py), [`HpFirstPybammCode.py`](HpFirstPybammCode.py), [`LearningPybamm.py`](LearningPybamm.py) |
| Single Particle Model | [`SPM.py`](SPM.py), [`singleParticleModel.py`](singleParticleModel.py), [`import_pybamm_spf_model.py`](import_pybamm_spf_model.py), [`spm_as_a_class.py`](spm_as_a_class.py) |
| Doyle-Fuller-Newman model | [`DFN.py`](DFN.py), [`dfn2.py`](dfn2.py) |
| Comparing models, submodels | [`ComparingModels.py`](ComparingModels.py), [`submodels.py`](submodels.py) |
| Parameters and experiments | [`ParameterPybamm.py`](ParameterPybamm.py), [`parametrisationPybamm.py`](parametrisationPybamm.py), [`experiments_in_Pybamm.py`](experiments_in_Pybamm.py) |
| Custom ODE / PDE models | [`WritingODE.py`](WritingODE.py), [`correctODEcode.py`](correctODEcode.py), [`PDEinPybamm.py`](PDEinPybamm.py) |
| Advanced examples | [`advanced_examples_pybamm.py`](advanced_examples_pybamm.py) |

## Requirements

```bash
pip install pybamm numpy scipy matplotlib pandas h5py
```

## Usage

```bash
python BasicCode.py
python "import_pybamm_spf_model.py"
```

These are learning notes, not a library. Several scripts were written for an older PyBaMM release and need small API updates on current PyBaMM.

## Author

Punya Malaiya Jain, IIT Madras · https://punya-personal-site.vercel.app

## License

MIT License, see [`LICENSE`](LICENSE). © 2026 Punya Malaiya Jain.
