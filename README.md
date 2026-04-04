# Q2 — Adversarial Attacks using IBM ART

## Setup

```bash
pip install -r requirements.txt
wandb login   # paste your API key from wandb.ai/authorize
```

## Run Order

### Step 1 — Train ResNet18 classifier on CIFAR-10
```bash
python train_classifier.py --epochs 50
```
Target: ≥72% test accuracy. Saves `weights/resnet18_best.pth`.

### Step 2 — Generate adversarial images (FGSM scratch, FGSM ART, PGD, BIM)
```bash
python generate_attacks.py --weights ./weights/resnet18_best.pth
```
Saves `.npy` arrays in `data/`. Also saves visual comparison plots.

### Step 3 — Train adversarial detectors (ResNet34)
```bash
python train_detector.py
```
Trains PGD detector + BIM detector. Target: ≥70% detection accuracy each.

### Step 4 — Final evaluation + WandB report
```bash
python evaluate.py
```

## Docker

```bash
docker build -t dlops-q2 .
docker run --gpus all -v $(pwd)/weights:/app/weights -v $(pwd)/data:/app/data dlops-q2 python train_classifier.py --epochs 50
```

## Results

| Attack | Clean Acc | Adv Acc | Drop |
|--------|-----------|---------|------|
| No Attack | TBD | — | — |
| FGSM (Scratch) | TBD | TBD | TBD |
| FGSM (ART) | TBD | TBD | TBD |
| PGD (ART) | TBD | TBD | TBD |
| BIM (ART) | TBD | TBD | TBD |

| Detector | Overall Acc | Clean Det | Adv Det |
|----------|-------------|-----------|---------|
| PGD Detector | TBD | TBD | TBD |
| BIM Detector | TBD | TBD | TBD |

## WandB
[Link to be added after training]

## HuggingFace
[Link to be added after training]
