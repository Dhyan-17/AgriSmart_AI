# Model Card — EfficientNet-B0 Rice & Maize Classifier

## Overview

- **Target Architecture**: `torchvision.models.efficientnet_b0` with classification head replaced by `nn.Linear(1280, 16)` (fallback `mobilenet_v2` in `scripts/train_icar_model.py`).
- **Expected Input**: `224 × 224 × 3` RGB images (`.jpg`, `.jpeg`, `.png`, `.webp`, minimum `30 × 30` px before resizing).
- **Inference Backends Supported** (`src/predictor.py`): PyTorch (`.pt`, `.pth`), TensorFlow/Keras (`.h5`, `.keras`), ONNX (`.onnx`).
- **Current Checkpoint Status**: **No trained model weights are distributed in this repository.** `model/model_metadata.json` is retained solely to document the 16-class taxonomy and explicitly records `best_val_acc: 0.0625` (1/16 random baseline) from an earlier synthetic placeholder pipeline check.

---

## Class Taxonomy (16 Classes)

Order matches `model/model_metadata.json` (alphabetical `ImageFolder` order):

| Index | Class Label | Category |
|---:|---|---|
| 0 | `Maize_Aphids` | Maize — Insect-pest |
| 1 | `Maize_Curvularia_Leaf_Spot` | Maize — Fungal |
| 2 | `Maize_Fall_Armyworm` | Maize — Insect-pest |
| 3 | `Maize_Healthy` | Maize — Healthy |
| 4 | `Maize_Maydis_Leaf_Blight` | Maize — Fungal |
| 5 | `Maize_Sorghum_Downy_Mildew` | Maize — Oomycete |
| 6 | `Maize_Turcicum_Leaf_Blight` | Maize — Fungal |
| 7 | `Rice_Bacterial_Leaf_Blight` | Rice — Bacterial |
| 8 | `Rice_Brown_Spot` | Rice — Fungal |
| 9 | `Rice_False_Smut` | Rice — Fungal |
| 10 | `Rice_Healthy` | Rice — Healthy |
| 11 | `Rice_Leaf_Folder` | Rice — Insect-pest |
| 12 | `Rice_Leaf_Sheath_Blight` | Rice — Fungal |
| 13 | `Rice_Rice_Skipper` | Rice — Insect-pest |
| 14 | `Rice_White_Stem_Borer` | Rice — Insect-pest |
| 15 | `Rice_Yellow_Stem_Borer` | Rice — Insect-pest |

---

## Dataset & Licensing

- **Intended Dataset**: *ICAR Crop Disease and Insect-pest Image Dataset for Rice and Maize* (ICAR-IASRI / DARE, Government of India).
- **Access**: Available via the [AIKosh IndiaAI portal](https://aikosh.indiaai.gov.in/home/datasets/details/crop_disease_and_insect_pest_image_dataset_for_rice_and_maize.html) (requires OTP login).
- **Redistribution**: Raw dataset images are **not** included in this repository. Verify AIKosh dataset licensing terms before redistributing any derived datasets or trained weights.
- **Pretrained Backbone Weights**: Training scripts download ImageNet weights via `torchvision`, which carry their own upstream licensing terms separate from this repository's MIT code license.

---

## Known Technical Notes

1. **Normalization mismatch**: `scripts/train_icar_model.py` and `notebooks/Train_ICAR_Rice_Maize_Model.ipynb` normalize tensors using ImageNet statistics (`mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`). `src/predictor.py` currently only divides pixel values by `255.0`. Align inference preprocessing before evaluating real trained checkpoints.
2. **Confidence ≠ Accuracy**: `/predict` returns the softmax probability of the top predicted class (`confidence`). It must not be interpreted as validated field accuracy.
3. **Checkpoint loading safety**: `src/predictor.py` loads `.pt`/`.pth` checkpoints using `torch.load(..., weights_only=False)`. Only load model files you trained yourself or obtained from a trusted source.
4. **Evaluation integrity**: No precision, recall, Macro-F1, or confusion matrix figures are published here because no real ICAR-IASRI held-out evaluation has been executed yet. After training on real data, evaluate on a strictly quarantined held-out test split and record actual metrics here.
5. **Agronomic disclaimer**: Output predictions and static advisories in `src/disease_info.py` are decision-support aids only. Consult a local **Krishi Vigyan Kendra (KVK)** or certified agricultural extension officer before applying chemical treatments.
