<p align="center">
  <img src="https://pytorch.org/assets/images/pytorch-logo.png" alt="PyTorch Logo" width="350"/>
</p>

# PyTorch Learning Repository

A collection of hands-on Jupyter notebooks covering the fundamentals of PyTorch — from tensor basics and autograd to building a complete training pipeline.

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `01_tensors_in_pytorch.ipynb` | Introduction to tensors in PyTorch. Covers creating tensors, tensor shapes, data types, mathematical/element-wise operations, reduction operations, matrix multiplication, comparison operations, special functions, in-place operations, copying tensors, GPU operations, reshaping, and interop with NumPy. |
| `02_pytorch_autograd.ipynb` | Introduction to PyTorch's automatic differentiation engine. Includes a neural network differentiation example, using `autograd` for computing gradients, clearing gradients, and disabling gradient tracking. |
| `03_pytorch_training_pipeline.ipynb` | A complete end-to-end model training walkthrough. Covers train-test split, feature scaling, label encoding, converting NumPy arrays to PyTorch tensors, defining a model, key training parameters, running the training loop, and evaluation. |
| `04_pytorch_nn_module.ipynb` | Working with PyTorch's `nn.Module` — building both a simple straightforward neural network and a complex network with hidden layers. |
| `05_pytorch_training_pipeline_with_nn_module.ipynb` | A full training pipeline using `nn.Module` — train-test split, scaling, label encoding, tensor conversion, model definition, key parameters, the training loop, and evaluation. |
| `06_dataset_and_dataloader_demo.ipynb` | Demo of PyTorch's `Dataset` and `DataLoader` — creating a custom dataset class from tensors and loading data in shuffled mini-batches. |
| `07_pytorch_training_pipeline_using_dataset_and_dataloader.ipynb` | A full training pipeline built on `Dataset` and `DataLoader` — train-test split, scaling, label encoding, tensor conversion, model definition, batched data loading, the training loop, and evaluation. |
| `08_ann_fashion_mnist_pytorch.ipynb` | An artificial neural network for Fashion-MNIST classification — data loading and visualization, a custom `Dataset`/`DataLoader` setup, an `nn.Module` model, training, and evaluation. |
| `09_ann_fashion_mnist_pytorch_gpu.ipynb` | The Fashion-MNIST ANN rebuilt for GPU training — device selection (`cuda`/`cpu`), custom `Dataset`/`DataLoader`, `nn.Module` model, training, and evaluation on GPU. |
| `10_ann_fashion_mnist_pytorch_gpu_optimized.ipynb` | An optimized GPU version of the Fashion-MNIST ANN — adds `BatchNorm`, `Dropout`, and L2 weight decay for better generalization, with `pin_memory` for faster host-to-GPU transfers. |
| `11_ann_fashion_mnist_pytorch_gpu_optimized_optuna.ipynb` | Hyperparameter tuning of the Fashion-MNIST ANN with Optuna, done in two rounds — round 1 tunes only the number of hidden layers and neurons per layer, round 2 tunes all parameters (layers, neurons, learning rate, dropout, batch size, optimizer). |
| `12_cnn_fashion_mnist_pytorch_gpu.ipynb` | A CNN for Fashion-MNIST on GPU — convolutional feature extractor (Conv2d + BatchNorm + ReLU + MaxPool) with a classifier head, custom `Dataset`/`DataLoader`, training, and evaluation. |
| `13_transfer_learning_fashion_mnist_pytorch_gpu.ipynb` | Transfer learning on Fashion-MNIST using a pretrained VGG16 — freezing the convolutional backbone, replacing the classifier, applying custom transforms, and fine-tuning on GPU. |
| `14_pytorch_rnn_based_qa_system.ipynb` | A simple RNN-based question-answering system — text tokenization and vocab building, a `QADataset` with `DataLoader`, training a `SimpleRNN` model, and a `predict` helper for inference. |
| `15_pytorch_lstm_based_next_word_predictor.ipynb` | An LSTM-based next-word predictor — text tokenization with NLTK, vocabulary building, padded training sequences, an `LSTMModel`, training on GPU, and text prediction. |
| `.gitignore` | Git ignore rules to keep the repository clean (e.g., checkpoints, cache files). |

## 🛠️ Requirements

- Python 3.x
- PyTorch (+ torchvision)
- Jupyter Notebook / JupyterLab
- NumPy, Pandas, Matplotlib
- scikit-learn
- NLTK
- Optuna

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn nltk optuna jupyter
```

## 🚀 Getting Started

```bash
git clone https://github.com/Hardik180704/Pytorch.git
cd Pytorch
jupyter notebook
```

Then open the notebooks in order (01 → 15) for a structured learning path.

## 🗺️ Learning Roadmap

The notebooks form a progressive learning path:

1. **Foundations** (01–02) — Tensors and autograd
2. **Model Building** (04, 06) — `nn.Module`, custom `Dataset` and `DataLoader`
3. **Training Pipelines** (03, 05, 07) — From scratch → with `nn.Module` → with `DataLoader`
4. **Real Project: Fashion-MNIST** (08–11) — ANN on CPU → GPU → optimized → hyperparameter-tuned with Optuna
5. **Deep Learning Architectures** (12–15) — CNNs, transfer learning with VGG16, RNNs, and LSTMs

## 📌 Status

✅ **Completed** — This repository is finalized and covers a full beginner-to-intermediate PyTorch journey.

---

<div align="center">

**⭐ Star this repo if it helped you learn PyTorch!**

Made with ❤️ and PyTorch

[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)]
[![Jupyter](https://img.shields.io/badge/Jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)]

[⬆ Back to Top](#pytorch-learning-repository)

</div>
