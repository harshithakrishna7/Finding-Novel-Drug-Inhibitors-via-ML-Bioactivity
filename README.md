## Finding-Novel-Drug-Inhibitors-via-ML-Bioactivity

This project uses Machine Learning and bioactivity data to predict and analyze potential drug inhibitors. It focuses on identifying compounds that may act as inhibitors for biological targets using chemical fingerprints.



## Project Goal
To build a predictive ML model that can:
- Analyze molecular structures (SMILES format)
- Convert them into fingerprints
- Predict bioactivity (active/inactive compounds)
- Assist in early-stage drug discovery



## Technologies Used
- Python 
- Pandas
- NumPy
- Scikit-learn
- RDKit (chemical informatics)
- Machine Learning models (classification/regression)



## Dataset
The dataset includes:
- SMILES strings of compounds
- Bioactivity labels (active/inactive)
- Molecular descriptors / fingerprints



## Workflow
1. Load bioactivity dataset
2. Clean and preprocess SMILES data
3. Convert molecules → fingerprints
4. Train ML model
5. Evaluate predictions



## Installation

```bash
git clone https://github.com/harshithakrishna7/Finding-Novel-Drug-Inhibitors-via-ML-Bioactivity.git
cd Finding-Novel-Drug-Inhibitors-via-ML-Bioactivity
pip install -r requirements.txt
