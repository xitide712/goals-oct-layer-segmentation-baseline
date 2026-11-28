# GOALS Task 1 Baseline Experiment Report

## 1. Objective

Run the official GOALS Task 1 OCT layer-segmentation baseline and record the result.

## 2. Data

- Data source / competition split:
- Number of images:
- Training / validation / test counts:
- Preprocessing:
- Notes on sample data versus official competition data:

Do not include private or competition-restricted images in this repository.

## 3. Method

- Model:
- Input resolution:
- Loss and metric:
- Optimizer:
- Learning rate:
- Batch size:
- Iterations:
- Data-loader workers:
- Checkpoint selection rule:

## 4. Environment

- Platform:
- CPU / GPU:
- PaddlePaddle version:
- Python version:
- Other relevant dependencies:

## 5. Results

| Metric | Official reference | My run |
| --- | ---: | ---: |
| Overall score | 5.4047 | |
| RNFL_DICE | 0.8161 | |
| RNFL_ED | 4.0597 | |
| GCIPL_DICE | 0.6295 | |
| GCIPL_ED | 3.3180 | |
| choroid_DICE | 0.8193 | |
| choroid_ED | 8.9155 | |

- Runtime:
- Best validation iteration:
- Prediction output location (local only):

## 6. Run log and issues

Record important training logs, errors, and any changes made to the official notebook. Distinguish verified observations from expected/reference values.

## 7. Discussion

Compare the run with the reference. Explain differences in data, environment, parameters, and evaluation procedure. Do not claim exact reproduction if the data or evaluation split differs.

## 8. Conclusion

Summarize what ran successfully, what did not, and the next experiment.
