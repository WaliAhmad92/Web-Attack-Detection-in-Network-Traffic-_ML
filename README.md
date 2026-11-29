
# Comparative Analysis of Machine Learning Models for Web Attack Detection in Network Traffic

<p align="center">
  <strong>Introduction to Machine Learning – Semester Project</strong><br>
  The University of Lahore<br>
  Department of Computer Science
</p>

---

## Project Information

| Detail | Information |
|---|---|
| **Course** | Introduction to Machine Learning |
| **Institution** | The University of Lahore |
| **Department** | Computer Science |
| **Instructor** | Dr. Mudassir Ahmed Bajwa |
| **Author 1** | Muhammad Salman (70150243) |
| **Author 2** | Wali Ahmad (70151940) |

---

## Project Overview

Web-facing applications are continuously exposed to automated scanning, unauthorized access attempts, and exploitation activities. Traditional signature-based Intrusion Detection Systems (IDS) often struggle to identify sophisticated attacks involving payload obfuscation, encryption, and previously unseen attack variations.

This project presents a comparative analysis of supervised Machine Learning models for detecting web-based attacks using flow-level network traffic data from the **CICIDS2017 dataset**.

The primary objective is to distinguish legitimate network traffic from malicious web attacks by analyzing network flow features without relying on deep packet payload inspection.

## Target Classes

The classification task focuses on four traffic categories:

- **BENIGN:** Normal and legitimate network traffic.
- **Web Attack – Brute Force:** Attempts to gain unauthorized access through repeated login attempts.
- **Web Attack – XSS:** Cross-Site Scripting attacks.
- **Web Attack – SQL Injection:** Attempts to manipulate database queries through malicious SQL statements.

**Dataset Distribution:** Approximately 98.8% of the network flows belong to the BENIGN class, making class imbalance an important consideration during model training and evaluation.

---

## Dataset

**Dataset Name:** CICIDS2017

**Selected File:**
`Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`

The dataset contains flow-level network traffic information, including statistical and behavioral features used to identify normal and malicious activities.

---

## Project Workflow

The project follows these major Machine Learning stages:

1. **Data Loading:** Importing the CICIDS2017 dataset.
2. **Exploratory Data Analysis (EDA):** Understanding dataset structure, distributions, and class imbalance.
3. **Data Preprocessing:** Handling missing values, duplicate records, and data inconsistencies.
4. **Feature Preparation:** Selecting relevant features for model training.
5. **Label Encoding:** Converting categorical attack labels into numerical representations.
6. **Feature Scaling:** Normalizing numerical features using a fitted scaler.
7. **Train-Test Split:** Dividing the dataset into training and testing sets.
8. **Model Training:** Training supervised Machine Learning classification models.
9. **Model Evaluation:** Comparing model performance using appropriate evaluation metrics.
10. **Model Saving:** Exporting the trained model and preprocessing artifacts for future use.

---

## Repository Structure

```text
Web-Attack-Detection-ML/
│
├── Ml-source-code.ipynb
│
├── Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv
│
├── feature_scaler.pkl
├── label_encoder.pkl
├── web_attack_best_model.pkl
│
├── requirements.txt
│
├── Report.docx
├── Web Attack Detection in Network Traffic ...pdf
├── Web Attack Detection in Network Traffic-1.pdf
│
├── Machine Learning Project Presentation.pptx
│
├── dataset_information.txt
├── ml project.txt
├── project_links.txt
│
└── README.md
```

## Technologies and Libraries

The project uses Python and popular Machine Learning and Data Analysis libraries.

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Pickle

---

## Model Evaluation

The trained classification models are evaluated using the following performance metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness. |
| Precision | Measures how many predicted attacks are actually attacks. |
| Recall | Measures how many actual attacks are correctly detected. |
| F1-Score | Balances precision and recall. |
| Confusion Matrix | Shows correct and incorrect classifications. |

Because the dataset is highly imbalanced, accuracy alone is not sufficient to determine the effectiveness of a model. Precision, recall, and F1-score are also important for evaluating attack detection performance.

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd Web-Attack-Detection-ML
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open `Ml-source-code.ipynb` and execute the notebook cells sequentially.

---

## Saved Model Artifacts

The project includes the following serialized files:

| File | Description |
|---|---|
| `feature_scaler.pkl` | Fitted feature scaler used for preprocessing. |
| `label_encoder.pkl` | Encoder used to convert target labels into numerical values. |
| `web_attack_best_model.pkl` | Saved best-performing classification model. |

**Important:** The scaler and model should be used with the same feature order and preprocessing steps applied during training.

---

## Project Objectives

- Analyze network traffic using Machine Learning techniques.
- Identify malicious web traffic and distinguish it from benign traffic.
- Compare supervised classification models.
- Evaluate model performance using multiple classification metrics.
- Develop a reusable trained model for web attack detection.
- Explore the potential of Machine Learning in network security.

---

## Contributors

**Muhammad Salman**  
Student ID: 70150243

**Wali Ahmad**  
Student ID: 70151940

Department of Computer Science  
The University of Lahore

---

## Acknowledgment

We would like to express our gratitude to our instructor, **Dr. Mudassir Ahmed Bajwa**, for his guidance and support throughout this Introduction to Machine Learning project.

We also acknowledge the creators of the CICIDS2017 dataset for providing valuable network traffic data for cybersecurity research.

---

## Disclaimer

This project is developed for academic and educational purposes as part of the Introduction to Machine Learning course. It demonstrates the application of supervised Machine Learning techniques to network traffic classification and web attack detection.
