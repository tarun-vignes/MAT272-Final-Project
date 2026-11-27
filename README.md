# MAT 272 Final Project

A statistical analysis of fuel economy using a sample of 500 gasoline vehicles from EPA data. The project explores how combined miles per gallon (MPG) relates to drive type, transmission, fuel grade, and engine displacement.

## Analysis overview

- **Descriptive statistics:** Summaries and visualizations of combined MPG, engine displacement, and vehicle categories.
- **Group comparisons:** Fuel economy comparisons by front-wheel drive (FWD) versus rear-wheel drive (RWD), automatic versus manual transmission, and regular versus premium fuel.
- **Statistical inference:** A confidence interval for mean MPG, a two-sample t-test for FWD versus RWD, and bootstrap confidence intervals.
- **Correlation and regression:** A linear model predicting combined MPG from engine displacement, with correlation tests and residual diagnostics.

## Project files

- [Project.R](./Project.R) — R code for the analysis and plots.
- [EPA_Gasoline_FWD_RWD_Sample500.csv](./EPA_Gasoline_FWD_RWD_Sample500.csv) — Dataset used in the project.
- [Section 1](./Final_Project_Section1.docx), [Section 2](./Final_Project_Section2.docx), [Section 3](./Final_Project_Section3.docx), and [Section 4](./Final_Project_Section4.pdf) — Written project reports.

## Running the analysis

1. Open R or RStudio on Windows. The script uses Windows graphics windows for some plots.
2. Install the required packages once:

   ```r
   install.packages(c("mosaic", "lessR"))
   ```

3. Set your working directory to this project folder so R can find the CSV file.
4. Open `Project.R` and run it section by section to view the statistics and plots.

The script leaves the original CSV unchanged. Bootstrap results may vary slightly between runs because resampling is random.
