# MAT 272 Final Project

A statistical study of fuel economy in a sample of 500 gasoline vehicles, examining combined MPG alongside drive type, transmission, fuel grade, and engine displacement.

## Final submission

The [Submission](./Submission) folder contains the completed project:

- [Final report](./Submission/Final%20Project%20-%20Fuel%20Economy%20of%20Gasoline%20Vehicles.pdf)
- [Poster (PDF)](./Submission/Final%20Project%20Poster.pdf) and [PowerPoint](./Submission/Final%20Project%20Poster.pptx)
- [R analysis code](./Submission/Project.R)
- [Vehicle dataset](./Submission/EPA_Gasoline_FWD_RWD_Sample500.csv)

The analysis includes descriptive statistics and plots, group comparisons, t-tests and bootstrap confidence intervals, and correlation and linear regression with diagnostic plots.

## Section branches

Earlier project stages are preserved separately:

- [Section 1](https://github.com/tarun-vignes/MAT272-Final-Project/tree/section-1)
- [Section 2](https://github.com/tarun-vignes/MAT272-Final-Project/tree/section-2)
- [Section 3](https://github.com/tarun-vignes/MAT272-Final-Project/tree/section-3)
- [Section 4](https://github.com/tarun-vignes/MAT272-Final-Project/tree/section-4)

Each branch contains its section report, dataset, and the analysis code available at that stage.

## Run on macOS or Windows

Install R and, optionally, RStudio. The analysis uses the `mosaic` package; install it once from the R console:

```r
install.packages("mosaic", repos = "https://cloud.r-project.org")
```

### In RStudio or the R console

1. Download or clone this repository.
2. Set the working directory to the `Submission` folder. In RStudio, use **Session > Set Working Directory > Choose Directory**. Choose the folder containing both `Project.R` and the CSV.
3. Open `Project.R` and run it from the top, section by section. Alternatively, run the complete script from the R console:

   ```r
   source("Project.R", echo = TRUE)
   ```

Plots appear in RStudio's **Plots** pane, or in graphics windows when using R directly. Use the Plots pane's back/forward arrows to browse figures.

### From a terminal

On either macOS or Windows, change into the `Submission` folder and run:

```sh
Rscript --vanilla Project.R
```

This prints the statistical output and saves all figures in a multipage `Project-plots.pdf` in that folder. Rscript must be on your PATH. On Windows, you can instead run the full path to your installed version from PowerShell, for example:

```powershell
& "C:/Program Files/R/R-4.6.1/bin/Rscript.exe" --vanilla Project.R
```

Use your own installed R version in that path. If the CSV cannot be found, check that your working directory is `Submission`.

The script checks for 500 unique vehicle records and finite MPG/displacement values. It leaves the original CSV unchanged and uses a fixed random seed for reproducible bootstrap results.

### Validation

The complete script was run successfully with R 4.6.1 on Windows, including both 10,000-sample bootstrap analyses, regression, and diagnostic plots. Mean combined MPG was 23.712, the displacement/MPG correlation was approximately -0.816, and regression R-squared was approximately 0.666. Plotting uses portable R graphics functions; a native macOS run has not been tested.
