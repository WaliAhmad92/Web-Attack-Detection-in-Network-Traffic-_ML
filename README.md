ML-Project-Web-Detection-Attack
Supervised ML benchmarking pipeline on CICIDS2017 flow telemetry for multi-class web attack detection (Brute Force, XSS, SQL Injection), complete with serialized artifacts, Jupyter notebook, report, and presentation.

Comparative Analysis of Machine Learning Models for Web Attack Detection in Network Traffic
Course: Introduction to Machine Learning | Institution: The University of Lahore (Department of Computer Science)
Authors: Muhammad Salman (70150243) & Wali Ahmad (70151940)
Instructor: Dr. Mudassir Ahmed Bajwa

Overview
Web-facing applications are continuously exposed to automated scanning and exploitation attempts. Traditional signature-based intrusion detection systems struggle against payload obfuscation, encryption, or unseen attack variants. This project benchmarks supervised machine learning models on flow-level network telemetry from the CICIDS2017 dataset to classify normal traffic and web attacks without relying on deep payload inspection.

Target Classes
BENIGN (~98.8% of flows)
Web Attack – Brute Force
Web Attack – XSS
Web Attack – SQL Injection
Repository Structure
├── Ml-source-code.ipynb                              # Jupyter Notebook containing EDA, preprocessing, training, and evaluation
├── Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv  # CICIDS2017 flow-level dataset
├── feature_scaler.pkl                                # Fitted feature scaler artifact (trained on training split only)
├── label_encoder.pkl                                 # Fitted label encoder for target classes (0–3)
├── web_attack_best_model.pkl                         # Saved best-performing classification model
├── requirements.txt                                  # Python dependencies
├── Report.docx                                       # Complete project report
├── Web Attack Detection in Network Traffic ...pdf    # Project report / similarity documentation
├── Web Attack Detection in Network Traffic-1.pdf     # Additional report / similarity PDF
├── Machine Learning Project Presentation.pptx          # Project presentation slides
├── dataset_information.txt                           # Dataset notes and metadata
├── ml project.txt                                    # Project notes
└── project_links.txt                                 # Reference and submission links
