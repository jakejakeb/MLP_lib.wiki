# Neural Network with Matrix Library

## Overview

This code implements a simple neural network using the previously defined `Mat2D` matrix library. It includes a namespace `MLP` that contains utility functions and a `NeuralNet` class for constructing and training the neural network. Additionally, it provides a `Controller` class for managing the training and testing process.

## Namespace `MLP`

The `MLP` namespace contains several utility functions and the `NeuralNet` class.

### Utility Functions

- `Sigmoid`: Computes the sigmoid function for a given input.
- `DSigmoid`: Computes the derivative of the sigmoid function for a given input.
- `getFileSize`: Returns the number of lines in a file.
- `oneHot`: Converts a vector to a one-hot encoded vector.
- `round`: Rounds the elements of a vector to either 0 or 1.

### NeuralNet Class

The `NeuralNet` class represents a neural network with the following attributes and methods:

#### Attributes

- `_trainData`: Pair of vectors containing input and output training data.
- `_topology`: Vector representing the network topology.
- `_weightMat`: Vector of weight matrices.
- `_valueMat`: Vector of value matrices.
- `_biasMat`: Vector of bias matrices.
- `_learningRate`: Learning rate for training.

#### Methods

- **Constructor**: Initializes the network with a given topology and learning rate.
- **feedForword**: Feeds input through the network and computes the output.
- **backPropagate**: Performs backpropagation to adjust weights and biases.
- **getPredictions**: Returns the network's predictions.
- **meanSquaredError**: Computes the mean squared error between predictions and targets.
- **importWB**: Imports weights and biases from a file.
- **importTrainData**: Imports training data from a file.
- **exportWB**: Exports weights and biases to a file.

## Controller Class

The `Controller` class manages the training and testing process of the neural network.

### Attributes

- `WB_path`: Path to the file for importing/exporting weights and biases.
- `traindata_importPath`: Path to the file for importing training data.
- `nn`: Instance of the `NeuralNet` class.

### Methods

- **Constructor**: Initializes the controller with a given topology and learning rate, and starts a thread for the `start` method.
- **testNetwork**: Tests the network with a given set of test data.
- **trainNetwork**: Trains the network with given inputs, target outputs, number of iterations, and input file path.
- **start**: Starts the interactive command line interface for training, testing, importing, and exporting.

## Example Usage

### Compilation

To compile the code, ensure you have included the matrix library and the neural network implementation. You can then compile with a command like:
```sh
g++ -o neural_net main.cpp
