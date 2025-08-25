# Speaker Age Prediction from Audio

Project to predict speaker age from audio recordings using acoustic feature extraction and regression models.

## Problem Statement
Predict the age of speakers from audio recordings. This can power voice-based personalization, targeted advertising, and forensic analysis.

## Dataset
- A dataset of audio recordings with age labels is used (dataset link: https://drive.google.com/drive/folders/1MhNkCICs_ITLoEBZ9V3kCWNhgJDNOq8-?usp=sharing ).
- The dataset contains a diverse range of speakers across ages and genders.
- Audio files and the CSV metadata  should be placed locally according to the notebook configuration.

## Features Extracted
Common acoustic features extracted in the project include:
- Pitch (Fundamental frequency, F0)
- Formant frequencies
- Intensity (energy/loudness)
- Duration (speech segment lengths)
- Spectral features (spectral centroid, bandwidth, rolloff, MFCCs)

## Project Steps
1. Feature extraction from audio files into a structured DataFrame.
2. Data preprocessing: missing value handling and feature scaling/normalization.
3. Model training using regression algorithms (e.g., SVR, Decision Tree, or neural networks).
4. Model evaluation using MSE, MAE, and R-squared on the test set.

## Files in this repository
- `code.ipynb` - Jupyter notebook with code for feature extraction, preprocessing, model training and evaluation.
- `Algorithm Report.pdf` - Final report and write-up for the project.
- `README.md` - This file.
- `requirements.txt` - Python dependencies for the project.

## How to run
1. Install dependencies: `pip install -r requirements.txt`.
2. Open `code.ipynb` in Jupyter Notebook or JupyterLab.
3. Update dataset paths inside the notebook (variable `ds_path` or CSV paths) to point to your audio files and metadata CSV.
4. Run the notebook cells in order. Feature extraction may take time depending on dataset size.

Notes:
- The repository does not contain raw audio due to size and licensing — add your own dataset.
- The notebook contains reasonable defaults and comments to help adapt it to other datasets.

## Evaluation
Use regression metrics (MSE, MAE, R^2) and visualize predictions vs actual ages. Consider stratified analysis by age group and gender.

## Assumptions
- Audio sampling rate and preprocessing choices are configurable in the notebook.
- Missing-value handling and scaling methods can be changed depending on dataset characteristics.


