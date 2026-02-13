# CIFAR-10 Image Classifier

A convolutional neural network (CNN) built with PyTorch to classify images from the CIFAR-10 dataset into 10 categories. Developed as part of the *Machine Learning with PyTorch* course.

## Results

| Metric | Value |
|--------|-------|
| Test Accuracy | **92.4%** |
| Training Epochs | 50 |
| Minimum Required | 45% |
| Detectocorp Benchmark | 70% |

## Architecture

The model is a custom CNN with three convolutional blocks of increasing depth (64 → 128 → 256 channels), each consisting of two Conv2d layers with batch normalization, ReLU activation, max pooling, and dropout. A fully connected head (512 → 10) with batch normalization produces the final class predictions via log-softmax.

### Key Techniques

- **Batch Normalization** after every convolutional and first fully connected layer
- **Data Augmentation**: random horizontal flip, rotation (±10°), and random crop with padding
- **Regularization**: dropout (0.25 conv / 0.5 FC) and L2 weight decay (1e-4)
- **Cosine Decay LR Schedule** over 50 epochs with Adam optimizer
- **Normalization** using pre-computed CIFAR-10 channel-wise mean and standard deviation

### Note on CNN Choice

CNNs were not directly covered in the course material. I chose this architecture based on my professional experience, as convolutional networks are the natural fit for image classification tasks and allowed me to provide the best possible solution for this project.

## Environment

- **Platform**: Google Colab
- **GPU**: NVIDIA A100
- **Framework**: PyTorch + torchvision
- **Python**: 3.x

## Project Structure

```
├── CIFAR-10_Image_Classifier-STARTER.ipynb   # Main notebook
├── cifar10_model.pth                         # Saved model weights
├── rubric.md                                 # Project rubric
└── README.md
```

## Usage

1. Open the notebook in Google Colab or Jupyter
2. Run all cells sequentially — the dataset downloads automatically
3. Training takes ~50 epochs; the trained weights are saved to `cifar10_model.pth`

## License

This project was developed for educational purposes as part of the Udacity AI Programming with Python Nanodegree.
