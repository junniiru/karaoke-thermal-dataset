# Karaoke Thermal Dataset

Low-resolution thermal-infrared person detection dataset captured in a karaoke room environment. Person detection is also referred to as human detection in thermal-imaging literature; this dataset uses the class name `person`, following the COCO convention.

> **Status: private / not yet released.** Licensed under CC BY 4.0 (see LICENSE). Not yet publicly released.

## Overview
- Camera: FLIR Lepton 3.5
- Resolution: 160 x 120 pixels
- Class: person (1 class), YOLO-format bounding boxes
- Train: 395 images (period A)
- Validation: 270 images, 775 persons (period B)
- Split: by capture period (period A for training, period B for validation), not random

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
