# CI/CD Pipeline for Sentiment Analysis Model

This repository contains a Continuous Integration pipeline for an ML sentiment analysis model using GitHub Actions and MLflow.

---
## Project Structure
```text

cicd-ml-pipeline/
├── data/
│   ├── reviews.csv
│   └── reviews_fail.csv          (optional, for testing the fail case)
├── .github/
│   └── workflows/
│       └── main.yml
├── .gitignore
├── requirements.txt
├── train.py
└── README.md
```

---

## How the Pipeline Works

- On every push to the `main` branch, GitHub Actions automatically:
  1. Checks out the code
  2. Sets up Python 3.10
  3. Installs dependencies from `requirements.txt`
  4. Runs `train.py` (trains the model and applies the accuracy validation gate)
  5. Uploads MLflow artifacts if the model passes the threshold (≥ 60% accuracy)

## Local Testing

```bash
pip install -r requirements.txt
python train.py
```

---

## Validation Gate
The training script fails the pipeline if model accuracy falls below 0.60.

---
## Author

GitHub: https://github.com/sidhuairvizag
Repo: https://github.com/sidhuairvizag/supermarket-retail-sales-analysis-sql-powerbi






