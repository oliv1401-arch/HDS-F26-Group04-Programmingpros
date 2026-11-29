# Our semester project

Classifier and target: StandardScaler + LogisticRegression pipeline predicting atrial fibrillation (AFIB) vs normal rhythm from 60-second ECG windows (MIT-BIH records 100 and 202).
Test inputs and units: `mean_rr_ms` (ms), `mean_hr_bpm` (bpm), `sdnn_ms` (ms), `rmssd_ms` (ms).
Test data: 18 held-out rows (15 class 0, 3 class 1); real public de-identified PhysioNet MIT-BIH Arrhythmia Database data (sharing permitted).
Class meanings: `0` = Normal rhythm, `1` = Atrial fibrillation (AFIB).

Expected confusion matrix (rows actual, columns predicted):
```text
          Predicted 0  Predicted 1
Actual 0           14            1
Actual 1            0            3
```

Start Docker Desktop. Inside docker_project run:

    docker build -t semester-project .
    docker run --rm semester-project

The program prints the confusion matrix and exits.
Rebuild after changing the files. Only load trusted model files.
