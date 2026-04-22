# Employee Pay & Satisfaction Analysis

This repository contains the code and report for investigating **salary equity and job satisfaction** among a cohort of **1 470 employees**.  Using R and tidyverse packages, we analyse relationships between pay, satisfaction and demographic variables, test for gender and departmental differences, and visualise the results.

## Data

The dataset records each employee’s salary, job satisfaction score and demographic details such as gender, department and job role.  Data were cleaned to remove missing values and standardise categorical variables.

Key variables include:

- `salary` – annual salary in GBP.
- `satisfaction` – self‑reported job satisfaction on a Likert scale.
- `gender` – male or female.
- `department` – functional unit within the organisation (e.g. Sales, HR, IT).
- `role` and other categorical factors.

## Methods

The analysis was conducted using **R** and the `tidyverse` and `ggplot2` packages.  Statistical tests employed include:

1. **Correlation analysis** – computed **Pearson correlation** between salary and satisfaction to assess linear association.
2. **Gender pay gap** – performed **two‑sample t‑tests** to compare mean salaries between genders and to test satisfaction differences.  Controlled for department and role using stratified analysis.
3. **Departmental differences** – used **one‑way ANOVA** to test whether mean salaries differ by department.  Applied **Tukey HSD** for post‑hoc pairwise comparisons.
4. **Categorical associations** – conducted **chi‑squared tests** to assess relationships between categorical variables (e.g. department vs satisfaction levels).

Visualisations were created with **ggplot2** to illustrate salary distributions, satisfaction histograms, and box plots by gender and department.

## Results & Insights

- **Correlation:** A moderate positive correlation was observed between salary and job satisfaction, indicating that higher salaries are associated with greater satisfaction but not deterministically so.
- **Gender equity:** T‑tests revealed **no statistically significant gender pay gap** after accounting for department and role.  Average satisfaction scores also did not differ significantly between genders.
- **Departmental variation:** ANOVA identified significant differences in mean salary across departments.  Post‑hoc analysis highlighted departments with higher average pay and others lagging behind.  Satisfaction scores similarly varied, with some departments reporting notably higher satisfaction.
- **Recommendations:** Based on findings, organisations should focus on departments with lower satisfaction and pay to improve retention.  Transparent pay structures and targeted professional development may help reduce disparities.

## Visualisations

The key visualisations from the Employee Pay and Satisfaction analysis are summarised below. Each plot is stored in this repository and helps illustrate important patterns:

- **Age distribution:** A histogram shows employee ages are broadly distributed between the early 20s and 60s, with a mean around 36.9 years and a peak in the 30s and early 40s. This highlights a workforce largely in mid‑career.

  ![Age distribution](employee_vis-000.png)

- **Monthly income distribution:** This histogram displays a positively skewed distribution of monthly income, with most employees earning below the mean (£3,251) and a median income around £2,459, indicating a few high earners drive up the average.

  ![Monthly income distribution](employee_vis-001.png)

- **Commute distance distribution:** The commuting distances histogram reveals most employees travel less than 10 units, with an average of about 9.2 and median 7, suggesting relatively short commutes for the majority.

  ![Commute distances](employee_vis-002.png)

- **Education levels:** A bar chart summarises employee education levels, showing A level or equivalent is the most common qualification (38.9%), followed by higher education degrees (27.1%) and GCSEs (19.2%).

  ![Education levels](employee_vis-003.png)

- **Income versus age:** A scatter plot with a LOESS smoothing line depicts the relationship between age and monthly income. A moderate positive correlation (Pearson’s r ≈ 0.5) indicates that income tends to increase with age, though there is considerable variability.

  ![Income vs age](employee_vis-004.png)

- **Income by sex:** Box plots comparing monthly income by sex demonstrate substantial overlap in distributions, supporting the finding from t‑tests that there is no statistically significant gender pay gap when controlling for department and role.

  ![Income by sex](employee_vis-005.png)

- **Income by education:** Violin plots illustrate the distribution of income across education levels, showing that higher education is associated with higher and more variable income; post‑hoc tests confirm significant salary differences between certain groups.

  ![Income by education](employee_vis-006.png)

These visualisations complement the statistical analyses and provide recruiters with an intuitive understanding of the data's structure and key findings.


## Repository Structure

```
employee-pay-satisfaction-analysis/
├── README.md                                 # Project overview and results
├── LICENSE                                   # MIT Licence
├── DataVisualisationAssign1_single_scored56_60_sanitized.zip  # Sanitised report without personal details
├── employee_vis-000.png – employee_vis-006.png        # Visualisation figures exported from the report
├── src/                                      # R scripts and RMarkdown notebooks for analysis (if included)
 scripts and notebooks performing correlation tests, t‑tests, ANOVA and visualisations.
- The `plots` folder holds images illustrating salary distributions and satisfaction comparisons by gender and de- The `src/` folder (if included) contains R scripts and RMarkdown notebooks used for the statistical analyses and visualisations.
- The visualisation images (`employee_vis-000.png` – `employee_vis-006.png`) are stored in the repository root and illustrate age distribution, income distribution, commute distances, education levels, income versus age, and income comparisons by sex and education.
- The project report is provided as `DataVisualisationAssign1_single_scored56_60.pdf` in the repository root and summarises methods, results and recommendations.
 Usage

To reproduce or extend the analysis:

1. **Clone** the repository:

   ```bash
   git clone https://github.com/Ayesha-code-arch/employee-pay-satisfaction-analysis.git
   cd employee-pay-satisfaction-analysis
   ```

2. **Install R dependencies:** Ensure that R (version 4.0+) and required packages (`tidyverse`, `ggplot2`, `broom`, etc.) are installed.  You can use RStudio or run the following in R:

   ```R
   install.packages(c("tidyverse", "ggplot2", "broom", "car"))
   ```

3. **Run the analysis:** Execute the R script or RMarkdown document in `src/` to load the dataset, perform statistical tests and generate plots.

   ```R
   rmarkdown::render("src/pay_satisfaction_analysis.Rmd")
   ```

   Results and plots will be saved to the `reports/` and `plots/` directories respectively.

## Licence

This project is licensed under the **MIT Licence**.  See the `LICENSE` file for details.

## Acknowledgements

This analysis was undertaken for an MSc Data Science coursework assignment.  Thanks to the course lecturers for guidance on statistical modelling.
