# Glacier Debris Segmentation Using Prithvi EO 2.0 and UPerNet

## 📌 Project Overview

This project focuses on semantic segmentation of debris-covered glaciers using multispectral satellite imagery and a pretrained geospatial foundation model.

It integrates the **Prithvi EO 2.0 (600M) encoder** with a **UPerNet-style decoder** to perform pixel-level binary segmentation of glacier debris regions.

The project explores the application of large-scale geospatial foundation models in Earth observation and remote sensing image analysis.

## 🎯 Objectives

- Analyze multispectral satellite imagery for glacier debris identification.
- Leverage pretrained geospatial representations for feature extraction.
- Develop a pixel-level binary segmentation pipeline.
- Evaluate model performance using standard segmentation metrics.
- Visualize predictions and compare them with ground-truth masks.

## 🧠 Model Architecture

| Component | Configuration |
|---|---|
| Encoder | Prithvi EO 2.0 (600M) |
| Decoder | UPerNet-style decoder |
| Task | Binary Semantic Segmentation |
| Input Resolution | 448 × 448 pixels |
| Input Data | Multispectral Satellite Imagery |

The Prithvi encoder extracts spatial and spectral features from satellite imagery. These features are processed by the UPerNet-style decoder to generate pixel-wise segmentation masks.

## 📂 Dataset

The dataset consists of satellite images and their corresponding segmentation masks, organized into training, validation, and testing splits.

| Dataset Split | Image-Mask Pairs |
|---|---:|
| Training | 1,496 |
| Validation | 186 |
| Testing | 194 |
| **Total** | **1,876** |

*Dataset counts are based on notebook inspection outputs.*

The dataset is hosted externally and is not included in this repository.

**[Download Glacier Debris Segmentation Dataset](https://drive.google.com/file/d/1Q5OT3QVmBi7u7Pm5XQFKL6v5ujUNWdws/view?usp=sharing)**

## ⚙️ Methodology

The project follows this workflow:

1. Dataset preparation and inspection.
2. Loading the pretrained Prithvi EO 2.0 encoder.
3. Integrating the encoder with a UPerNet-style decoder.
4. Preprocessing multispectral satellite images and segmentation masks.
5. Training and validating the segmentation model.
6. Resuming training from a previously saved checkpoint.
7. Evaluating the trained model on the test dataset.
8. Analyzing segmentation performance using evaluation metrics.

## 🏋️ Training Details

Training was resumed from a previously saved model checkpoint.

| Parameter | Details |
|---|---|
| Configured Epochs | 30 |
| Last Completed Epoch | 28 |
| Training Strategy | Checkpoint-based resumed training |
| Model | Prithvi EO 2.0 + UPerNet-style decoder |

### Model Checkpoints

- [Previous Training Checkpoint](https://drive.google.com/file/d/1CTMlVl6DgmW1LQzZ_EemDfsu1vvBVD8I/view?usp=sharing)
- [Latest Checkpoint – After Epoch 28](https://drive.google.com/file/d/12_KmrrUmz1ni003jRFfdBAW06-TjONaP/view?usp=sharing)

## 📊 Evaluation Results

The following results were obtained during model evaluation:

| Metric | Result |
|---|---:|
| Background IoU | 0.894608 |
| Debris IoU | 0.587007 |
| Mean IoU (mIoU) | **0.740808** |
| Precision | 0.805986 |
| Recall | 0.683602 |
| F1-score | 0.739766 |

### Confusion Matrix

| Metric | Pixel Count |
|---|---:|
| True Positives (TP) | 5,072,752 |
| True Negatives (TN) | 30,294,855 |
| False Positives (FP) | 1,221,095 |
| False Negatives (FN) | 2,347,874 |

### Understanding the Evaluation Metrics

- **Intersection over Union (IoU):** Measures the overlap between predicted and actual segmentation regions.
- **Mean IoU (mIoU):** Calculates the average IoU across segmentation classes.
- **Precision:** Measures how many predicted debris pixels are actually debris.
- **Recall:** Measures how many actual debris pixels are correctly identified.
- **F1-score:** Represents the harmonic mean of precision and recall.

## 🛠️ Tools and Technologies

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Geospatial Foundation Model:** Prithvi EO 2.0
- **Segmentation Architecture:** UPerNet-style decoder
- **Geospatial Processing:** Rasterio
- **Data Processing:** NumPy
- **Visualization:** Matplotlib
- **Development Environment:** Jupyter Notebook, Google Colab

## 📁 Repository Structure

```text
glacier-debris-segmentation/
│
├── prithvi(test_train).ipynb
└── README.md
```

The repository currently includes the model training and testing notebook along with project documentation.

## 🚀 How to Run

1. Clone or download the repository.
2. Open the notebook using Google Colab or a compatible Jupyter environment.
3. Configure the dataset paths according to your environment.
4. Install the required Python dependencies.
5. Configure access to the pretrained Prithvi model weights.
6. Download the required training checkpoints if needed.
7. Execute the notebook cells in the appropriate order.

**Note:** Reproducing the experiments requires access to the external dataset, pretrained model weights, and referenced checkpoints.

### Google Colab Notebook

**[Open Training and Testing Notebook](https://colab.research.google.com/drive/1IKYfpIg3R5YoZUectrzNoR60LeSFom6A?usp=sharing)**

## 🌍 Potential Applications

- Glacier surface monitoring using satellite imagery.
- Identification and mapping of debris-covered glacier regions.
- Earth observation and remote sensing research.
- Exploring foundation models for geospatial image segmentation.

## 🙌 Acknowledgements

This project builds upon **Prithvi EO 2.0**, a geospatial foundation model developed through collaboration between IBM and NASA.

We acknowledge the researchers and developers who contributed to the model and the underlying Earth observation resources.

## 📝 Project Note

This is a collaborative research project exploring foundation-model-based semantic segmentation for glacier debris analysis. The repository documents the model architecture, experimental workflow, training configuration, and evaluation results.

Further improvements may include additional visualization outputs, model comparisons, and enhanced experiment reproducibility.

---

**Glacier Debris Segmentation | Geospatial AI | Earth Observation | Deep Learning**