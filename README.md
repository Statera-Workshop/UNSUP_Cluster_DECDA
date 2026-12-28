# UNSUP_Cluster_DECDA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 |
| Verdict | **pass** - converged, NMI above random assignment + 0.05 |
| Metric | NMI = **0.5876** (reference: chance / trivial baseline = 0.0273) |
| Training loss, first 10 % → last 10 % | 0.18387 → 0.11212 |
| Compute | 0.01 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

DEC-DA (Guo et al. 2018): DEC with data augmentation - autoencoder pretrained on augmented crops, clustering KL loss on augmented views with targets from the clean crops. Workshop: the convolutional autoencoder of DCEC (paper: MLP and conv variants); ACC 0.478, 36 clusters used; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/unsup_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/unsup_b.py --model dec_da
python - <<'EOF'
import json; print(json.load(open("runs/unsb_dec_da/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
