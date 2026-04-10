# Ultrasound Object Detection

> **Note:** This is a **small weekend project** made purely out of curiosity. It is not a finished product and uses simplified, non-optimal methods and algorithms for educational purposes only.

## Overview
This Jupyter Notebook simulates a basic ultrasonic receiver array. It demonstrates a complete signal processing pipeline:
1. **Signal Generation & Propagation:** Generates a probing signal and simulates reflections from predefined targets, modeling acoustic attenuation and environmental noise.
2. **Echo Detection:** Identifies signal arrival times using a power threshold detector.
3. **Phase Analysis:** Calculates phase differences between adjacent receivers using the Hilbert transform to estimate target angles.
4. **Object Mapping:** Reconstructs a 2D map of detected objects and visualizes it alongside the ground truth.

## Requirements
- Python `3.8+`
- `numpy`
- `matplotlib`
- `scipy`
- Jupyter Notebook / JupyterLab / VS Code

## How to Run
1. Install required dependencies
```bash
pip install numpy matplotlib scipy jupyter
```
2. Launch the notebook
```bash
jupyter notebook main.ipynb
```