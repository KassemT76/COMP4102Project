# Cavity Detection in Dental X-rays

This project compares three models for pixel-level cavity detection in panoramic dental X-rays:

- U-Net with a VGG16 encoder (`vgg16_bn`)
- U-Net with a ResNet34 encoder
- SegFormer with a MiT-B2 encoder

We used the DC1000 dataset, with 2,389 training crops, 30 full panoramas for validation and 100 full panoramas for testing. All three models start with ImageNet-pretrained encoders and are trained for 6,000 steps.

## Setup

Use Python 3.11 or later. Extract the submission ZIP, then create a virtual environment and install the packages from that folder:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name cavity-detection --display-name "Cavity Detection"
```

These commands are for Windows. On macOS or Linux, use `.venv/bin/python` instead of `.\.venv\Scripts\python.exe`.

For GPU training, install a CUDA build of PyTorch that works with your GPU and driver. The [PyTorch installation page](https://pytorch.org/get-started/locally/) has the commands for this.

## Dataset

Download our [DC1000 dataset copy](https://files.kassemtaha.com/public/share/v4E-__a_Z-G2s81hJxeIQw) and extract it beside the notebook. The folders used by the code should look like this:

```text
DC1000_dataset/
└── data/
    ├── train/
    │   ├── images/
    │   └── labels/
    ├── org_train_dataset/
    │   ├── images/
    │   └── labels_clean/
    └── org_test_dataset/
        ├── images/
        └── labels/
```

Update `DATA_ROOT` in the notebook if the dataset is stored somewhere else. The dataset is also linked in the authors' [MLUA repository](https://github.com/Zzz512/MLUA#dc1000-dataset-download).

## Running the notebook

1. Open `cavity_detection.ipynb` in VS Code.
2. Select the **Cavity Detection** Python kernel.
3. Check `DATA_ROOT` and leave `SMOKE_TEST = False` for the full experiment.
4. Run the cells from top to bottom.

The notebook installs its remaining packages with pip and uses CUDA automatically when available. The first run also downloads the pretrained encoder weights. For a quick check, `SMOKE_TEST = True` reduces training to 20 steps and uses smaller validation and test sets.

## Report

The final report PDF is included in the submission ZIP and contains the experiments, figures, results and discussion.
