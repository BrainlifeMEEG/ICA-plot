<h1 align="center">Plot ICA Components</h1>

<p align="center">
  Plots the topographies of the independent components of a fitted MNE ICA decomposition and writes them to a figure, a report and the brainlife product view.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.676"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.676-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Plots the topographies of the independent components of a fitted MNE ICA decomposition and writes them to a figure, a report and the brainlife product view.**

Loads a fitted ICA decomposition (`ica.fif`) with `mne.preprocessing.read_ica` and draws the scalp topography of its components with `ica.plot_components`, saved as `out_figs/ica.png`. It also writes an `out_report/report.html` MNE report (currently without content sections, see Limitations) and a `product.json` that shows the figure and the number of components in the brainlife viewer. The ICA itself is only read: nothing is excluded, refitted or saved back. Use it after `ICA-fit` to look at the components before choosing which ones to remove with `ICA-apply`.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/ica` |
| **Outputs** | `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime (10 min) |
| **Run it** | [doi.org/10.25663/brainlife.app.676](https://doi.org/10.25663/brainlife.app.676) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `ica` | `neuro/meeg/mne/ica` | yes | Fitted ICA decomposition (`ica.fif`) whose components are plotted. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_figs` | `generic/image/png` | Topographic plot of the ICA components (`ica.png`, 150 dpi). |
| `out_report` | `report/html` | HTML report (`report.html`) titled "ICA Components Visualization". |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.676](https://doi.org/10.25663/brainlife.app.676), choose a `neuro/meeg/mne/ica` dataset from your project as the `ica` input and press **Execute**. The App saves the component figure (`ica.png`, `generic/image/png`) to the project, and the figure is also shown in the process viewer. It has no other parameters.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its submodules:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ICA-plot.git
   cd ICA-plot
   ```

2. Create `config.json` with the path to your ICA file:

   ```json
   {
       "ica": "/path/to/sub-01_task-example_ica.fif"
   }
   ```

3. Run it:

   ```bash
   bash main
   ```

   The outputs are written to `out_figs/`, `out_report/` and `product.json` in the current directory.

## Configuration Parameters

The App reads a single configuration key, its input file (see Inputs above); it has no processing parameters. The key must be present and non-blank (a blank value is read as `None`, which `read_ica` rejects).

| key | type | default | description |
|---|---|---|---|
| `ica` | string | required | Path to the ICA decomposition (`ica.fif`) to plot. |

## Local Testing

```bash
# With MNE-Python installed and the brainlife_utils submodule checked out,
# set "ica" in config.json and run the script directly, without the container:
python3 main.py
```

## Technical Details

- `main.py` reads the ICA with `mne.preprocessing.read_ica` and calls `ica.plot_components(show=False)`; the current matplotlib figure is saved to `out_figs/ica.png` at 150 dpi.
- `product.json` is built with the `product_items` accumulator: an info message with the number of components, the "ICA Components" image (`out_figs/ica.png`) and a closing success message.
- Only `out_figs` and `out_report` are created; the App writes nothing to `out_dir`.

## Limitations

- `ica.plot_components` draws at most 20 components per figure and creates one further figure for each additional 20. The App saves only the figure that is current when `plt.savefig` is called, so for an ICA with more than 20 components `ica.png` is expected to show the last page only.
- `report.html` contains only the report title. `main.py` builds a short HTML summary (number of components, method, random state) but never adds it to the report.
- The `ica` key is not validated: a missing key or an unreadable file stops the App with a Python error instead of a message in `product.json`.

## Pipeline Position

Takes the `ica.fif` written by `ICA-fit` (or `ICA-fit-epo`) as input. It is a read-only inspection step; the components to remove are chosen and applied in `ICA-apply` (or `ICA-apply-epo`).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Plot ICA Components. brainlife.io App. [doi:10.25663/brainlife.app.676](https://doi.org/10.25663/brainlife.app.676)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
