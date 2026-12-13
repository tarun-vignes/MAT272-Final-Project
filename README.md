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

## Run the analysis

1. Open R or RStudio on Windows; some plots use Windows graphics devices.
2. Install `mosaic` with `install.packages("mosaic")`.
3. Set the working directory to the `Submission` folder.
4. Open `Project.R` and run the code section by section.

The original CSV is unchanged by the script. Bootstrap results may vary slightly between runs.
