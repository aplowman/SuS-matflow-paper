# Subset simulation MatFlow paper

![Graphical abstract](./graphical_abstract/graphical_abstract.png)

Analysis notebook and workflow templates for the paper:

> A. Plowman and P. Shanthraj, "Rare-event estimation in crystal plasticity using delayed-acceptance subset simulation within an application-agnostic workflow framework", *Computational Materials Science* (submitted).

The notebook [`analysis.ipynb`](./analysis.ipynb) reproduces every results figure in the paper from the archived workflow data. No simulations need to be rerun.

| Resource | Location |
| --- | --- |
| Workflow data | Zenodo: [doi:10.5281/zenodo.24597061](https://doi.org/10.5281/zenodo.24597061) |
| This repository (archived) | Zenodo: [doi:10.5281/zenodo.24680827](https://doi.org/10.5281/zenodo.24680827) |
| MatFlow | GitHub, <https://github.com/hpcflow/matflow>; Zenodo: [doi:10.5281/zenodo.24515560](https://doi.org/10.5281/zenodo.24515560) |

## Repository contents

| Path | Description |
| --- | --- |
| `analysis.ipynb` | Loads the workflow data and generates the paper figures |
| `workflows/subset_simulation_DAMASK_Mg.yaml` | MatFlow template for subset simulation (SuS) of the crystal plasticity problem |
| `workflows/subset_simulation_DAMASK_Mg_DA.yaml` | MatFlow template for delayed-acceptance SuS (DA-SuS) |
| `requirements.txt` | Top-level dependencies |
| `requirements-lock-*.txt` | Fully pinned dependencies for each platform |

## 1. Download the data

Download and extract the data archive from Zenodo ([doi:10.5281/zenodo.24597061](https://doi.org/10.5281/zenodo.24597061)), either from the record page or from the command line:

```shell
pip install zenodo-get
zenodo_get 10.5281/zenodo.24597061
```

Check the download against the MD5 checksum shown on the Zenodo record, then extract the archive. The extracted directory has the following layout:

```
<data_directory>/
├── toy_model_*_num_samples_study.pkl            # toy-model convergence studies (100 runs per N)
├── subset_simulation_DAMASK_Mg_std*_N*.zip      # vanilla SuS, 55 MPa: proposal and N studies
├── subset_simulation_DAMASK_Mg_std*_N*_yield_stresses.pkl
├── rarer/                                       # vanilla SuS, 50 and 45 MPa
├── delayed_acceptance/                          # DA-SuS, 55 MPa: N study
│   ├── num_coarse_states/                       # DA-SuS: coarse sub-chain length study
│   ├── proposal_study/                          # DA-SuS: proposal standard deviation study
│   └── rarer/                                   # DA-SuS, 50 and 45 MPa
├── monte_carlo/                                 # 25,000-sample direct Monte Carlo reference
└── yield_stresses/                              # yield stresses at 8³–64³ voxel resolution
```

Each `.zip` file is a complete MatFlow workflow, which MatFlow opens directly without extracting it. The `.pkl` files contain summaries extracted from workflows, used where loading every workflow would be slow. The toy-model studies each comprise 100 independent runs per sample size, so they are archived only as these summaries.

## 2. Set up the Python environment

Use Python 3.13.12 and the lock file for your platform:

| Platform | Lock file |
| --- | --- |
| Windows x64 | [requirements-lock-windows-x64.txt](./requirements-lock-windows-x64.txt) |
| Linux x64 (glibc) | [requirements-lock-linux-x64.txt](./requirements-lock-linux-x64.txt) |
| macOS Apple Silicon | [requirements-lock-macos-arm64.txt](./requirements-lock-macos-arm64.txt) |

For example, with [`uv`](https://docs.astral.sh/uv/):

```shell
# Linux or macOS
uv venv --python 3.13.12 --seed .venv
.venv/bin/python -m pip install -r requirements-lock-linux-x64.txt   # or -macos-arm64
```

```powershell
# Windows
uv venv --python 3.13.12 --seed .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock-windows-x64.txt
```

The workflow files must be opened with the pinned MatFlow version (`matflow==0.6.0a5`), because the workflow file format can change between MatFlow releases. For the same reason, the `.pkl` files require the pinned package versions.

The lock files are fresh dependency resolutions rather than exports of the original notebook kernel. The Windows lock has been tested by installing it and running the notebook imports. The Linux and macOS locks have passed dependency resolution and installation dry runs only. On other platforms, install from [`requirements.txt`](./requirements.txt); the resolved versions may then differ.

## 3. Run the notebook

1. Select the `.venv` environment as the kernel for `analysis.ipynb`.
2. In the **Load data** section, set `root_path` to the extracted data directory.
3. Run all cells. Loading the data takes roughly 20–30 minutes in total; the slowest cells are marked with their approximate run times.

Figures are written to the directory set by `fig_base` in the **Plotting settings** section.

### Figures

| Paper figure | Notebook section | Output file |
| --- | --- | --- |
| 3 | Toy model 2: sum of uniform variates | `toy_model_pf_cov_compare_gaussian_uniform_models.png` |
| 4 | Toy model – compare MMH, CS, ACS | `toy_model_pf_cov_compare_MMH_CS_ACS.png` |
| 5 | Toy model – normal proposal / uniform proposal | `toy_model_normal_proposal_pf_cov.png`, `toy_model_uniform_proposal_pf_cov.png` |
| 6 | Yield stress distributions | `damask_yield_stress_dist_N2000.png` |
| 7 | DAMASK CP model – Vanilla SuS | `damask_chain_diagnostics_proposal_N.png` |
| 8a | DAMASK CP model – Vanilla SuS | `damask_pf_cov_proposal_N_fine.png` |
| 8b | Proposal scale study (N=500) | `damask_pf_cov_proposal_vanilla_vs_DA.png` |
| 9 | Sub-chain length study (N=500) | `damask_sub_chain_pf_efficiency.png` |
| 10 | N-convergence DAMASK comparison: vanilla vs DA | `damask_pf_cov_N_EFE_vanilla_vs_DA.png` |
| 11 | Rarer thresholds for DAMASK CP: vanilla vs DA | `damask_pf_efficiency_rare_yield_stress_vanilla_vs_DA.png` |
| 12 | Texture analysis | `IPF_MC_level_1_level_6_contours.png` |

The multi-fidelity toy model (paper Section 4.1.3) and the yield-stress correlation across voxel resolutions (Section 4.2.3) are reported in the text; the corresponding calculations are in the **Toy model 3** and **Yield stress correlation across grid discretisations** sections.

## Running the workflows

The templates in `workflows/` reproduce the crystal plasticity calculations. They require a configured MatFlow installation with a DAMASK environment, and an HPC scheduler for realistic sample sizes. Each template's `doc` field gives an example submission command. Toy model workflows can be found as built-in demonstration workflows in MatFlow.

## Updating the lock files

Run these from the repository root with `uv`. The constraint allows the specific HPCFlow prerelease required by the pinned MatFlow version.

```shell
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform x86_64-pc-windows-msvc --constraint - --no-strip-extras --upgrade --output-file requirements-lock-windows-x64.txt requirements.txt
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform x86_64-unknown-linux-gnu --constraint - --no-strip-extras --upgrade --output-file requirements-lock-linux-x64.txt requirements.txt
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform aarch64-apple-darwin --constraint - --no-strip-extras --upgrade --output-file requirements-lock-macos-arm64.txt requirements.txt
```

## Licence

Code in this repository is released under the [MIT licence](./LICENSE). The workflow data on Zenodo are released under CC BY 4.0.

## Citation

If you use this code or data, please cite the paper above and the Zenodo records.
