# GOALS OCT Layer Segmentation Baseline

Reproducibility notes and an experiment report template for GOALS Challenge Task 1: segmenting retinal layers in circumpapillary OCT images with the official PaddlePaddle baseline.

## Source

This repository documents the official baseline published on Baidu AI Studio. The model and original notebook belong to their respective authors. Please use the official project for the complete source and follow its terms:

- [Chinese baseline project](https://aistudio.baidu.com/aistudio/projectdetail/4230323?contributionType=1)
- [English baseline project](https://aistudio.baidu.com/aistudio/projectdetail/4230977?contributionType=1)
- [GOALS Task 1 competition page](https://aistudio.baidu.com/aistudio/competition/detail/230/0/introduction)
- [GOALS baseline paper](https://arxiv.org/abs/2207.14447)

This repository does not redistribute the competition dataset, trained weights, or the original notebook source. Obtain data from the competition organizers and check the source project's terms before reuse or redistribution.

## Task

The baseline segments three OCT structures: retinal nerve fiber layer (RNFL), ganglion cell-inner plexiform layer (GCIPL), and choroid. The reference implementation uses a U-shaped network with residual modules.

The official notebook describes these main settings:

| Setting | Value |
| --- | ---: |
| Input size | 256 × 256 |
| Batch size | 8 |
| Iterations | 3,000 |
| Optimizer | Adam |
| Initial learning rate | 0.001 |
| Validation split | 20% |

## Running the baseline

1. Open the official AI Studio project linked above and create or open a runnable copy.
2. Join the competition and obtain the official data if you need a competition-level experiment. The notebook's bundled sample has only 8 images (6 train, 2 validation) and is for smoke-running the code; it is not the full competition dataset.
3. Select and start a PaddlePaddle environment with GPU support where available.
4. Check that the image and mask directories match the notebook configuration (`work/image` and `work/layer_masks`).
5. Run notebook cells in order. If the environment fails with `DataLoader ... workers exit unexpectedly`, set `num_workers = 0` and rerun the parameter and data-loader cells before training.
6. Before training, make the checkpoint path writable and consistent with inference. For example, save to `work/model.pdparams` and load from the same path. The published notebook contains a `/xx/...` placeholder that may cause a permission error.
7. Record the environment, data split, parameters, logs, runtime, and outputs in [`REPORT_TEMPLATE.md`](REPORT_TEMPLATE.md). Do not report the supplied reference score as your own result.

## Reference score

Values below are copied from the competition materials and are reference values, not a result produced by this repository.

| score | RNFL_DICE | RNFL_ED | GCIPL_DICE | GCIPL_ED | choroid_DICE | choroid_ED |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 5.4047 | 0.8161 | 4.0597 | 0.6295 | 3.3180 | 0.8193 | 8.9155 |

## Repository contents

- [`REPORT_TEMPLATE.md`](REPORT_TEMPLATE.md): fill-in template for documenting an actual run.
- `.gitignore`: excludes local datasets, checkpoints, and generated predictions.

## Citation and attribution

Please cite the GOALS challenge paper when using the dataset or baseline:

Fang, H. et al. “Dataset and Evaluation algorithm design for GOALS Challenge.” 2022. [arXiv:2207.14447](https://arxiv.org/abs/2207.14447).

The original baseline is maintained on Baidu AI Studio; use its project page for authoritative code and usage terms.
