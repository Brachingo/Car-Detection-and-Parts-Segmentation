# Car Parts Instance Segmentation

YOLOv8s-seg fine-tuned to detect and segment **23 car part classes** from vehicle images like bumpers, doors, glass panels, lights, hood, mirrors, wheels, and more.

MSc Deep Learning for Computer Vision · Universidad Politécnica de Madrid · 2026

---

## Results

![Inference predictions](assets/test_predictions.png)

![Training curves](assets/training_curves.png)

![Per-class mAP](assets/per_class_map.png)

---

## Dataset

**Car Parts Segmentation** by Ultralytics / Roboflow — 3,833 images, 20,374 annotated instances, YOLO polygon format.

| Split | Images | Instances |
|-------|--------|-----------|
| Train | 3,156  | 16,733    |
| Val   | 401    | 2,042     |
| Test  | 276    | 1,599     |

The dataset auto-downloads on first run via `configs/carparts-seg.yaml`. For a local copy, edit `configs/carparts-seg-local.yaml` to set the correct `path:`.

---

## Setup

```bash
pip install ultralytics torch torchvision opencv-python matplotlib numpy
```

---

## Usage

```bash
# Train (auto-downloads dataset)
yolo segment train data=configs/carparts-seg.yaml model=yolov8s-seg.pt epochs=15 imgsz=416

# Evaluate
yolo segment val model=runs/carparts_final/weights/best.pt data=configs/carparts-seg-local.yaml

# Predict on images
yolo segment predict model=runs/carparts_final/weights/best.pt source=path/to/images/
```

The notebook `Car-Setgmentation-Parts.ipynb` runs the full pipeline interactively.
