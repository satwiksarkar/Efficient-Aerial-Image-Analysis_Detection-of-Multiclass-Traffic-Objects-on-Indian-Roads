# Efficient Aerial Image Analysis: Detection of Multiclass Traffic Objects on Indian Roads
### *A Study on Domain Adaptation, Embedding-Based Similarity Analysis, and Low-Data Fine-Tuning using the DRASHTI-HaOBB and JATAYU datasets*

---

## 📖 Abstract & Overview

The project aims to study the necessity of fine-tuning pretrained object detection models on datasets capturing the unstructured nature of Indian traffic. We establish that state-of-the-art models, specifically YOLOv11s, perform poorly out of the box on Indian aerial imagery without domain-specific adaptation. We aim at Oriented Bounding Boxes (OBB) detection over aerial imagery using the DRASHTI-HaOBB dataset. 

Furthermore, this project conducts a semantic redundancy analysis using DINOv2 embeddings and the FAISS library to measure dataset repetitiveness. Guided by this analysis, we perform low-data fine-tuning experiments on randomly sampled subsets (10%, 5%, 2%, and 1%) to demonstrate how annotation costs can be drastically reduced while maintaining high detection performance. Finally, we test the cross-dataset generalization of our model on an independent, unseen Indian dataset known as JATAYU.

---

## 🔍 Sample Detections

<table>
  <tr>
    <td><img src="demo/r/1.jpg" alt="Detection Sample 1" width="100%"></td>
    <td><img src="demo/r/2.jpg" alt="Detection Sample 2" width="100%"></td>
  </tr>
  <tr>
    <td><img src="demo/r/3.jpg" alt="Detection Sample 3" width="100%"></td>
    <td><img src="demo/r/4.jpg" alt="Detection Sample 4" width="100%"></td>
  </tr>
</table>

## 🛰️ Dataset Highlights

### Primary Dataset: DRASHTI-HaOBB
This project utilizes the **DRASHTI-HaOBB** dataset as the primary training and evaluation resource.
* **Massive Scale & Volume:** Comprises **27,577 aerial images** collected over Indian roads.
* **Multiclass Indian Traffic:** Contains annotations across **14 diverse vehicle classes** including Auto3WCargo, AutoRicksaw, Bus, Container, Mixer, MotorCycle, PickUp, SUV, Sedan, Tanker, Tipper, Trailer, Truck, and Van.
* **Geometry-Aware Annotations:** Annotations utilize Oriented Bounding Boxes (OBB) using coordinates (x1, y1, x2, y2, x3, y3, x4, y4) to capture precise vehicle directionality. The dataset shows a discrete orientation-angle pattern with spikes near 0°, 90°, 180°, and 270°, consistent with vehicles aligning with road directions.
* **High Redundancy Profile:** Analysis via DINOv2 and FAISS revealed the dataset is highly visually repetitive, showing a median similarity density score of 0.98. 

### Secondary Dataset: JATAYU
* JATAYU is a large-scale Indian UAV dataset built for vehicle detection under mixed-traffic conditions. 
* In this project, it is used purely as an unlabelled test bed to evaluate cross-dataset generalization without any additional model training.

---

## 📊 Quantitative Benchmarks

The following evaluations were performed using the YOLOv11s-OBB architecture evaluated on a 90% held-out test split of the DRASHTI-HaOBB dataset.

| Data Used | Epochs | Batch Size | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pre-trained Baseline** | - | - | 0.00546 | 0.04420 | 0.000674 | - |
| **10% Subset** | 150 | 2 | 0.996 | 0.995 | 0.995 | 0.980 |
| **10% Subset** | 30 | 16 | 0.992 | 0.990 | 0.995 | 0.959 |
| **5% Subset** | 30 | 16 | 0.985 | 0.977 | 0.993 | 0.939 |
| **2% Subset** | 30 | 16 | 0.953 | 0.935 | 0.978 | 0.895 |
| **1% Subset** | 30 | 16 | 0.806 | 0.820 | 0.887 | 0.784 |

> **Note on Overhead Detection Challenges:** Across all fine-tuning runs, the `MotorCycle` class consistently recorded the lowest precision compared to larger vehicle classes like buses and trucks. This reflects the distinct difficulty of detecting small, densely clustered two-wheelers from a direct overhead drone altitude.

---

## 🛠️ Tech Stack & Environment

### Software & Frameworks
* **Language:** Python 3.12+
* **Deep Learning Framework:** PyTorch
* **Object Detection Engine:** Ultralytics YOLO (v11s-OBB)
* **Similarity & Embeddings:** DINOv2, FAISS (Facebook AI Similarity Search)
* **Development Environments:** Visual Studio Code, Jupyter Notebooks / Kaggle

### Hardware Specifications
* **Cloud Compute:** NVIDIA Tesla T4 GPU (16 GB GDDR6 VRAM)
* **Workstation Compute:** NVIDIA TITAN Xp GPU (12 GB GDDR5X VRAM)

---

## 📁 Folder Structure
```text
Efficient-Aerial-Image-Analysis_Detection-of-Multiclass-Traffic-Objects-on-Indian-Roads/
├── data/         # Datasets (local only — NOT pushed to GitHub, see .gitignore)
├── notebooks/    # Jupyter notebooks (one per task/person)
├── src/          # Reusable Python code (e.g. box-drawing, helper functions)
├── results/      # Output images, plots, metrics
├── report/       # LaTeX report source (or link to Overleaf project)
├── .gitignore
├── requirements.txt
└── README.md
```

> **Note on `data/`:** This folder is intentionally empty on GitHub. Each collaborator must download the dataset locally and place it inside their own `data/` folder — it will not sync via git (storage quota reasons).

---



## Dependencies

Installed via `requirements.txt`:
```
ultralytics
opencv-python
matplotlib
numpy
pandas
ipykernel
jupyterlab
```
If you install a new package, update the file and push it:
```powershell
pip freeze > requirements.txt
```

---

---

## 📚 References & Acknowledgments

* **Project Report:** Sarkar, S., Ray, S., & Khemka, U. (2026). *Efficient Aerial Image Analysis: Detection of Multiclass Traffic Objects on Indian Roads*. Project Report, Technology Innovation Hub (TIH), Indian Statistical Institute (ISI), Kolkata.
* **Dataset Paper:** Bhavsar, Y. M., Zaveri, M. S., Raval, M. S., Patel, K. R., & Zaveri, S. B. (2026). *Drone Nadir-View Annotated Images of Vehicles Detection Dataset for India With Heading-Angle Oriented Bounding Box (DRASHTI-HaOBB)*. IEEE Data Descriptions, 3, 192-202.
* **Dataset Paper:** Maji, A., Preetham, K., & Ghosh, I. (2024). *JATAYU: A Large-Scale Indian UAV Dataset for Vehicle Detection and Tracking*.
* **Core Technologies:** [DINOv2](https://github.com/facebookresearch/dinov2) (Oquab et al., 2023), [FAISS](https://github.com/facebookresearch/faiss) (Johnson et al., 2019), and [YOLO11 OBB](https://docs.ultralytics.com/tasks/obb/) (Ultralytics).
* **Main Repo:** [Link](https://github.com/satwiksarkar/Aerial_Image_Analysis_ISI_SS/tree/basic)