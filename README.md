# Mini-Torch

A minimal deep learning library built from scratch for educational purposes. This project aims to understand the internal workings of PyTorch by implementing core components including tensors, autograd, and neural network layers.

## Project Goals

- Understand automatic differentiation and computational graphs
- Learn how tensors work under the hood
- Explore Python-C++ interoperability (pybind11)
- Build neural network primitives from scratch
- Eventually add CUDA support for GPU acceleration

## Roadmap

### Phase 1: Pure Python Implementation

- [ ] Tensor class with basic operations
- [ ] Automatic differentiation engine
- [ ] Computational graph construction
- [ ] Backward pass implementation

### Phase 2: C++ Backend

- [ ] Move tensor operations to C++
- [ ] Integrate using pybind11
- [ ] Optimize core operations

### Phase 3: Advanced Features

- [ ] Neural network layers (Linear, Conv2d, etc.)
- [ ] Optimization algorithms (SGD, Adam)
- [ ] CUDA kernels for GPU support

## Setup

```bash
# Install dependencies
uv sync

# Run tests
uv run pytest

# Install with visualization tools
uv sync --extra viz
```

## Learning Resources

This project follows PyTorch's architecture. Key concepts to understand:

- Computational graphs and reverse-mode automatic differentiation
- Tensor operations and broadcasting
- Gradient accumulation and backpropagation

---

_Built as a learning exercise for fun and nothing else_
