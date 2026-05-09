# Early Kick Detection in Managed Pressure Drilling (MPD)

## Overview
A machine learning project for early kick detection in managed pressure drilling (MPD) using multi-sensor data fusion. This project leverages TensorFlow and deep learning techniques to detect kicks early, improving safety and operational efficiency in oil and gas drilling operations.

## Project Objectives
- Develop a robust machine learning model for early kick detection
- Integrate multi-sensor data (pressure, flow rate, temperature, etc.)
- Implement data fusion techniques for improved detection accuracy
- Provide real-time kick prediction capabilities

## Technology Stack
- **Deep Learning Framework**: TensorFlow/Keras
- **Data Processing**: NumPy, Pandas
- **Data Visualization**: Matplotlib, Seaborn
- **Scientific Computing**: SciPy, scikit-learn
- **Jupyter Notebooks**: For experimentation and analysis

## Project Structure
```
ML-MPD-Project/
├── data/                      # Raw and processed data
│   ├── raw/                   # Original sensor data
│   └── processed/             # Cleaned and feature-engineered data
├── notebooks/                 # Jupyter notebooks for exploration
├── src/                       # Source code
│   ├── data_processing/       # Data loading and preprocessing
│   ├── features/              # Feature engineering
│   ├── models/                # Model architectures
│   ├── training/              # Training scripts
│   └── evaluation/            # Model evaluation and metrics
├── models/                    # Trained model checkpoints
├── results/                   # Experiment results and plots
├── requirements.txt           # Python dependencies
├── setup.py                   # Package setup
└── README.md                  # This file
```

## Installation

### Prerequisites
- Python 3.8+
- pip or conda

### Setup
1. Clone the repository:
```bash
git clone https://github.com/Leinadon09/Managed-Pressure-Drilling.git
cd Managed-Pressure-Drilling
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Quick Start
1. Prepare your sensor data in the `data/raw/` directory
2. Run preprocessing scripts in `src/data_processing/`
3. Explore data in Jupyter notebooks
4. Train models using scripts in `src/training/`
5. Evaluate results with evaluation scripts

## Model Approaches
- Recurrent Neural Networks (LSTM, GRU) for temporal sequences
- Convolutional Neural Networks for feature extraction
- Hybrid architectures combining CNN and RNN layers
- Ensemble methods for improved robustness

## Datasets
- Multi-sensor drilling data with labeled kick events
- Sensor types: pressure (standpipe, annulus), flow rate, temperature, hook load

## Contributing
Contributions are welcome! Please feel free to open issues or submit pull requests.

## License
This project is licensed under the MIT License - see LICENSE file for details.

## Contact
For questions or collaboration, reach out via GitHub issues or directly to the project maintainer.

## References
- TensorFlow Documentation: https://www.tensorflow.org/
- Managed Pressure Drilling Technical Literature
- Multi-sensor Data Fusion Methods

---
**Status**: Active Development  
**Last Updated**: 2026-05-09
