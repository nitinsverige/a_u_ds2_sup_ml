# Who Counts as a Professional Developer? (Stack Overflow Developer Survey for 2025)

Can a handful of profile questions (age, education, employment, work experience, how someone learns to code) predict whether a survey respondent is a professional developer? 
This project answers that with a Decision Tree (DT) and a Random Forest (RF) using CRISP-DM process.

**Blog post:** <https://medium.com/@nitin.nebula/who-counts-as-a-professional-developer-f15cfdd9a3e2?postPublishedType=repub>

## Motivation

Stack Overflow is a question-and-answer website for computer programmers and learning enthusiasts.
This website also publishes surveys on its user base. For this exercise, we looked into what separates professionals from hobbyists, 
students and retirees, so that it would help community managers, recruiters, and researchers interpret survey results correctly. 

The project answers four questions:

1. What are the most important features, what do they mean, and how do they drive the prediction?
2. What unusual or creative insights does the data hold?
3. How accurate are the models?
4. What does the model predict in a creative, new scenario?

## Libraries used

Python 3.10+ with `pandas`, `numpy`, `seaborn`, `matplotlib` and `scikit-learn` (see `requirements.txt`). 
Results in this README were produced with pandas 3.0, scikit-learn 1.9 and matplotlib 3.11.

## Data

Stack Overflow Annual Developer Survey 2025 (`results_25.txt`, 49,191 rows x 172 columns): <https://github.com/StackExchange/Survey/tree/main/packages/archive/2025>

The file is about 140 MB, above GitHub's 100 MB limit, so **it is not stored in this repo** (`data/` is git-ignored). 
We have uploaded the zipped data file in data folder as a back up.
You could download it and save it as `data/results_25.txt` before running the ipynb notebook.

## Files in this repository

| File | Description |
|---|---|
| `data` | Keeps the zipped txt raw data file |
| `.gitignore` | Keeps the large raw data file out of the repo |
| `README.md` | Motivation, libraries, files, results, acknowledgments |
| `requirements.txt` | Python dependencies |
| `stackexchange2025_work.ipynb` | Main Jupyter notebook: EDA, cleaning, Decision Tree, Random Forest, evaluation, scenario |



my-project/
│
├── data/
│   └── zipped sample.csv # Original datasets (not uploaded)
│
├── .gitignore
├── README.md
├── requirements.txt
└── stackexchange2025_work.ipynb


## How the work follows CRISP-DM

1. **Business understanding:** the four questions above.
2. **Data understanding:** counts, missing values and class balance of the first 8 columns; distributions and "% professional developer" by group.
3. **Data preparation:**
   * Target `y = 1` if `MainBranch` is "I am a developer by profession", else 0. Predictors: `Age`, `EdLevel`, `Employment`, `EmploymentAddl`, `WorkExp`, `LearnCodeChoose`.
   * **Missing values:** the main models drop rows with a missing value in these columns (49,191 to 40,056 rows). This is simple, but it is *not neutral*: 6,298 rows had no `WorkExp` and only 40% of them are professional developers (81% when answered), so dropping them raises the developer share from 76% to 81%. A follow-up keeps all rows by imputing (see Q3).
   * **Categorical variables:** one-hot encoding (`handle_unknown="ignore"`), because the models cannot read text and the categories have no natural order. `WorkExp` is numeric and passed through.
   * **Class imbalance:** stratified train/test split (80/20); the Random Forest also uses `class_weight="balanced"`.
4. **Modeling:** Decision Tree (`max_depth=5`) and Random Forest (200 trees, `max_depth=10`, balanced).
5. **Evaluation:** accuracy, precision, recall, F1, ROC-AUC, confusion matrices, a threshold sweep and 5-fold cross-validation.
6. **Deployment/communication:** a four-person what-if scenario and a short blog post.

## Summary of results

**Q1 - Most important features.** Random Forest importance ranks: employed, student, years of work experience, "new to coding or a student" and retired. Importance says how much a feature is used, not the direction; the direction comes from the group rates: Employed 86% professional developers, Student 44%, Retired 19%.

**Q2 - Unusual insights.**
* A **blank** `WorkExp` is itself a signal: 40% professional developers vs 81% when answered.
* Years of experience follow an inverted U: 87% at 6-10 years, 71% at 1-2 years, 41% beyond 50 years.
* Age 65+ is 46% professional vs 87% for ages 25-34.

**Q3 - Accuracy** (test set of 8,012 rows; always guessing "developer" is 81.4% accurate):

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | 5-fold ROC-AUC |
|---|---|---|---|---|---|---|
| Decision Tree | 0.831 | 0.843 | 0.974 | 0.904 | 0.663 | 0.662 +/- 0.004 |
| Random Forest (balanced) | 0.757 | 0.886 | 0.804 | 0.843 | 0.737 | 0.732 +/- 0.006 |

(Precision, recall and F1 are for the *developer* class.) The Decision Tree beats baseline by only 1.7 points and finds just 20% of non-developers; 
balanced Random Forest finds 55% of them but is less accurate overall. 
Keeping all 49,191 rows with imputation raised RF's ROC-AUC to 0.78 (5-fold 0.787), so dropping rows cost real signal. 
Accuracy values from that experiment are not comparable with the table above because baseline changes to 76%.

**Q4 - Scenario.** Four new community members, scored by the balanced Random Forest:

| Profile | Score | Prediction |
|---|---|---|
| Mid-career employee, 6 years' experience | 0.69 | Professional developer |
| Freelancer, 12 years' experience | 0.57 | Professional developer |
| Full-time student, 1 year | 0.11 | Not professional developer |
| Retired veteran, 40 years | 0.12 | Not professional developer |

Because of class weighting scores could be read as a relative ranking, not exact probabilities.

## Limitations

* The model is only moderately accurate (ROC-AUC 0.66-0.79); it is a rough guide, not a classifier to make decisions about individuals.
* Only 6 of 172 columns are used, and "not a professional developer" mixes hobbyists, learners, students and former developers.
* Respondents are self-selected Stack Overflow users, so results do not describe all developers.
* The Decision Tree has no class weights while the Random Forest does, so the comparison is not like-for-like.

## Acknowledgments

* Stack Overflow (Stack Exchange) for 2025 Developer Survey data
* Course project instructions (CRISP-DM blog-post project)

