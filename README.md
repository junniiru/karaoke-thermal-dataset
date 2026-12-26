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

## Usage

Annotations are in YOLO format and `data.yaml` is provided for use with [Ultralytics YOLO](https://docs.ultralytics.com/).

## Layout
```
images/train/  images/val/
labels/train/  labels/val/
data.yaml
```

## License
This dataset is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See the LICENSE file for details.

## Citation
Attribution example: Karaoke Thermal Dataset by Juniru Nishidate, licensed under CC BY 4.0
