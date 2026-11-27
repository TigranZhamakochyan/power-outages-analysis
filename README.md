# Lights Out: Predicting Power Outage Duration in the U.S.

**Exploratory Data Analysis · Statistical Testing · Machine Learning · Model Evaluation**

An end-to-end data science study of **1,534 major power outage events** in the continental United States (January 2000–July 2016). I explored outage patterns, tested hypotheses about missing data and duration, and compared a linear-regression baseline with a tuned Random Forest regressor.

**Author:** [Tigran Zhamakochyan](https://github.com/TigranZhamakochyan) · Data Science, UC San Diego  
**Dataset:** [Purdue University — Major Power Outage Risks in the U.S.](https://engineering.purdue.edu/LASCI/research-data/outages/outagerisks)  
**Research question:** *What factors are associated with how long a major power outage lasts?*

> [!IMPORTANT]
> **Modeling limitation:** The reported final model uses `CUSTOMERS.AFFECTED`, although the original problem statement describes a prediction made **when an outage begins**. The eventual number of affected customers may not be known at that time. Accordingly, the reported model results should be understood as a **retrospective benchmark**, not a validated at-onset forecasting result. A leakage-safe evaluation is listed under [Next steps](#next-steps).

## At a glance

| | Summary |
|---|---|
| **Data** | 1,534 major U.S. outage records; 2000–2016 |
| **Tasks** | Data cleaning, EDA, missingness analysis, hypothesis testing, regression, error comparison |
| **Baseline** | Linear regression using `CAUSE.CATEGORY` and `MONTH` |
| **Final reported model** | Random Forest regression with categorical, quantitative, and engineered time features |
| **Evaluation metric** | Root Mean Squared Error (RMSE), in minutes; lower is better |
| **Reported RMSE** | Baseline **5,289.73** → Random Forest **4,751.60** minutes (**10.2%** reduction) |

**Why RMSE?** Outage durations are highly skewed. RMSE places more weight on large prediction errors than MAE, in **either** direction; it does not specifically penalize underestimation more than overestimation.

## Project workflow

1. **Data preparation:** Parse the source Excel spreadsheet, clean missing and zero-coded entries, and combine start/restoration timestamps.
2. **Exploratory analysis:** Compare outage causes, duration distributions, seasonality, and customer impact.
3. **Statistical inference:** Investigate missingness with permutation tests and compare weather vs. non-weather outage durations.
4. **Predictive modeling:** Establish a linear baseline, engineer features, and tune a Random Forest using grid search and cross-validation.
5. **Evaluation:** Compare reported RMSE and examine performance by state-population group.

## Dataset and preparation

The data were assembled by researchers at Purdue University and cover major outages across the continental U.S. from January 2000 through July 2016. The original source contains a variety of outage, weather, electricity, geographic, and demographic variables.

**Target:** `OUTAGE.DURATION` (minutes).

Selected fields:

| Variable | Role / description |
|---|---|
| `OUTAGE.DURATION` | Recorded outage duration; target |
| `CAUSE.CATEGORY` | Recorded cause, e.g. severe weather or intentional attack |
| `CLIMATE.REGION` / `CLIMATE.CATEGORY` | Region and broad climatic conditions |
| `ANOMALY.LEVEL` | Oceanic Niño Index anomaly level |
| `MONTH` / `OUTAGE.START` | Seasonal and time-of-day information |
| `POPULATION` / `POPPCT_URBAN` | State population and urban-population proportion |
| `CUSTOMERS.AFFECTED` | Number of customers affected; **potentially unavailable at onset** |

### Cleaning steps

- Read the Excel file, skipping the metadata lines and removing an extra header and the `variables` column.
- Merge separate outage-start and restoration date/time fields into timestamps.
- Treat selected zero-coded values (`OUTAGE.DURATION`, `CUSTOMERS.AFFECTED`, `DEMAND.LOSS.MW`) as missing, following this project's cleaning assumptions.
- Correct numeric types and preserve missing months with nullable integer dtype.
- Retain 21 columns relevant to the analysis and modeling.

> Zero-to-missing conversions are analytical assumptions. They should be rechecked against the source codebook when reproducing the results.

## Exploratory data analysis

### Distribution and seasonality

- **Severe weather** was the most frequent cause in the original cause-count visualization (**763** records), followed by **intentional attacks** (**418**). These counts may differ from summaries restricted to records with valid duration.
- Outage duration is **right-skewed**: many outages are relatively short, with some exceptionally long events.
- In the reported monthly summary, **December and September** showed the longest median durations (roughly 26 hours).
- The cause-level summary showed **fuel supply emergencies** with a particularly high median outage duration (**66 hours**) in the analyzed subset.

**Explore the original exported charts:**

| Visualization | HTML chart file |
|---|---|
| Outages by cause category | [`assets/cause_bar.html`](assets/cause_bar.html) |
| Duration distribution | [`assets/duration_hist.html`](assets/duration_hist.html) |
| Duration by cause category | [`assets/box_cause.html`](assets/box_cause.html) |
| Median duration by month | [`assets/monthly_duration.html`](assets/monthly_duration.html) |

> GitHub README pages do **not** render embedded `<iframe>` charts. These links open the chart files in the repository; download the `.html` files and open them in a browser to view the interactive exports. A separately deployed gallery could make them accessible in one click.

### Cause-level summary

The following are results reported from the project's analyzed subset (durations in hours).

| Cause category | Events | Mean duration | Median duration |
|---|---:|---:|---:|
| Fuel supply emergency | 38 | 225 | 66 |
| Severe weather | 741 | 65 | 41 |
| Public appeal | 69 | 24 | 8 |
| Equipment failure | 54 | 31 | 4 |
| System operability disruption | 120 | 12 | 4 |
| Intentional attack | 332 | 9 | 2 |
| Islanding | 44 | 3 | 1 |

Notice the gap between the mean and median for fuel supply emergencies. This suggests a few very long events strongly affect the average.

## Missing-data analysis

### Is `DEMAND.LOSS.MW` missing not at random?

The dataset has **901 missing demand-loss values** in the project analysis. I discussed whether missingness might depend on event severity or utility reporting practices. This is a **plausible NMAR hypothesis**, not something the observed data alone can establish. Information about the reporting utilities would help investigate it.

### Does outage-duration missingness depend on other columns?

I used permutation tests with **total variation distance (TVD)** as the statistic:

| Test | Observed TVD | Reported p-value | Interpretation at α = 0.05 |
|---|---:|---:|---|
| Missing duration vs. `CAUSE.CATEGORY` | 0.469 | 0.0 | Evidence of dependence |
| Missing duration vs. `MONTH` | 0.143 | 0.182 | Insufficient evidence of dependence |

A permutation p-value printed as `0.0` means no equally extreme result was seen at the reported simulation precision; it does **not** mean the true p-value is exactly zero.

**Chart files:** [Cause missingness test](assets/tvd_cause.html) · [Month missingness test](assets/tvd_month.html)

## Hypothesis test: Do severe-weather outages last longer?

I compared average duration for severe-weather outages with all other causes.

- **Null hypothesis:** Mean severe-weather duration equals mean non-weather duration.
- **Alternative:** Mean severe-weather duration is greater.
- **Test statistic:** Difference in sample means (weather − non-weather).

| Group | Mean duration |
|---|---:|
| Severe weather | 3,899.71 minutes |
| Non-weather | 1,499.85 minutes |
| **Observed difference** | **2,399.86 minutes** |

The permutation p-value was reported as **0.0**. At the 5% significance level, the result provides evidence that the severe-weather group had a higher mean duration. This is an association, **not a causal finding**.

[View hypothesis-test chart file](assets/hyp_test.html)

## Predictive modeling

### 1. Baseline — Linear Regression

The baseline uses:

- `CAUSE.CATEGORY`: one-hot encoded, with one reference category dropped.
- `MONTH`: numeric month.

**Reported RMSE: 5,289.73 minutes.**

### 2. Final reported model — Random Forest Regression

The more complex model uses:

| Feature group | Variables / transformations |
|---|---|
| Categorical | `CAUSE.CATEGORY`, `CLIMATE.REGION`, `CLIMATE.CATEGORY` (one-hot encoded) |
| Quantitative | `ANOMALY.LEVEL`, `CUSTOMERS.AFFECTED`, `POPPCT_URBAN` (standard scaled) |
| Population | `LOG_POPULATION` |
| Seasonal | `MONTH_SIN`, `MONTH_COS` |
| Time of day | `HOUR_SIN`, `HOUR_COS` |
| Calendar / operations | `IS_WEEKEND`, `IS_BUSINESS_HOURS` |

Hyperparameters were selected using `GridSearchCV` with 5-fold cross-validation. The reported best configuration was:

```python
RandomForestRegressor(
    n_estimators=300,
    max_depth=None,
    min_samples_leaf=1,
    criterion="squared_error",
)
```

### Reported results

| Model | RMSE (minutes) |
|---|---:|
| Linear Regression baseline | 5,289.73 |
| Tuned Random Forest | **4,751.60** |
| Difference | **538.13 fewer minutes (10.2%)** |

These figures come from the original project report. **They have not been reproduced here.** The baseline notebook code drops missing values only from the baseline feature/target columns, while the final model drops missing values from a larger set of columns. Using the same random seed (`random_state=50`) therefore **does not make these the same test cases**, so the reported 10.2% difference is a descriptive comparison, not a controlled head-to-head estimate of improvement. In addition, the final model uses `CUSTOMERS.AFFECTED`, which may not be known at outage onset. A like-for-like, prediction-time-safe evaluation is needed before claiming operational performance gains.

## Performance across population groups

To examine whether errors differed across state-population groups, I compared RMSE in states above versus below the median population:

| Group | RMSE |
|---|---:|
| Higher-population states | 5,941.34 minutes |
| Lower-population states | 3,039.46 minutes |
| Absolute difference | 2,901.88 minutes |

A permutation test for the group difference produced a **reported p-value of 0.212**. At α = 0.05, this is *insufficient evidence to reject equal error performance*; it does **not** establish that the model is fair or equally accurate across the groups.

> The values in the table are taken from the executed output in the exported notebook (page 25). The written conclusion on pages 26–27 lists different group RMSE values; the executed output is used here, while the inconsistency should be checked against the original notebook.

[View population-group evaluation chart file](assets/fairness.html)

## Technologies and methods

**Python**, **pandas**, **scikit-learn**, regression, preprocessing pipelines, one-hot encoding, feature engineering, cross-validation, hyperparameter tuning, permutation tests, and interactive HTML charts.

## Repository contents

```text
power-outages-analysis/
├── README.md                        # Analysis, findings and limitations
├── power_outages_analysis.ipynb      # Original analysis notebook, with portable dataset path
├── us_power_outages_2000_2016.xlsx  # Source dataset
├── requirements.txt                 # Python dependencies
├── assets/                          # Previously exported interactive HTML charts
└── _config.yml                      # Repository / site configuration
```

### Run the analysis locally

1. Clone this repository and open its folder.
2. Use Python 3.10+ and install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open [`power_outages_analysis.ipynb`](power_outages_analysis.ipynb) using JupyterLab or VS Code and run the cells from top to bottom. The notebook reads [`us_power_outages_2000_2016.xlsx`](us_power_outages_2000_2016.xlsx) from the same folder.

The notebook includes the **original saved outputs and reported results**; its local dataset path was updated and an unused course-specific import was disabled. Execution has **not** been independently rerun in this repository. The notebook writes Plotly HTML charts to the current working directory; earlier exported copies are in `assets/`.

### Reproducibility status

The dataset, analysis notebook, and dependency list are included. Re-running the analysis should be possible in a compatible Python environment, but a complete fresh-run verification and a prediction-time-safe model evaluation remain to be done. See [Next steps](#next-steps).

## Next steps

- [ ] **Resolve prediction-time leakage:** Remove `CUSTOMERS.AFFECTED` (and assess when `CAUSE.CATEGORY` becomes available), then refit and report the leakage-safe test RMSE.
- [x] **Publish the notebook and dataset:** Source analysis, input data, and a `requirements.txt` are now tracked in the repository.
- [ ] **Document evaluation:** Compare baseline and final models on the same held-out events; document the train/test split, any preprocessing fit boundaries, random state, and cross-validation protocol.
- [ ] **Make charts easy to preview:** Add PNG screenshots to the README or deploy the HTML charts as a browsable gallery.
- [ ] **Test robustness:** Consider temporal or region-based validation and additional error metrics such as MAE.

## Data credit and references

- [Purdue University Laboratory for Advancing Sustainable Critical Infrastructure — Outage Risks Dataset](https://engineering.purdue.edu/LASCI/research-data/outages/outagerisks)
- [Data on major power outage events in the continental U.S. (Data in Brief, 2018)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6141375/)

---

**Created by [Tigran Zhamakochyan](https://github.com/TigranZhamakochyan)** · [Portfolio](https://tigranzhamakochyan.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/tigran-zhamakochyan/)