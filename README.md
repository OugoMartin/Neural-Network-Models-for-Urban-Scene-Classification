# Neural Network Models for Urban Scene Classification

## Overview
This project explores neural-network approaches for classifying urban-scene images. It demonstrates an end-to-end computer-vision workflow using PyTorch and torchvision, including image preprocessing, dataset loading, train/validation/test splitting, convolutional neural-network modeling, ResNet18 experimentation, model training, and accuracy-based evaluation.

## Problem Statement
Image classification is a core computer-vision task with applications in intelligent transportation, mapping, robotics, monitoring, and automated scene understanding. This project investigates how neural networks can learn visual patterns that distinguish different categories of urban environments.

## Dataset
The code is designed to work with an urban-scene subset organized in class-specific folders and loaded with torchvision's `ImageFolder` utility.

Images are resized and converted to tensors before training. The workflow also demonstrates normalization and separate training, validation, and test datasets.

## Technical Workflow
1. Load and preprocess image data with `torchvision.transforms`.
2. Resize images and convert them to tensors.
3. Split image data into training, validation, and test sets.
4. Build an initial convolutional neural network using PyTorch.
5. Experiment with a ResNet18 architecture adapted to the dataset's class count.
6. Train the model using cross-entropy loss and the Adam optimizer.
7. Evaluate classification performance on held-out test data.
8. Visualize model performance.

## Models Explored
### Custom CNN
The project defines a basic convolutional architecture with:
- 2D convolution
- Batch normalization
- ReLU activation
- Max pooling
- Fully connected classification layer

### ResNet18
The project also uses a ResNet18 model with its final classification layer modified to match the number of urban-scene classes.

## Training Configuration
- Framework: PyTorch
- Loss function: CrossEntropyLoss
- Optimizer: Adam
- Learning rate: 0.001
- Device selection: CUDA when available, otherwise CPU

## Evaluation
The code evaluates the trained model using classification accuracy on a held-out test set. Validation accuracy is also calculated during training to provide feedback on generalization.

No fixed benchmark accuracy is claimed in this README because performance depends on the exact dataset subset, split, training duration, and execution environment.

## Key Technical Concepts Demonstrated
- Computer vision
- Convolutional neural networks
- Transfer/deep-learning architecture experimentation
- Image preprocessing
- Dataset management
- Model training and validation
- GPU/CPU device handling
- Classification accuracy evaluation

## Limitations
The current project is an experimental learning implementation rather than a production-ready computer-vision system. Areas for improvement include:

- Train for additional epochs and record reproducible metrics.
- Add confusion matrices, precision, recall, and F1-score.
- Apply data augmentation to improve generalization.
- Use pretrained ResNet18 weights and compare transfer learning against training from scratch.
- Add deterministic random seeds and configuration files.
- Separate preprocessing, training, and evaluation into reusable modules.
- Add automated tests and dependency management.
- Document dataset source, licensing, class definitions, and setup instructions in greater detail.

## Future Enhancements
A stronger production-oriented version could expose model inference through an API, add experiment tracking, package the environment with Docker, and use CI/CD to run tests and validation automatically.

## Technologies
Python | PyTorch | torchvision | Matplotlib | CNN | ResNet18 | Computer Vision

## Repository Contents
- `neural_network_models_for_urban_scene_classification.py` — preprocessing, model development, training, validation, evaluation, and visualization.
- `README.md` — project documentation.

## Skills Demonstrated
Artificial Intelligence | Deep Learning | Neural Networks | Computer Vision | Python | PyTorch | Model Evaluation | Technical Problem Solving

## Author
**Martin Ngare**

This repository is part of my applied AI and machine-learning portfolio.