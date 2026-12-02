# Assignment 11 – Image Classification Using Random Forest

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst (BIA), Willis College
**Student:** Meryulis Zambrano

## Project overview
This project builds a **Random Forest** model that classifies images into 5 categories: pizza, dalmatian, sunflower, soccer ball and dollar bill. It covers data preprocessing, hyperparameter tuning with GridSearchCV, model evaluation, feature importance, prediction on new images and a bonus comparison with **SVM**.

**Dataset:** 309 colour images, public repository
https://github.com/Abhishek-Arora/Image-Classification-Using-SVM

## Files
| File | Description |
|---|---|
| `Assignment_11_Image_Classification_Random_Forest.ipynb` | Google Colab notebook with code, comments and outputs |
| `Assignment_11_Notebook.pdf` | Notebook exported to PDF with outputs |
| `Assignment_11_Report.pdf` | 2-page report (dataset, methodology, results, deployment strategy) |

## Main results
| Metric (test set, 93 images) | Random Forest | SVM |
|---|---|---|
| Accuracy | 0.76 | 0.72 |
| F1 score (weighted) | 0.76 | 0.71 |
| Cross-validation accuracy | 0.73 | 0.78 |

Best Random Forest parameters: `n_estimators=200`, `max_depth=None`, `min_samples_split=5`, `min_samples_leaf=1`.

## How to run the notebook
1. Open the `.ipynb` file in [Google Colab](https://colab.research.google.com/) (File > Upload notebook, or open it from GitHub).
2. Click **Runtime > Run all**.
   - The first cell installs `gitpython` and `scikit-image`.
   - The notebook clones the image repository automatically (no manual download needed).
3. Optional: in section 5.2 you can upload your own image to get a prediction.

It also runs in local Jupyter with: Python 3, numpy, pandas, matplotlib, scikit-learn, scikit-image, gitpython, joblib.

## AI use disclosure
AI tools (Claude) were used to support code development, code review, visualizations and report writing.
