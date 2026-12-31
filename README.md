# POSE_BottomUp_OpenPose

**PAI-SG Phase 11 `OpenPose` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| OpenPose | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.998 | 8 / 8 |

## Method

Two stages of part affinity fields, two stages of heat maps, greedy assembly along the limbs. Written from the paper; no code or weights of the original (non-commercial licence) are used. Reference: the mean pose placed on the TRUE centre and height of every figure (information the model does not get); minimum = reference + 0.10, fixed before the runs.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Cao et al., OpenPose: Realtime multi-person 2D pose estimation using part affinity fields, IEEE TPAMI 2021

## Results

Data: synthetic articulated figures drawn on textured background (no human images); 512 fixed test images with 1-3 figures (128x192).

Value: joint F1: joints within 10 % of the figure height, figures matched one to one, extra figures count as errors.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_openpose` | 0.998 | 0.672 | 0.772 | 2.160 -> 0.036 | pass |
| 778 | `pp_openpose_s778` | 0.998 | 0.671 | 0.771 | 2.740 -> 0.036 | pass |
| 779 | `pp_openpose_s779` | 0.998 | 0.673 | 0.773 | 2.785 -> 0.037 | pass |
| 780 | `pp_openpose_s780` | 0.998 | 0.671 | 0.771 | 3.021 -> 0.035 | pass |
| 781 | `pp_openpose_s781` | 0.998 | 0.674 | 0.774 | 3.086 -> 0.035 | pass |
| 782 | `pp_openpose_s782` | 0.998 | 0.672 | 0.772 | 2.886 -> 0.037 | pass |
| 783 | `pp_openpose_s783` | 0.998 | 0.673 | 0.773 | 2.829 -> 0.036 | pass |
| 784 | `pp_openpose_s784` | 0.998 | 0.672 | 0.772 | 2.719 -> 0.036 | pass |

All 8 finished seeds: mean 0.998, range 0.998 - 0.998 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2199562 |
| bs | 16 |
| simple_reference | 0.6718 |
| train_min | 5.9 |
| peak_vram_gb | 1.07 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_openpose_model.pth` (8.9 MB), SHA-256 `774bbf0403c6e68334e83c4b4cfd669bd215ca2920e63a0bdd5a3616cd630516`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model openpose --name pp_openpose
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
