# Urban Change Detection

Detect where buildings appeared or disappeared in pairs of satellite photos using classical image processing. This notebook compares multiscale top-hat morphology, RGB colour differences, and fusion on the LEVIR-CD dataset.

## My contribution

This is a portfolio adaptation of a five-person university project. I led the exploratory data analysis and prepared the portfolio version. I checked all 637 image and mask triplets, measured the imbalance between changed and unchanged pixels, and showed how brightness can shift even when the ground-truth mask is empty. The detection and evaluation modules grew out of the team's work.

## What the notebook covers

1. Dataset checks and before/after examples of construction and removal.
2. Per-channel histogram matching to reduce exposure differences.
3. Roof-scale morphology and RGB colour-change maps, with thresholding and mask cleanup.
4. Held-out evaluation, false alarms on empty masks, and sensitivity to brightness, noise, and spatial shifts.

## Results

| Method | Changed-class test IoU |
| --- | ---: |
| Flag every pixel as changed | 0.051 |
| Top-hat morphology with cleanup | 0.123 |
| RGB colour magnitude with cleanup | 0.103 |
| Fusion of morphology and colour | 0.132 |

The top-hat result was reproduced on all 128 test pairs at the selected settings. The colour and fusion figures are from the team benchmark summary. Changing the sample limit changes the experiment and its results.

Only 4.65% of pixels across the dataset were labelled changed. A method could predict unchanged everywhere and still reach 95.35% pixel accuracy, which is why this project compares changed-class IoU. Fusion improved reported overlap, while shadows, vegetation and exposure differences still produced false alarms.

## Run locally

Use Python 3.10 or newer. Install the notebook dependencies:

```shell
python -m pip install jupyter numpy pandas matplotlib pillow opencv-python scipy
```

Download the archives from the [official LEVIR-CD page](https://justchenhao.github.io/LEVIR/) and extract each archive into its own split folder. The data remain subject to the dataset's terms.

```text
LEVIR-CD/
  train/  A/  B/  label/
  val/    A/  B/  label/
  test/   A/  B/  label/
```

Place that folder next to [Urban_Change_Detection.ipynb](Urban_Change_Detection.ipynb), or set the LEVIR_CD_DIR environment variable to its absolute path. Open the notebook and run all cells. The full parameter sweep is CPU-intensive. For a quick pipeline check, set LEVIR_CD_MAX_SAMPLES to 4 before starting Jupyter (or set it in the notebook before the experiment cell). The EDA still scans the full dataset.

The development split is used to tune thresholds, validation to choose settings, and test to score the chosen configurations. No model is trained.

## References

- [LEVIR-CD dataset and original paper](https://doi.org/10.3390/rs12101662)
- [Morphological Building Index paper](https://irsip.whu.edu.cn/resultsv2/paper/p17.pdf)
