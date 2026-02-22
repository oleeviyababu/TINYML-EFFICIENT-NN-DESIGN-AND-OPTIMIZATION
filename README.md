# Compact CNN for MCU Deployment (CIFAR-10)

This repository contains the complete pipeline for designing, training, and quantizing a compact Convolutional Neural Network (CNN) targeted for a microcontroller unit (MCU) with strict memory constraints (1 MB FLASH, CPU-only).

## Objective
To train a highly efficient CNN on the CIFAR-10 dataset, export it to ONNX, and perform INT8 Post-Training Quantization (Static and Dynamic). The goal is to keep the model footprint well under 500 KB while maintaining > 85% test accuracy.

## Repository Structure
* `Oleeviya_babu.ipynb`: The main Jupyter Notebook containing the model architecture, training loop, ONNX export, and quantization code.
* `oleeviya_babu_requirements.txt`: The exact Python dependencies required to run the pipeline.
* `README.md`: Setup instructions and project overview.

## Environment Setup
To evaluate this project, it is highly recommended to use a Python virtual environment (Python 3.12+).

1. Clone this repository to your local machine.
2. Install the required dependencies using the provided requirements file:
   ```bash
   pip install -r oleeviya_babu_requirements.txt
