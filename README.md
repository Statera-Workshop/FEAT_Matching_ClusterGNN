# FEAT_Matching_ClusterGNN

**PAI-SG Phase 11 `ClusterGNN` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ClusterGNN | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.778 | 5 / 5 |

## Method

Learned clusters; attention only inside a cluster. Reference: mutual nearest neighbours of the same OpenCV SIFT descriptors; minimum = reference.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Shi et al., ClusterGNN: Cluster-based coarse-to-fine graph neural network for efficient feature matching, CVPR 2022

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: F1 of the matches (3 px) on up to 256 SIFT points per image.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_clustergnn` | 0.778 | 0.729 | 0.729 | 0.764 -> 0.343 | pass |
| 778 | `fm_clustergnn_s778` | 0.779 | 0.729 | 0.729 | 0.747 -> 0.344 | pass |
| 779 | `fm_clustergnn_s779` | 0.781 | 0.729 | 0.729 | 0.752 -> 0.334 | pass |
| 780 | `fm_clustergnn_s780` | 0.779 | 0.729 | 0.729 | 0.720 -> 0.345 | pass |
| 781 | `fm_clustergnn_s781` | 0.779 | 0.729 | 0.729 | 0.738 -> 0.343 | pass |

All 5 finished seeds: mean 0.779, range 0.778 - 0.781 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2028737 |
| bs | 32 |
| precision | 0.9548 |
| mutual_nn_precision | 0.8882 |
| gt_matches | 228.0033 |
| simple_reference | 0.7288 |
| train_min | 10.1 |
| peak_vram_gb | 1.85 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_clustergnn_model.pth` (8.2 MB), SHA-256 `b3473bafe987c562020bbc3571c47c4126253e672cf91fe6016f11790641ae83`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model clustergnn --name fm_clustergnn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
