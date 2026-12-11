# WiFi Indoor Localization
[![CI](https://github.com/maryam843/wifi-indoor-localization/actions/workflows/ci.yml/badge.svg)](https://github.com/maryam843/wifi-indoor-localization/actions/workflows/ci.yml)

GPS does not work well indoors, so buildings need another way to locate a phone. This project predicts the building, the floor and the position inside a building from one WiFi scan, and tests the models on scans recorded about four months after the training data.

## Key results

- **Building:** almost perfect, 1,110 of 1,111 test scans right.
- **Floor:** a Keras neural network gets the floor right for 92% of scans, and most mistakes are only one floor off.
- **Position:** a simple k-nearest-neighbours baseline was the best model, with a median error of about 4 m. More complex models did not beat it.

**Tools:** Python, pandas, scikit-learn, XGBoost, TensorFlow, Keras, matplotlib, Jupyter, pytest, GitHub Actions

## Data

- **Source:** [UJIIndoorLoc](https://archive.ics.uci.edu/dataset/310/ujiindoorloc) (UCI, CC BY 4.0): WiFi scans from 3 buildings of Universitat Jaume I, Spain, with 520 access points.
- About 20,000 training scans, plus 1,111 later scans used as the test set.
- The files are not committed; the notebook downloads them on its first run ([data/README.md](data/README.md)).

## Approach

1. Treated "access point not detected" as a very weak signal, because not hearing an access point is location information.
2. Removed duplicate and empty scans from the training file only, and used only the WiFi signals as inputs.
3. Kept scans from the same spot together in group cross-validation, so near copies never sit on both sides of a split.
4. Compared kNN, Random Forest, XGBoost and a Keras neural network against simple baselines, and picked each model by cross-validation.
5. Scored each final model once on the later test file.

## Limitations

- One campus and one later test period; scores drop on the later file, likely because WiFi signals change over time.
- One seed per model, so no spread is reported, and the floor gap between the top models is small.
- Building, floor and position use separate models, not one combined model.

## How to run

Python 3.12 or 3.13 (CI uses 3.12):

```bash
git clone https://github.com/maryam843/wifi-indoor-localization.git
cd wifi-indoor-localization
pip install -r requirements.txt -r requirements-dev.txt jupyter nbconvert
ruff check . && pytest -v
```

Full pipeline (downloads the data, trains, tests once; about 15 minutes): run `notebooks/wifi_indoor_localization.ipynb`.

## Repo structure

```text
notebooks/wifi_indoor_localization.ipynb   full pipeline: data, group CV, models, final test, figures, error analysis
src/encoding.py                            "not detected" encoding and 0 to 1 signal scaling
src/folds.py                               StableGroupKFold: the same group folds on every machine
tests/                                     11 pytest tests for the two modules
results/group_folds.csv                    735 location groups and their fold in the 5-fold and 3-fold splits
figures/                                   4 figures written by the notebook
data/README.md                             download steps, file schema, licence and citation (CSVs not committed)
.github/workflows/ci.yml                   CI: ruff lint and pytest on Python 3.12
pyproject.toml                             pytest and ruff settings
requirements.txt, requirements-dev.txt     pinned libraries and test tools
```

## Licence and credits

Code: MIT licence, see [LICENSE](LICENSE).

Dataset: UJIIndoorLoc, CC BY 4.0, via the UCI Machine Learning Repository (dataset DOI 10.24432/C5MS59). It is not redistributed here.

Torres-Sospedra, J., Montoliu, R., Martínez-Usó, A., Avariento, J. P., Arnau, T. J., Benedito-Bordonau, M., & Huerta, J. (2014).
UJIIndoorLoc: A new multi-building and multi-floor database for WLAN fingerprint-based indoor localization problems.
*2014 International Conference on Indoor Positioning and Indoor Navigation (IPIN)*, 261-270. DOI 10.1109/IPIN.2014.7275492.
