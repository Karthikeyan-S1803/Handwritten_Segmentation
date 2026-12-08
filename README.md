<h2 align="center"><strong>HANDWRITTEN WORD SEGMENTATION</strong></h2>

<p align="center">
<img src="https://img.shields.io/badge/ARTIFICIAL%20INTELLIGENCE-DBEAFE?style=for-the-badge" />
<img src="https://img.shields.io/badge/COMPUTER%20VISION-FCE7F3?style=for-the-badge" />
<img src="https://img.shields.io/badge/KANNADA%20DOCUMENTS-DCFCE7?style=for-the-badge" />
</p>

<h2 align="center"><strong>Intelligent Word-Level Segmentation of Handwritten Kannada Documents</strong></h2>

<p align="center">
Exploring Vision Foundation Models for accurate and efficient handwritten Kannada text segmentation.
</p>

<p align="center">
<a href="#overview"><img src="https://img.shields.io/badge/PROJECT%20OVERVIEW-E0F2FE?style=for-the-badge" /></a>
<a href="#technologies"><img src="https://img.shields.io/badge/TECH%20STACK-DCFCE7?style=for-the-badge" /></a>
<a href="#comparison"><img src="https://img.shields.io/badge/MODEL%20COMPARISON-FCE7F3?style=for-the-badge" /></a>
<a href="#performance"><img src="https://img.shields.io/badge/RESULTS-F3E8FF?style=for-the-badge" /></a>
<a href="#workflow"><img src="https://img.shields.io/badge/WORKFLOW-FFF0E5?style=for-the-badge" /></a>
</p>

<h2 id="overview" align="center"><strong>📌 PROJECT OVERVIEW</strong></h2>

Handwritten Kannada word segmentation is challenging due to variations in handwriting styles, character structures, and word spacing.

This project presents a comparative analysis of three vision foundation models — Segment Anything Model 2 (SAM 2), Fast Segment Anything (FastSAM), and Mobile Segment Anything (MobileSAM) — for word-level segmentation of handwritten Kannada documents.

Based on comparative evaluation, SAM-2.1 Tiny was selected for domain-specific fine-tuning to improve segmentation accuracy, text localization, and bounding-box alignment.

<h2 id="technologies" align="center"><strong>🛠️ TECHNOLOGIES USED</strong></h2>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-273A8C?style=for-the-badge&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/SAM%202-E0F2FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/FastSAM-FCE7F3?style=for-the-badge" />
<img src="https://img.shields.io/badge/MobileSAM-DCFCE7?style=for-the-badge" />
<img src="https://img.shields.io/badge/SAM--2.1%20Tiny-F3E8FF?style=for-the-badge" />
</p>

Core Technologies:

Python
PyTorch
OpenCV
NumPy
Matplotlib
Vision Foundation Models
Image Processing and Segmentation

<h2 id="comparison" align="center"><strong> FOUNDATION MODEL COMPARISON</strong></h2>

Evaluated on 120 handwritten Kannada documents using segmentation components, reported character yield, and average inference time.

1. Segmented Components & Processing Time
Model	Components	Avg. Time / Document
FastSAM	7,458	10.00 s
MobileSAM	7,214	20.72 s
SAM 2	6,236	40.00 s
2. Reported Character Yield
Model	Character Yield
SAM 2	11,269
FastSAM	11,137
MobileSAM	6,742

Model Selection: SAM 2 was selected for further adaptation based on its reported character yield and visual segmentation outputs.

<h2 id="performance" align="center"><strong> FINE-TUNED MODEL PERFORMANCE</strong></h2>

SAM-2.1 Tiny | Test Samples: 1,143

<p align="center">
<img src="https://img.shields.io/badge/PIXEL%20ACCURACY-95.90%25-D1FAE5?style=for-the-badge" />
<img src="https://img.shields.io/badge/F1%20SCORE-94.22%25-DBEAFE?style=for-the-badge" />
<img src="https://img.shields.io/badge/PIXEL%20IoU-89.07%25-F3E8FF?style=for-the-badge" />
</p>

Evaluation Metric	Achieved Score
Pixel Accuracy	95.90%
Precision	94.34%
Recall	94.10%
F1-Score	94.22%
Pixel-level IoU	89.07%
Average Inference Latency	56.18 ms/crop

<h2 align="center"><strong> VISUAL RESULTS</strong></h2>

Visual segmentation results demonstrate improved localization of handwritten text regions, more accurate segmentation masks, and better-aligned bounding boxes.

<img width="524" height="188" alt="image" src="https://github.com/user-attachments/assets/9029c557-40c7-486a-8cb9-ea39cf975bd9" />


<p align="center">
<i>Input handwritten documents and corresponding segmentation outputs will be showcased here.</i>
</p>

<h2 id="workflow" align="center"><strong> PROJECT WORKFLOW</strong></h2>

flowchart TD
    A["📄 Handwritten Kannada Documents"] --> B["Image Preprocessing"]
    B --> C["Foundation Model Evaluation"]

    C --> D["SAM 2"]
    C --> E["FastSAM"]
    C --> F["MobileSAM"]

    D --> G["Model Selection"]
    E --> G
    F --> G

    G --> H["SAM-2.1 Tiny Fine-tuning"]
    H --> I["Model Evaluation"]
    I --> J["Segmentation Outputs"]
    J --> K["Kannada Word-Level Regions"]

    style A fill:#E0F2FE,stroke:#93C5FD,color:#1E3A8A
    style B fill:#DCFCE7,stroke:#86EFAC,color:#14532D
    style C fill:#F3E8FF,stroke:#C4B5FD,color:#581C87
    style D fill:#DBEAFE,stroke:#93C5FD,color:#1E40AF
    style E fill:#FCE7F3,stroke:#F9A8D4,color:#9D174D
    style F fill:#FEF3C7,stroke:#FCD34D,color:#92400E
    style G fill:#E0F2FE,stroke:#93C5FD,color:#1E3A8A
    style H fill:#F3E8FF,stroke:#C4B5FD,color:#581C87
    style I fill:#DCFCE7,stroke:#86EFAC,color:#14532D
    style J fill:#FCE7F3,stroke:#F9A8D4,color:#9D174D
    style K fill:#E0F2FE,stroke:#93C5FD,color:#1E3A8A



<h2 align="center"><strong> KEY CONTRIBUTIONS</strong></h2>

Comparative evaluation of three foundation-model-based segmentation approaches.
Analysis of segmentation yield and computational efficiency.
Domain-specific fine-tuning of SAM-2.1 Tiny.
Improved localization of handwritten Kannada text regions.
Accurate segmentation masks and better-aligned bounding boxes.
Evaluation using pixel accuracy, precision, recall, F1-score, and IoU.


<h2 align="center"><strong> RESEARCH OUTCOME</strong></h2>

The experimental findings demonstrate the potential of vision foundation models and domain-specific fine-tuning for automated Kannada handwritten document segmentation.

The fine-tuned SAM-2.1 Tiny model achieves 95.90% pixel accuracy and 94.22% F1-score, highlighting its effectiveness in localizing and segmenting handwritten text regions.

<p align="center">
<strong>Advancing Kannada Handwritten Document Understanding with AI.</strong>
</p>

<p align="center">
<img src="https://img.shields.io/badge/COMPUTER%20VISION-E0F2FE?style=flat-square" />
<img src="https://img.shields.io/badge/DEEP%20LEARNING-DCFCE7?style=flat-square" />
<img src="https://img.shields.io/badge/IMAGE%20SEGMENTATION-FCE7F3?style=flat-square" />
</p>

<p align="center">
<sub> • Artificial Intelligence • Foundation Models • Document Image Analysis</sub>
</p>
