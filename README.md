# 4-humans-1-model

## Description

**Task:**

•    Object detection and classification of drone images of traffic and public areas.

•    The dataset consists of 8629 images of 10 different classes, including cars, vans and pedestrians.

•    Our goal is to investigate the model’s behaviour, analyse its mistakes, and compare the fine-tuned model with the original, general-purpose model.

**Model:**

•    a YOLO11m model finetuned on the VisDrone-DET dataset.

•    The model has 20.1M parameters, and an F1 score of 53.26%

•    the YOLO11m model was originally trained on the Common Objects in Context (COCO) dataset, comprising 80 different classes, around 9 of which are traffic- or vehicle-related

## Sources

VisDrone dataset: https://huggingface.co/datasets/Voxel51/VisDrone2019-DET

VisDrone YOLO11m HuggingFace: https://huggingface.co/dronefreak/visdrone-yolo11m

Original YOLO11m GitHub: https://github.com/ultralytics/ultralytics/tree/main

YOLO11m official website: https://docs.ultralytics.com/models/yolo11

## Research
- [https://arxiv.org/pdf/2410.22898](https://arxiv.org/pdf/2410.22898)

## Notebooks
- Phase 1, Human only pair: root/Notebooks/FarkasVisDrone50_YOLO11m_Vis.ipynb
- Phase 1, AI aided pair : root/Notebooks/VisDrone_Phase1_Analysis.ipynb
- Phase 2, Human only pair: root/Notebooks/Phase_2_Human_only_pair.ipynb
- Phase 2, AI aided pair : root/Notebooks/Farkas_AI&Viz_phase_2_AI.ipynb, root/Notebooks/VisDrone50_Phase2_Analysis_Rahman_k12351200.ipynb
