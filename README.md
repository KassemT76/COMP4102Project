# Cavity Detection in Dental X-rays

This project compares two U-Net models for pixel-level cavity detection in panoramic dental X-rays:

- U-Net with a randomly initialized ResNet-34 encoder
- U-Net with an ImageNet-pretrained ResNet-34 encoder

The models are trained with 10%, 25%, 50%, and 100% of the training data. The dataset is DC1000 (497 training and 100 test images). Because it has no official validation split, the notebook uses 15% of the training set for validation.

## Setup

From the project directory, create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter ipykernel
python -m ipykernel install --user --name cavity-detection --display-name "Cavity Detection"
```

## Dataset
!!TODO ADD DATASET TO REPO
Download and extract DC1000 so it has this structure:

```text
data/DC1000/
├── train/
│   ├── images/
│   └── masks/
└── test/
    ├── images/
    └── masks/
```

Update `DATA_ROOT` in the notebook if the dataset is stored elsewhere.

## Running the notebook

1. Open `cavity_detection.ipynb` in VS Code.
2. Select the **Cavity Detection** Python kernel.
3. Run every cell from top to bottom.

The notebook installs its remaining Python packages with pip. GPU acceleration is used automatically when CUDA is available. For a local GPU, make sure the PyTorch CUDA build is compatible with the installed driver.