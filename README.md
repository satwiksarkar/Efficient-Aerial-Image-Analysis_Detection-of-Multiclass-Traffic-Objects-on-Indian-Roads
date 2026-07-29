# Efficient Oriented Multi-Class Vehicle Detection in the Indian Landscape
### *Aerial Image Analysis: Detection of Multiclass Traffic Objects on Indian Roads*

---

## 📖 Abstract & Overview

The project aims to study the need to fine-tune the pretrained object detection models over the datasets the model has never seen. Using the existing architecture to produce good results over the pretrained models. We aim at Oriented Bounding Boxes detection over the aerial imagery. For this we used the only available Indian dataset with head aligned OBB annotations for detection purpose which is DRASTHI-HaOBB.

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
## 🛰️ Dataset Highlights: DRASHTI-HaOBB

This project utilizes the **DRASHTI-HaOBB** (Drone nadiR-view Annotated images of vehicles dataseT for India with Heading-angle Oriented Bounding Box) dataset, curated to capture unstructured and dense traffic conditions on Indian roads.

* **Massive Scale & Volume:** Comprises **27,577 high-resolution 4K images** ($3840 \times 2160$) containing nearly **1.3 million vehicle samples**.
* **Multiclass Indian Traffic:** Covers **14 diverse vehicle classes** prevalent in urban and highway environments, ranging from standard personal transit to specialized heavy commercial vehicles (*Auto3WCargo, AutoRicksaw, Bus, Container, Mixer, MotorCycle, PickUp, SUV, Sedan, Tanker, Tipper, Trailer, Truck, Van*).
* **Geometry-Aware Annotations:** Unlike traditional horizontal bounding boxes (HBB), annotations are formatted as **Oriented Bounding Boxes (OBB)** using 4-point closed polygons ($x_1, y_1, x_2, y_2, x_3, y_3, x_4, y_4$) supplemented with **360° heading angles** to capture precise vehicle directionality.
* **Key Computer Vision Challenges:** The dataset introduces extreme real-world complexities, including:
  * **High Object Density:** Severe overcrowding and unstructured lane discipline.
  * **Small Object Sizes:** Tiny pixel footprints for motorized 2-wheelers and 3-wheelers captured from high drone altitudes.
  * **Arbitrary Orientations:** Vehicles positioned at complex angles across intersections and roundabouts.
  * **Background Complexity:** Cluttered urban backdrops, trees, and shadows that mimic vehicle shapes.

---

## 📊 Quantitative Benchmarks

Evaluation performed on the DRASHTI-HaOBB test split across all 14 vehicle classes.

| Model Pipeline | Labeled Data % | mAP@0.5 | mAP@0.5:0.95 | Macro-mAP | Mean Abs Angle Error (MAAE) | Inference Time (ms) | FPS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pre-trained Baseline (Random)** | 10% | *--* | *--* | *--* | *--* | *--* | *--* |
| **Finetune (Random)** | 10% | *--* | *--* | *--* | *--* | *--* | *--* |

*(Note: Replace `--` placeholders with finalized experimental metrics prior to publication).*

---

## 🛠️ Tech Stack & Environment

### Software & Frameworks
* **Language:** Python 3.12+
* **Deep Learning Framework:** PyTorch
* **Object Detection Engine:** Ultralytics YOLO (v11s)
* **Development Environments:** Visual Studio Code, Jupyter Notebooks / Kaggle

### Hardware Specifications
* **Cloud Compute:** NVIDIA Tesla T4 GPU (16 GB GDDR6 VRAM)
* **Workstation Compute:** NVIDIA TITAN Xp GPU (12 GB GDDR5X VRAM)



## Folder Structure
```
ISI-YOLO-Project/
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

* **Dataset Paper:** Bhavsar, Y. M., Zaveri, M. S., Raval, M. S., Patel, K. R., & Zaveri, S. B. (2026). *Drone Nadir-View Annotated Images of Vehicles Detection Dataset for India With Heading-Angle Oriented Bounding Box (DRASHTI-HaOBB)*. IEEE Data Descriptions, 3, 192-202.
* **Project Report:** Sarkar, S., Ray, S., & Khemka, U. (2026). *Aerial Image Analysis: Detection of Multiclass Traffic Objects on Indian Roads*. Project Report, Technology Innovation Hub (TIH), Indian Statistical Institute (ISI), Kolkata.
