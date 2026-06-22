# Deep Dive in the DAO Ecosystem: Cross-Platform Analysis of Voting Power, Participation, and Longevity

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

## Description

This repository contains the curated source code and data analysis pipeline for the peer-reviewed paper:

> **"Deep Dive in the DAO Ecosystem: Cross-Platform Analysis of Voting Power, Participation, and Longevity"**  
> Álvaro Martínez-López, Samer Hassan, Javier Arroyo.  

This study presents a cross-platform empirical analysis of over 22,000 Decentralized Autonomous Organizations (DAOs) across five governance platforms (DaoStack, Aragon, DaoHaus, Tally, and Snapshot). It evaluates the relationship between community size, governance centralization, user engagement, and organizational longevity.

⚠️ **Note on the Extended Codebase:**
This repository is specifically created to reproduce the figures and results presented in the paper. For the complete, extensive codebase—including exploratory data analysis, extended metrics, and earlier iterations developed during the principal author's Master's Thesis—please visit the **[Main TFM Repository](https://github.com/alvaromartinez27/Analysis-of-the-DAO-Ecosystem)**.

## Key Analyses

| Analysis | Description |
|---|---|
| **Inequality Metrics** | Gini, Nakamoto, Theil, and HHI indices computed per DAO, grouped by platform and population size |
| **Power Concentration** | Categorical classification of DAOs into concentration tiers based on the Nakamoto coefficient |
| **Community Composition** | User segmentation into Sporadic, Occasional, Habitual, and Core voters |
| **Cross-DAO Participation** | Identification of voters in different DAOs by categories: Single-DAO (1 DAO), Multi-DAO (2-5 DAOs), Heavy Multi-DAO (>5 DAOs) |
| **Whale Behavior** | Behavioral analysis of the top 10% token holders (Sporadic, Occasional, Habitual, and Core whales) |
| **Monopoly of Agenda** | Author Gini metrics measuring proposal creation centralization |
| **User Profile Overlap** | Conditional probability heatmap correlating wealth, voting activity, and cross-DAO behavior |
| **DAO Longevity Rates** | Empirical longevity probability step-curves representing retention rates across platforms and community sizes |

## Repository Structure

```text
├── paper_analysis.ipynb                  # Main analysis notebook (update name if needed)
├── README.md                             # Repository documentation
├── LICENSE                               # MIT License
├── .gitignore                            # Excluded files
├── figures/                              # Generated figures for the paper
└── data/                                 # Data directory (see instructions below)
    ├── deployments.csv                   # (not included, see Data section)
    ├── proposals.csv                     # (not included, see Data section)
    └── votes.csv                         # (not included, see Data section)


## Data

This study utilizes the **Census of Decentralized Autonomous Organizations** dataset compiled by Farin et al. Due to file size constraints, the raw CSV files are not included in this repository.

### How to obtain the data

1. Download the dataset from Zenodo: [https://doi.org/10.5281/zenodo.17529116](https://doi.org/10.5281/zenodo.17529116)
2. Extract the following CSV files into the root directory of this repository:
   - `deployments.csv` (7.5 MB)
   - `proposals.csv` (58 MB)
   - `votes.csv` (2.5 GB)
3. Ensure these files are located in the same directory as the `.ipynb` file.

> **Note:** The original dataset contains on-chain governance records from six platforms. This study excludes Realms due to data compatibility limitations (detailed in Chapter 4 of the thesis).

## Requirements

The analysis requires **Python 3.10+** and the following libraries:

```text
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
jupyter>=1.0
```

### Installation

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/alvaromartinez27/Deep-Dive-in-the-DAO-Ecosystem-Cross-Platform-Analysis-of-Voting-Power-Participation-and-Longevity.git
   cd Deep-Dive-in-the-DAO-Ecosystem-Cross-Platform-Analysis-of-Voting-Power-Participation-and-Longevity
   ```

2. Download and place the CSV data files (see [Data](#data) section).

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook "Deep Dive in the DAO Ecosystem.ipynb"
   ```

4. Run all cells sequentially.


## Methodology

The unit of analysis throughout this study is the **cryptographic wallet address**. Due to the pseudonymous nature of blockchain networks, a single individual may control multiple wallets. References to "users" or "voters" refer to unique wallet addresses unless explicitly stated otherwise.

For a detailed description of the data processing pipeline, filtering criteria, mathematical formulations, and user categorization, refer to **Section 3 (Methodology)** of the manuscript.


## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Citation

If you use this code or methodology in your research, please cite:

```bibtex
@article{MartinezLopez2026,
  author  = {Martínez-López, Álvaro and Hassan, Samer and Arroyo, Javier},
  title   = {Deep Dive in the DAO Ecosystem: Cross-Platform Analysis of Voting Power, Participation, and Longevity},
  journal = {TBD},
  year    = {2026}
}
```

## Acknowledgements
This work was supported by the European Research Council (ERC-2017-STG, grant no. 759207) for the project *P2P Models* and by the Spanish Ministry of Science and Innovation for the project *DAOapplications* (grant no. PID2021-127956OB-I00). We thank Mashiat Amin Farin for her work on the dataset used, and Andrea Peña Calvin for her work on an initial dataset.