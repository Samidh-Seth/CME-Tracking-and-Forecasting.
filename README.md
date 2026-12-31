# CME Tracking and Forecasting

A computational heliophysics project using NASA DONKI
data to study coronal mass ejections (CMEs).

## Adopted CME

- Event ID: 2010-10-11T00:00:00-CME-001
- Speed: 350 km/s
- Latitude: -1 degrees
- Longitude: -13 degrees
- Half-angle: 35 degrees

## Module 2

- Automated NASA API data acquisition.
- Data cleaning, deduplication and merging.
- Searchable CME catalogue.
- Statistical analysis of 1,512 CME events from 2024.
- Missing-data analysis and visualisation.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Requests
- Jupyter Notebook

## Instructions

Install the required Python libraries and obtain a free
NASA API key from https://api.nasa.gov/.

Run the notebooks in the following order:

1. data_acquisition.ipynb
2. 02_cme_catalogue.ipynb
3. 03_data_quality_audit.ipynb

Enter your NASA API key when prompted.

## Data Source

NASA DONKI Space Weather Database:
https://ccmc.gsfc.nasa.gov/tools/DONKI/

## Limitations

Missing measurements, catalogue selection bias and
differences between modelled and observed angular
widths limit the analysis.
