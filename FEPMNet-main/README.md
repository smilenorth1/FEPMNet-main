### 📖 Frequency-Enhanced Patch Matching Network for efficient Infrared Image Super-Resolution

---
<p align="center">
  <img width="800" src="./figs/framework.jpg">
</p>

*Overall architecture of the proposed FEPMNet. This network comprises a shallow feature extraction layer, a series of cascaded matching-guided interaction blocks (CMGIBs) and an upsampler module. CMGIB consists of patch division, a frequency-guided patch similarity retrieval (FPSR), three attention structures and a \(3\times 3\) convolutional layer.*

## 🔧 Requirements and Installation
> - Python 3.8, PyTorch >= 1.11
> - BasicSR 1.4.2
> - GPU: NVIDIA RTX 3090
> - Platforms: Ubuntu 20.04, cuda-11.3 or higher

### Installation
```
# Clone the repo
git clone https://github.com/smilenorth1/FEPMNet-main.git
# Install dependent packages
cd FEPMNet-main
pip install -r requirements.txt
# Install BasicSR
python setup.py develop
```
You can also refer to this [INSTALL.md](https://github.com/XPixelGroup/BasicSR/blob/master/docs/INSTALL.md) for installation

## Dataset Information
### Training Dataset
- **CVC‑09‑1K**: Derived from CVC‑09 FIR Sequence Pedestrian Dataset, containing 1000 infrared images with resolution 640×480 for network training. 
  - Reference: Kyaw, H., & Hogg, D. (2016). Adapting pedestrian detectors to new domains: A comprehensive review. *Engineering Applications of Artificial Intelligence*.
  - The training daraset can be obtained from https://opendatalab.org.cn/OpenDataLab/CVC-09/tree/main.

### Testing Datasets
We evaluate model performance on five public infrared benchmark datasets: resultsA, resultsC, M3FD, IR700, FLIR ADAS (2022).
1. resultsA & resultsC: Public infrared test sets, see Liu et al.(2018), Bai et al.(2024).
2. M3FD: Multi‑modal infrared‑visible detection benchmark, Liu et al.(2022).
3. IR700: Infrared super‑resolution test dataset, Zou et al.(2021).
4. FLIR ADAS (2022): Public automotive thermal infrared dataset.

### Data Preprocessing
1. Generate low-resolution (LR) training samples by bicubic down-sampling from original high-resolution (HR) infrared images.
2. Randomly crop 64×64 image patches from LR-HR image pairs during training.
3. Data augmentation: random horizontal flip, random rotation.

## Code Information
This repository contains the official PyTorch implementation of FEPMNet.
- Framework: Built on BasicSR 1.4.2 open‑source image restoration toolbox.
- Core modules implementation: CMGIB, patch division, FPSR, attention structures.
- Included files: training configuration files, test configuration files, network definition scripts, dataset preprocessing & reproduction scripts.
- Pretrained weights for ×2 and ×4 infrared super‑resolution are provided.

## Usage Instructions

### 1. Prepare Datasets
1. Download training dataset CVC-09-1K and put it under `./datasets/train/`
2. Download test datasets and place them under `./datasets/test/`
3. Modify dataset path parameters in corresponding `.yml` config files under `options/train/` and `options/test/`.

### 2. Model Weights
The pretrained model weights results are downloaded and stored under `./experiments/pretrained_models/`.

### 3. Training
Run the following commands for training:
```
# Train FEPMNet for x2 infrared image super-resolution
python basicsr/train.py -opt options/train/train_FEPMNet_x2.yml
# Train FEPMNet for x4 infrared image super-resolution
python basicsr/train.py -opt options/train/train_FEPMNet_x4.yml
```
### 4. Testing
Run the following commands for testing:
```
# Test FEPMNet for x2 infrared image super-resolution
python basicsr/test.py -opt options/test/test_FEPMNet_x2.yml
# Test FEPMNet for x4 infrared image super-resolution
python basicsr/test.py -opt options/test/test_FEPMNet_x4.yml
```
- Output reconstruction results will be saved in `./results/` directory.

## Citation
If you find this work useful for your research, please cite our paper:
```
@article{liufepmet2026,
  title={Frequency-Enhanced Patch Matching Network for efficient Infrared Image Super-Resolution},
  author={Zepeng Liu, Guliaisarehan Maisaidi, Yizong Wang, Xin Zhang, Guodong Zhang, Ruimin Qi},
  journal={Entropy},
  year={2026}
}
 ```
Please also cite related datasets and BasicSR toolbox as mentioned in the manuscript.

## License
This project is open‑source under **MIT License**.
> See the `LICENSE` file for full license terms.

## 📧 Contact
If you have any questions, please feel free to reach me out at 2019089@xjit.edu.cn.

## 🤗 Acknowledgement
This code is based on [BasicSR](https://github.com/XPixelGroup/BasicSR) toolbox. Thanks for the awesome work.
