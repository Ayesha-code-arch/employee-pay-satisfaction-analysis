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

## Repository Structure

```
employee‑pay‑satisfaction‑analysis/
├── README.md      # Project overview and results
├── LICENSE        # MIT Licence
├── data/          # Placeholder for (anonymised) dataset or synthetic example
├── src/           # R scripts and RMarkdown notebooks for analysis and visualisations
├── plots/         # Generated figures (PDF/PNG) created by the R scripts
└── reports/       # Project report summarising methods and conclusions
```

- The `src` folder contains R scripts and notebooks performing correlation tests, t‑tests, ANOVA and visualisations.
- The `plots` folder holds images illustrating salary distributions and satisfaction comparisons by gender and department.
- The `reports` directory may include a PDF or Word document detailing the analysis and recommendations.

## Usage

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
