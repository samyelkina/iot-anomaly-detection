# IoT anomaly detection on an Ecobee thermostat

In this project I perform anomaly detection on one IoT device from the N-BaIoT dataset. The dataset covers nine IoT devices. I chose the Ecobee thermostat and used three files that have its network traffic.

I build two models on the same data and compare them.

1. A decision tree classifier that tells benign, Mirai and Gafgyt traffic apart.

2. An isolation forest detector, trained on benign traffic only, that flags anything unusual.

At the end of the notebook I report the results and limits of both models: attacks missed, false positive rate, attack recall, precision and cost per prediction.

## Data

The data is not in this repo. You can download it from the link below.

The source is the N-BaIoT dataset on UCI, from Meidan et al. (arXiv 1805.03409): https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot

The files have no label column, so the notebook takes the class from the file name. In the dataset each botnet ran five attacks. I merged the attacks of each botnet into one csv. The notebook reads these three files:

- benign_traffic.csv
- gafgyt_attacks.csv
- mirai_attacks.csv


## Run

1. Install the packages with pip install -r requirements.txt
2. Put the three csv files in data/Ecobee_Thermostat.
3. Open IoT-anomaly-notebook.ipynb in Jupyter or VS Code and run all cells.

I ran it on Python 3.13.7.

## Results

Look at section 11 of the notebook.

| Measure | Decision tree, depth 12 | Isolation forest, threshold 0.508 |
|---|---|---|
| Test rows, the same for both | 95,438 | 95,438 |
| Attacks missed | 0 of 93,433 | 5 of 93,433 |
| Mirai attacks missed | 0 of 76,699 | 3 of 76,699 |
| Gafgyt attacks missed | 0 of 16,734 | 2 of 16,734 |
| Benign false positives | 2 of 2,005 | 159 of 2,005 |
| False positive rate | 0.001 | 0.0793 |
| Attack recall | 1.0 | 0.99995 |
| Average precision, random guess 0.979 | 1.0 | 0.9993 |
| Recall interval, 200 resamples | not done | 0.9999 to 0.99998 |
| Precision if attacks were 10 percent of rows | 0.9911 | 0.5835 |
| Precision if attacks were 1 percent of rows | 0.9101 | 0.113 |
| Time in microseconds per row | 0.1 | 0.8 |
| Rows set aside, 199,617 | all labelled Gafgyt | 0 flagged |

## Limits

Section 11.1 of the notebook lists all nine. The main ones:

1. The tree trained on labelled attacks. The forest saw only benign rows.
2. The 199,617 rows set aside in section 5 are in no test number.
3. I split the rows at random by group. The dataset authors split by time.
4. I used one device. The test rows hold only 2,005 benign rows.
