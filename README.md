# Smart Mirror for Skin Lesion Analysis

**A research and educational machine learning project using computer vision and sequence modeling to explore skin-lesion image analysis.**

## Project Overview

This project explores the use of deep learning techniques to analyze dermoscopic images and investigate patterns in skin-lesion data.

The project uses the **ISIC 2020 Challenge Dataset** and includes data preprocessing, exploratory data analysis (EDA), image feature extraction, and machine learning experiments involving convolutional neural networks and sequence modeling.

The notebooks explore MobileNet and ResNet50-based approaches, alongside LSTM modeling, to investigate whether image features and grouped observations can support skin-lesion classification research.

> **Project status:** Research and educational prototype. This repository does not contain a completed or clinically validated diagnostic device.

## Objectives

- Explore and preprocess dermoscopic image data.
- Investigate duplicate records and patient-level observations.
- Perform exploratory data analysis on lesion metadata.
- Extract image features using pretrained deep learning models.
- Experiment with CNN-based feature extraction and LSTM sequence modeling.
- Evaluate model behavior and identify opportunities for improvement.

## Dataset

This project uses the **ISIC 2020 Challenge Dataset**.

Dataset information:
- Dataset: ISIC 2020 Challenge
- Source: International Skin Imaging Collaboration (ISIC)
- DOI: https://doi.org/10.34970/2020-ds01
- Dataset research publication: https://www.nature.com/articles/s41597-021-00815-z

The dataset includes dermoscopic images and associated metadata, including patient identifiers, anatomical-site information, age estimates, and lesion labels.

**Important:** The image dataset is not included in this repository because of its size. Download the dataset separately and organize the files as described in the setup section.

## Repository Contents

| File | Description |
|---|---|
| `README.md` | Project documentation |
| `EDA Preprocessing Assignment.pdf` | Supporting preprocessing and analysis document |
| `ISIC_2020_Training_Duplicates.csv` | Duplicate-record information |
| `ISIC_2020_Training_GroundTruth_v2.csv` | Dataset labels and metadata |
| `metadata_filtered.csv` | Filtered metadata produced during preprocessing |
| `Smart Mirror preprocessing_eda.ipynb` | Exploratory data analysis and preprocessing |
| `mobile_net_model.ipynb` | MobileNet-based image feature extraction and modeling |
| `lstm_model.ipynb` | ResNet50 and LSTM modeling experiments |

## Methodology

### 1. Data preprocessing and exploratory analysis

The preprocessing notebook examines the ISIC metadata and performs operations including:

- Loading the ground-truth and duplicate-record CSV files.
- Removing identified duplicate records.
- Grouping observations by patient and anatomical site.
- Examining records with multiple age estimates.
- Investigating the presence of both benign and malignant labels within patient and anatomical-site groups.
- Exporting filtered metadata for subsequent modeling.

The current notebook output reports **204 unique patients** with benign and malignant observations at the same anatomical site. An earlier README figure of 216 differs from this output and should not be treated as verified until the analysis is reconciled.

The notebook uses `age_approx` to organize observations. It does not establish verified visit dates or prove that an individual lesion transformed from benign to malignant.

### 2. MobileNet-based modeling

The MobileNet notebook explores transfer learning using a pretrained MobileNet architecture.

The workflow includes:
- Loading image data and filtered metadata.
- Extracting image representations using pretrained MobileNet.
- Organizing observations into grouped sequences.
- Experimenting with class balancing.
- Training and evaluating a classification model.

### 3. ResNet50 and LSTM modeling

The second modeling notebook explores ResNet50 feature extraction and LSTM-based sequence modeling.

ResNet50 is used to generate image feature representations, while the LSTM architecture is used to explore relationships among grouped observations.

These experiments are exploratory. The current evaluation procedure requires correction before the results can be interpreted as reliable estimates of model generalization.

## Model Evaluation and Current Limitations

The existing notebooks contain experimental training and evaluation outputs. However, the current workflow has methodological limitations:

- The test set is passed as validation data during training.
- Sequences are randomly split rather than separated by patient.
- The class-balancing implementation does not fully follow its documented 60/40 target.
- Training performance is substantially higher than some validation results, suggesting overfitting.

For these reasons, the existing accuracy, precision, and recall outputs are not presented as validated performance claims.

A more rigorous evaluation should include patient-level data separation, a distinct validation set, an untouched test set, and a documented class-balancing strategy.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- MobileNet
- ResNet50
- LSTM
- Computer Vision
- Deep Learning
- Exploratory Data Analysis
- Transfer Learning

## Setup and Reproduction

### Requirements

Install the main Python libraries:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn jupyter
```

### Dataset setup

1. Clone this repository:

```bash
git clone https://github.com/DeskoSun/NnamdiOkeke-Team_7_Final_Project_AAI-590.git
```

2. Download the ISIC 2020 image dataset from:

https://isic-challenge-data.s3.amazonaws.com/2020/ISIC_2020_Training_JPEG.zip

3. Extract the downloaded images into the directory expected by the notebooks.

4. Create a `data` directory in the project root.

5. Place the required CSV files and filtered metadata in the `data` directory. The modeling notebooks expect the filtered metadata at `data/metadata_filtered.csv` and image files under `data/train/`.

6. Open the notebooks using Jupyter:

```bash
jupyter notebook
```

**Reproducibility note:** The current repository stores some CSV files at the root, while the notebooks expect files under `data/`. The directory structure must be aligned before the notebooks can run without path changes.

## Current Project Status

This repository contains:
- Dataset metadata and preprocessing work.
- Exploratory data analysis.
- MobileNet modeling experiments.
- ResNet50 and LSTM modeling experiments.

Further work is needed to improve reproducibility, correct the evaluation methodology, document model configurations, and establish reliable performance measurements.

## Future Improvements

- Implement patient-level train, validation, and test separation.
- Correct the validation and test evaluation workflow.
- Revisit class balancing and document the final sampling strategy.
- Add a requirements file and reproducible setup instructions.
- Improve model evaluation using appropriate classification metrics.
- Document model architecture and experimental configurations.
- Explore a user-facing demonstration after model evaluation is improved.

## Disclaimer

This project is intended for educational and research purposes only. It is not a medical device, is not clinically validated, and must not be used to diagnose skin cancer or guide medical decisions. Any clinical application would require extensive validation, regulatory review, and appropriate medical oversight.

## Author

**Nnamdi Okeke**

M.S. Applied Artificial Intelligence

GitHub: https://github.com/DeskoSun
