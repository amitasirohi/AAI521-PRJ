# AAI521-PRJ
# Forest-Road Wildlife Detection and Risk Awareness

A computer-vision prototype that detects wildlife (deer, bear, moose, pig) and vehicles in forest-road scenes and generates real-time risk alerts (`SAFE`, `CAUTION`, `HIGH COLLISION RISK`).

---

## Project Overview

Wildlife–vehicle collisions on forest roads and rural highways are a serious safety and ecological problem. This project builds an end-to-end prototype that:

- Detects key animals and vehicles in roadside imagery
- Applies a simple but transparent geometric risk heuristic
- Visualizes alerts on both static images and video (including synthetic dashcam sequences)

The system is intended as a **demonstration prototype**, not a production safety system.

---

## Key Features

- Smart co-occurrence filtering of Open Images V7 (wildlife + vehicle/road context)
- Manual verification of high-quality seed images
- Auto-labeling + controlled augmentation
- Fine-tuned YOLOv8s (Open Images V7 pretrained weights)
- Road-corridor risk assessment based on bounding-box position and size
- Synthetic dashcam video generation and full inference pipeline
- Comprehensive metrics, confusion matrices, and visualization

---

## Final Dataset

| Split        | Images | Notes                              |
|--------------|--------|------------------------------------|
| Training     | 67     | Augmented from 11 real images      |
| Validation   | 13     | Random split                       |
| **Total**    | **80** | Average size ≈ 80–91 KB per image  |

**Main classes present:**
- Deer (dominant)
- Car
- Bear
- Pig

---

## Model Performance (Validation Set)

| Metric       | Value   |
|--------------|---------|
| Precision    | 0.9687  |
| Recall       | 0.9861  |
| mAP@50       | 0.9835  |
| mAP@50-95    | 0.6824  |

The model shows excellent detection performance on the classes present in the validation set (especially Deer, Bear, and Car).

---

## Risk Alert Logic

A central **road corridor** is defined in the frame (approximately middle 60–65% width, lower portion of the image).

- **HIGH COLLISION RISK** → Animal is inside the corridor **and** appears close (large bounding box)
- **CAUTION** → Animal is inside the corridor or appears moderately close
- **SAFE** → No significant wildlife threat detected near the road

These labels are **heuristic visual prompts only**. They do **not** represent calibrated collision probability, physical distance, or time-to-collision.

---

## Project Structure

```
├── forest_road_yolo/           # Final YOLO dataset
│   ├── images/train/
│   ├── images/val/
│   ├── labels/train/
│   ├── labels/val/
│   └── dataset.yaml
├── wildlife_runs/              # Training outputs
│   └── forest_road_v1/
│       └── weights/best.pt
├── risk_results/               # Annotated risk examples
├── final_project_artifacts/    # Collected results & plots
├── dashcam_risk.mp4            # Final annotated synthetic video
└── README.md
```

---

## How to Run (Google Colab)

1. Upload or clone the notebook
2. Run the cells in order:
   - Install dependencies
   - Dataset creation & filtering
   - Selection of 11 good images + augmentation
   - Training
   - Validation & metrics
   - Risk prototype (static + synthetic video)
3. Download the `final_project_artifacts` folder for the report

**Recommended runtime:** GPU (T4 or better)

---

## Limitations

- Very small real-image seed (only 11 verified photos)
- Severe class imbalance (Deer dominates)
- Validation set was also used for model selection
- Synthetic dashcam video (not real multi-condition footage)
- Risk labels are geometric heuristics only

---

## Future Improvements

- Collect more balanced real-world forest-road footage
- Add night / fog / rain conditions
- Independent held-out test set
- Temporal tracking and motion estimation
- Road surface segmentation + vehicle tracking
- Calibration of risk thresholds against human-labeled events

---

## Acknowledgments & References

- **Open Images Dataset** (Kuznetsova et al., 2020)
- **Ultralytics YOLOv8**
- **FiftyOne** (Voxel51)
- Albumentations for data augmentation

---

## Citation

If you use this work, please cite the project report:

> Amita Sirohi. (2026). *Forest-Road Wildlife Detection and Risk Awareness*. AAI-521-US-26 Final Technical Report.

---

**Note:** This is a prototype. It is **not** intended for real-time deployment in vehicles or safety-critical systems.
```

-
