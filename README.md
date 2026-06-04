# Car Parts Instance Segmentation

YOLOv8 instance segmentation model that detects and segments **23 car part classes** from vehicle images.

**MSc Deep Learning for Computer Vision — Universidad Politécnica de Madrid, 2026**

---

![Sample predictions](test_predictions.png)

---

## Dataset

The dataset is **Car Parts Segmentation** by Ultralytics / Roboflow (133 MB, AGPL-3.0).

| Split | Images | Instances |
|-------|--------|-----------|
| Train | 3,156  | 16,733    |
| Val   | 401    | 2,042     |
| Test  | 276    | 1,599     |

**23 classes:** `back_bumper`, `back_door`, `back_glass`, `back_left_door`, `back_left_light`, `back_light`, `back_right_door`, `back_right_light`, `front_bumper`, `front_door`, `front_glass`, `front_left_door`, `front_left_light`, `front_light`, `front_right_door`, `front_right_light`, `hood`, `left_mirror`, `object`, `right_mirror`, `tailgate`, `trunk`, `wheel`

### Option A — Auto-download (recommended)

Ultralytics downloads the dataset automatically on first training run:

```bash
yolo segment train data=carparts-seg.yaml model=yolov8m-seg.pt epochs=100 imgsz=640
```

The dataset is saved to `~/datasets/carparts-seg/` by default.

### Option B — Local copy

Download and extract manually, then point `carparts-seg-local.yaml` to your local path:

```bash
# Edit carparts-seg-local.yaml and set:
# path: /absolute/path/to/carparts-seg
```

Then place the dataset in:
```
Parts_Segmentation/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── labels/
    ├── train/
    ├── val/
    └── test/
```

---

## Installation

```bash
pip install ultralytics torch torchvision opencv-python matplotlib numpy
```

---

## Usage

### Train

```bash
# Auto-download dataset
yolo segment train data=carparts-seg.yaml model=yolov8m-seg.pt epochs=100 imgsz=640

# Local dataset
yolo segment train data=carparts-seg-local.yaml model=yolov8m-seg.pt epochs=100 imgsz=640
```

Or use the notebook `Car-Setgmentation-Parts.ipynb` which runs the full pipeline interactively.

### Evaluate

```bash
yolo segment val model=runs/carparts_final/weights/best.pt data=carparts-seg-local.yaml
```

### Predict

```bash
# On test set
yolo segment predict model=runs/carparts_final/weights/best.pt source=Parts_Segmentation/images/test/

# On custom images
yolo segment predict model=runs/carparts_final/weights/best.pt source=GT7/
```

---

## Results

| Metric | Box | Mask |
|--------|-----|------|
| mAP@50 | — | — |
| mAP@50-95 | — | — |

Training curves and per-class metrics:

![Training curves](training_curves.png)
![Per-class mAP](per_class_map.png)
![GT vs predictions](gt_vs_pred.png)

---

## Project Structure

```
.
├── Car-Setgmentation-Parts.ipynb   # main notebook (train + eval + inference)
├── main.ipynb                      # exploratory notebook
├── carparts-seg.yaml               # dataset config (Ultralytics auto-download)
├── carparts-seg-local.yaml         # dataset config (local path)
├── informe_tecnico.txt             # full technical report (Spanish)
├── GT7/                            # sample images for inference
├── Parts_Segmentation/             # dataset root (not tracked in git)
│   ├── images/{train,val,test}/
│   └── labels/{train,val,test}/
└── runs/carparts_final/            # training outputs (not tracked in git)
    └── weights/best.pt
```
