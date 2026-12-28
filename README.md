# Restaurant Data Analysis and Rating Prediction

**Shashi Ranjan Kumar** · Data Science internship project at Cognifyz IT Solutions Pvt. Ltd.

How much does a zero rating change the story? In this dataset of 9,551 restaurants, all 2,148 zero scores were labelled “Not rated”. Including them lowered the mean from **3.44 to 2.67**. I kept those restaurants for coverage analysis and used the 7,403 rated restaurants for prediction.

## What I found

- **Geography.** I mapped 9,054 records after checking coordinate ranges and excluding suspected placeholders at (0, 0). New Delhi alone accounted for 5,240 mapped restaurants, so the map reflects uneven dataset coverage.
- **Cuisines.** Restaurants serving North Indian food had the most associated votes (595,981). Brazilian cuisine had the highest mean rating (4.34 across 23 rated restaurants) among cuisines with at least 20 rated records. Each restaurant contributes to every cuisine it lists, so vote totals overlap.
- **Prediction.** Random Forest had the lowest test error. Its predictions differed from the recorded ratings by **0.31 rating points on average** in absolute terms.

## Model comparison

I used the same 80/20 split for all three models, with 5,922 training records, 1,481 test records and a random seed of 42. I fitted the country encoder on the training set and excluded rating text and colour because they reveal the target.

| Model | MAE ↓ | MSE ↓ | RMSE ↓ | R² ↑ |
|---|---:|---:|---:|---:|
| Linear Regression | 0.3503 | 0.1970 | 0.4439 | 0.3629 |
| Decision Tree | 0.3296 | 0.1816 | 0.4261 | 0.4129 |
| **Random Forest** | **0.3061** | **0.1547** | **0.3933** | **0.4998** |

The results describe one random split. A useful next test would hold out entire cities to see how well the model generalizes to new locations.

[Model scores](Model_Comparison.csv) · [Feature correlations](Correlation_Matrix.csv)

## Explore the notebooks

| Notebook | Main question |
|---|---|
| [1.1 · Data preparation](Level_1_Task_1.ipynb) | Which values are missing, and how should zero ratings be handled? |
| [1.2 · Descriptive statistics](Level_1_Task_2.ipynb) | Which cities and cuisines appear most often? |
| [1.3 · Geospatial analysis](Level_1_Task_3.ipynb) | Where do restaurant locations cluster? |
| [3.1 · Predictive modeling](Level_3_Task_1.ipynb) | Which regression model achieves the lowest test error? |
| [3.2 · Customer preferences](Level_3_Task_2.ipynb) | How do cuisine rankings change between total votes and mean ratings? |
| [3.3 · Visualization](Level_3_Task_3.ipynb) | How do ratings vary with price, delivery, booking and votes? |

## Run locally

1. Download the repository and open a terminal in the extracted folder. Use Python 3.12 in a fresh virtual environment.
2. Place an authorized copy of the Cognifyz restaurant dataset beside the notebooks. The first notebook expects `Dataset .csv` with a space before the dot. The raw CSV is separate from this repository.
3. Install the dependencies and launch Jupyter.

```bash
python -m pip install -r requirements.txt
python -m notebook
```

4. Run [Level 1, Task 1](Level_1_Task_1.ipynb) from top to bottom to create `Cleaned_Dataset.csv`. The other five notebooks read that file and can then run independently.
5. For interactive maps, run Level 1, Task 3 and open the generated HTML files in a browser. Map tiles and supporting scripts may need internet access.
