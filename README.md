# Real-Time Vision-Based PPE Compliance Monitoring

**Course:** AIC-304 – Computer Vision  
**Semester:** 7th Semester – BS Artificial Intelligence

## Team Members

- **Fatima Junaid** – 01-136232-012
- **Mawaddat Zehra** – 01-136232-084

---

## 1. Project Overview

This project implements a computer vision-based Personal Protective Equipment (PPE) compliance monitoring system for construction environments.

The system is designed to detect workers and identify whether they are wearing the required safety equipment, particularly helmets and high-visibility safety vests.

It combines object detection, multi-object tracking, PPE-to-person association, and time-based violation detection to identify workers who remain non-compliant inside a designated danger zone.

## 2. Main Components

- **Object Detection:** YOLO11n and RT-DETR-L were trained and evaluated for PPE detection.
- **Object Tracking:** ByteTrack is used to maintain worker tracking IDs across video frames.
- **PPE Association:** Bounding-box overlap/containment is used to associate PPE detections with people.
- **Violation Detection:** A danger-zone polygon and persistence timer are used to identify sustained PPE violations.
- **Model Export:** YOLO11n was exported to ONNX format.

## 3. Dataset

The experiments use the Ultralytics Construction-PPE public dataset.

The dataset contains 12 classes:

- helmet
- gloves
- vest
- boots
- goggles
- Person
- no_helmet
- no_goggle
- no_gloves
- no_boots
- forklift
- no_vest

**Dataset limitation:** The current implementation uses the public dataset. The 100-frame team-labelled local subset required by the CCP has not yet been included.

## 4. Model Comparison

Two detectors were trained and evaluated:

| Metric | YOLO11n | RT-DETR-L |
|---|---:|---:|
| mAP@0.5 | 75.33% | 83.24% |
| mAP@0.5:0.95 | 53.19% | 60.32% |
| Mean Precision | 88.47% | 88.53% |
| Mean Recall | 68.40% | 78.10% |
| Person Recall | 87.32% | 94.18% |
| no_helmet Recall | 53.63% | 63.13% |
| Model Size | 5.23 MB | 63.19 MB |

RT-DETR-L achieved better validation accuracy, while YOLO11n offered a significantly smaller model and faster inference.

Neither model currently reaches the required no_helmet recall threshold of 85%.

## 5. Repository Structure

- `notebooks/` – Google Colab training and implementation notebook.
- `models/` – Trained model weights and ONNX export.
- `results/` – Evaluation metrics, training curves and confusion matrices.
- `demo/` – Annotated video output.
- `dataset/` – Dataset documentation and, when completed, the labelled local subset.
- `requirements.txt` – Python dependency versions.

## 6. Trained Models

The trained model files are:

- `best_yolo11n.pt`
- `best_rtdetr_l.pt`
- `best_yolo11n.onnx`

The model files are available in the repository's Releases section.

## 7. Experimental Environment

- Platform: Google Colab
- GPU: NVIDIA Tesla T4
- Image Size: 640 × 640
- Random Seed: 42
- YOLO Training: 30 epochs
- RT-DETR Training: 15 epochs
- Ultralytics Version: 8.4.228
- PyTorch Version: 2.14.1+cu130

## 8. Current Limitations

- The required 100 locally labelled frames have not yet been incorporated.
- The no_helmet recall target of 85% has not been achieved.
- Tracking metrics (MOTA, IDF1 and ID switches) have not been measured against labelled tracking ground truth.
- The recorded video run did not generate any alerts.
- Local deployment and target-device performance benchmarks remain to be completed.

These limitations are documented to distinguish measured results from pending requirements.

## 9. Running the Notebook

1. Open the notebook in Google Colab.
2. Select a GPU runtime.
3. Install the required dependencies.
4. Execute the notebook cells sequentially.
5. Download the trained model weights and evaluation outputs after training.

## 10. License and Dataset Attribution

The project uses the Ultralytics Construction-PPE public dataset. Refer to the dataset's original source and license before redistributing its images or annotations.

This repository is an academic project developed for AIC-304 Computer Vision.
