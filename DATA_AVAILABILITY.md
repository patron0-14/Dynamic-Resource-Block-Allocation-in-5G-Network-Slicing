# Data Availability Statement

## Repository Information

**GitHub Repository**: https://github.com/patron0-14/Dynamic-Resource-Block-Allocation-in-5G-Network-Slicing

**DOI**: (To be generated upon repository publication)

## Data Description

All data supporting the findings of this study are openly available in the GitHub repository referenced above. The repository includes:

### 1. Source Code
- **Location**: `/code/5G_simulation.ipynb`
- **Description**: Complete Python implementation of the 5G network slicing simulation
- **Language**: Python 3.8+
- **Dependencies**: Listed in `requirements.txt`

### 2. Raw Simulation Data
- **Location**: `/data/5G_Realistic_Simulation_Data.csv`
- **Format**: CSV (Comma-Separated Values)
- **Size**: Approximately [XXX KB]
- **Description**: Raw output from 90 UE × 100 RB simulation runs across multiple scenarios
- **Variables**: UE_ID, RB_allocation, slice_type, throughput, latency, SINR, packet_loss

### 3. Processed Results
- **Location**: `/results/` directory
- **Format**: Microsoft Excel (.xlsx)
- **Files**:
  - `Section_6_1_Full_Entropy_Analysis.xlsx` - Entropy calculations for decision-making analysis
  - `Section_6_2_Final_Comparison_Table.xlsx` - Performance comparison with baseline methods
  - `Section_6_3_Sensitivity_Results.xlsx` - Sensitivity analysis under varying parameters
  - `Table_4_Consistency_Final.xlsx` - Consistency validation across multiple runs

## Reproducibility

All results presented in the manuscript can be reproduced by:

1. Cloning the repository
2. Installing dependencies: `pip install -r requirements.txt`
3. Running the Jupyter notebook: `jupyter notebook code/5G_simulation.ipynb`
4. Analyzing results using the provided Excel files in `/results/`

The code uses fixed random seeds (seed=42) to ensure deterministic and reproducible outputs.

## Data Reuse

This data is released under the MIT License, allowing free use for academic and commercial purposes with appropriate attribution. Researchers are encouraged to:

- Validate our findings
- Extend the simulation framework
- Compare with alternative algorithms
- Build upon the methodology

## Contact

For questions regarding data access, format, or interpretation:
- Open an issue on GitHub: https://github.com/patron0-14/Dynamic-Resource-Block-Allocation-in-5G-Network-Slicing/issues
- Email: [corresponding-author@institution.edu]

---

**Compliance**: This data availability statement complies with Elsevier's data transparency policies and the FAIR principles (Findable, Accessible, Interoperable, Reusable).

**Last Updated**: December 2024
