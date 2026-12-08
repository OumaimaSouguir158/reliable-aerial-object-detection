# Reliable and Compute-Efficient Object Detection in Aerial Imagery

An empirical study of lightweight YOLO models on VisDrone2019-DET.

**Status:** in progress. Dataset conversion and validation are complete. Experiment 1 (YOLOv8n, 640 px) and Experiment 2 (960 px) are being trained under a shared protocol. Only 5-epoch pilot results exist so far; see `results/pilot/`.

## Research question
How does input resolution affect a lightweight detector's accuracy, compute cost, and per-class performance on aerial imagery?

## Dataset
VisDrone2019-DET (official: https://github.com/VisDrone/VisDrone-Dataset). Splits: train 6,471, val 548, test-dev 1,610. **The dataset is not redistributed here.** Download it from the official source, and place the three archives where `notebooks/` expects them. License: CC BY-SA 3.0, copyright AISKYEYE, Tianjin University.

## Method
- Conversion from VisDrone annotations to YOLO format in `src/dataset.py`, with count checks against recorded measurements.
- Ignored regions (score = 0) and "others" (category 11) are excluded. One zero-height object is excluded and documented.
- Model: YOLOv8n with pretrained weights, Ultralytics 8.3.0.
- Test-dev is reserved for final evaluation after the configuration is frozen.

## Reproducibility
Run `notebooks/01_reliable_aerial_object_detection.ipynb` on Kaggle with a T4 GPU. Seeds are fixed (seed 0, deterministic flags), but cuDNN kernels may vary slightly between runs.

## Limitations
- Single model family and a single seed.
- Latency is measured for model compute only (synthetic input, fp16), not end-to-end.
- Pilot results are 5-epoch runs and are not final.

## Citation
See `CITATION.cff`.

## License
Code: MIT (see `LICENSE`). Dataset: see its own license above.
