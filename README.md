# Object Detection with YOLO

Deep Learning – Assignment 2. A COCO-pretrained **YOLOv8n** is fine-tuned on the
[Aquarium Combined](https://universe.roboflow.com/brad-dwyer/aquarium-combined/dataset/2) dataset
(Roboflow, v2 raw-1024, 7 classes, 638 images, CC BY 4.0) and evaluated on held-out validation and test sets.

## Contents
| File | Description |
|---|---|
| `yolo_object_detection.ipynb` | Full pipeline: dataset download/preparation, training, evaluation, test inference |
| `PLAN.md` | Project plan (Turkish) |

## Running (Google Colab)
1. Open the notebook in Colab and select a **T4 GPU** runtime.
2. Add your Roboflow API key to Colab **Secrets** as `ROBOFLOW_API_KEY`.
3. *Runtime → Run all*. The dataset and training runs are stored on Google Drive under `MyDrive/yolo_hw2`.

Settings (epochs, batch size, image size, optimizer, learning rate) are in the **Configuration** cell.

## Data protocol
Training uses the train split only; the best checkpoint is selected on the validation split only;
the test split is evaluated once at the end.

## License

Copyright (c) 2026 Tuna Parlak. All rights reserved. The source code is public for viewing only and may not be used, copied, modified or distributed without written permission; see [LICENSE](LICENSE) for details.
