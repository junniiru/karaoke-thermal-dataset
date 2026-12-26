# Karaoke Thermal Dataset

Low-resolution thermal-infrared person detection dataset captured in a karaoke room environment. Person detection is also referred to as human detection in thermal-imaging literature; this dataset uses the class name `person`, following the COCO convention.

> **Status: private / not yet released.** Licensed under CC BY 4.0 (see LICENSE). Not yet publicly released.

## Overview
- Camera: [FLIR Lepton 3.5](https://oem.flir.com/en-hk/products/lepton?model=500-0771-01) (Teledyne FLIR official product page)
- Spectral band: longwave infrared, 8-14 µm
- Resolution: 160 x 120 pixels
- Class: person (1 class), YOLO-format bounding boxes
- Train: 395 images, 1,144 persons (period A)
- Validation: 270 images, 775 persons (period B)
- Split: by capture period (period A for training, period B for validation), not random

## Person count distribution

Counted from the label files (bounding boxes per image).

| Split | Images | Persons (boxes) | 0 persons | 1 person | 2 persons | 3 persons |
|---|---|---|---|---|---|---|
| Train | 395 | 1,144 | 3 | 2 | 28 | 362 |
| Validation | 270 | 775 | 4 | 6 | 11 | 249 |

Most images contain 3 persons; images with 0-2 persons are few, so per-count performance estimates for those cases are based on small samples.

## Capture

- Still images captured every 1 to a few seconds from about 4-5 camera angles in a single karaoke room; the images are not consecutive video frames.
- The train/validation split is by capture period (period A for training, period B for validation), not a random split, so that near-identical frames from the same period do not leak across the split.
- The intended use is person counting in an unmanned karaoke room.

## Sample images

Validation examples (160 x 120, shown at native resolution):

| 3 persons | 2 persons | 1 person | 0 persons |
|---|---|---|---|
| ![3 persons](examples/val_000001.jpg) | ![2 persons](examples/val_000051.jpg) | ![1 person](examples/val_000057.jpg) | ![0 persons](examples/val_000060.jpg) |

## Annotation

- One class, `person`. Bounding boxes only (no segmentation masks), in YOLO format: one text file per image, one line per person as `0 x_center y_center width height` with coordinates normalized to 0-1.
- Images with no person have an empty label file, with one exception: `images/val/000000.jpg` contains no person and has no label file. Detection frameworks such as Ultralytics treat a missing label file as a background (0-person) image, so this does not affect training or evaluation.
- Label audit: all labels were audited against the images. One validation label file (`labels/val/000148.txt`) was found to contain boxes copied from a different image and was corrected; the corrected version is included here. No other label errors were found.

## Known limitations

- Single environment: all images come from one karaoke room, one camera, and a small number of people. Performance may not transfer to other rooms, cameras, or populations.
- Most images contain 3 persons; images with 0-2 persons are few (see the distribution table above), so per-count performance for those cases is based on small samples.
- Single fixed split: results on the validation split may depend on this particular period A/B split. Cross-validation is recommended for robust comparisons.
- Low resolution (160 x 120): fine details such as posture or identity are not available; the dataset is intended for person detection and counting, not identification.

## Usage

Annotations are in YOLO format and `data.yaml` is provided for use with [Ultralytics YOLO](https://docs.ultralytics.com/).

### Environment

- Python 3.11
- Ultralytics 8.4.57 (the version pinned in our experiments)

```bash
pip install ultralytics==8.4.57
```

A GPU is recommended (our experiments ran on a GeForce GTX 1050 Ti with 4 GB VRAM). Training on CPU is possible but slow.

### Basic commands

Example with YOLO11n at input size 320:

Train (100 epochs):

```bash
yolo detect train data=data.yaml model=yolo11n.pt imgsz=320 epochs=100 batch=16
```

Validate:

```bash
yolo detect val data=data.yaml model=runs/detect/train/weights/best.pt imgsz=320
```

Predict:

```bash
yolo detect predict model=runs/detect/train/weights/best.pt source=images/val imgsz=320 conf=0.25 iou=0.45
```

For person counting, an NMS IoU threshold around 0.45 is recommended instead of the default 0.70, because the default leaves many duplicate boxes on the same person in these low-resolution thermal images, which inflates the count.

### Computational cost (measured)

Training time for 100 epochs with batch size 16 on a GeForce GTX 1050 Ti (4 GB):

| Input size (imgsz) | Training time (100 epochs) |
|---|---|
| 160 | about 6.5 min |
| 320 | about 15.8 min |
| 640 | about 41.3 min |

Validation and prediction on this dataset finish within a few minutes. The nano model weights (yolo11n.pt) are about 5.6 MB.

### Reference benchmarks

Mean over 3 seeds, evaluated on the validation split (from our IPSJ manuscript):

| Model | Input size | mAP50 |
|---|---|---|
| YOLO11n | 320 | 0.961 |
| YOLOv8n | 160 | 0.960 |

## Layout
```
images/train/  images/val/
labels/train/  labels/val/
examples/      (sample images shown above)
data.yaml  README.md  LICENSE  CITATION.cff
```

## License
This dataset is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See the LICENSE file for details.

## Citation
Attribution example: Karaoke Thermal Dataset by Juniru Nishidate, licensed under CC BY 4.0
