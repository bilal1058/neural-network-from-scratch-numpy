# Neural Network from Scratch — NumPy Only

A fully functional neural network built from scratch using only NumPy.
No PyTorch. No TensorFlow. No shortcuts.

## What This Covers

- Forward pass (manual matrix multiplication)
- Backpropagation (manual gradient computation)
- Mini-batch gradient descent
- ReLU / Sigmoid activation functions
- Cross-entropy loss
- Trained and evaluated on MNIST dataset

## Results

| Dataset | Accuracy |
|---------|----------|
| Train   | ~95%+    |
| Test    | ~95%+    |

## Why I Built This

Most people jump straight to PyTorch and treat `loss.backward()` 
as magic. I wanted to understand what actually happens under the hood 
before touching any framework.

After this I studied Andrej Karpathy's micrograd and implemented 
a scalar-level autograd engine from scratch. This MNIST project 
is the direct application of those concepts at matrix level.

## Stack

- Python 3
- NumPy
- Matplotlib (for visualizations)

## How to Run

```bash
git clone https://github.com/bilal1058/neural-network-from-scratch-numpy
cd neural-network-from-scratch-numpy
pip install numpy matplotlib
jupyter notebook mnist_numpy.ipynb
```
