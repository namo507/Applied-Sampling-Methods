# Applied sampling in R

How should a survey spend its next 100 interviews? In [the graduate salary exercise](HW2_625-1.qmd), a sample allocated by department size gives Business **35 interviews**. Allowing for the wider spread of salaries in that department raises its allocation to **46**. The total sample stays at 100. What changes is the precision of the estimate.

These Quarto notebooks follow that question from simple random sampling through stratification, clustering and two-stage selection. They pair the algebra with R calculations so readers can see where the design enters the standard error.

## The allocation decision

```mermaid
flowchart TD
    A["Five departments and 570 graduates"] --> B["Set a budget of 100 interviews"]
    B --> C["Proportional allocation by department size"]
    B --> D["Neyman allocation by size and salary spread"]
    C --> E["Estimate variance of the stratified mean"]
    D --> E
    E --> F["Compare precision at the same sample size"]
```

The distinction matters in practice. Proportional allocation gives each graduate roughly the same chance of selection. With equal costs per interview, Neyman allocation directs more interviews toward strata that contribute more uncertainty. The workbook uses preliminary department statistics to compare those choices before drawing a sample.

## Four more design questions

| Question | Where to look |
| --- | --- |
| How much can a sample mean vary? | [HW1](HW1.qmd) draws 20 records from a 2,920-record frame, repeats the draw and works through confidence intervals and sample size requirements. |
| Can related measurements improve estimation? | [HW3](HW3_625_Changes.qmd) moves from cluster totals to diameter, height and timber volume for [31 black cherry trees](cherry.csv). |
| Is it better to visit more clusters or interview more people per cluster? | [HW4](HW4_625.qmd) compares two ways of tripling the sample using the design effect and within-cluster similarity. |
| How does a geographic frame become a sample? | [HW5](HW5.qmd) allocates blocks across four Michigan strata, then works through systematic selection with probability proportional to estimated size and within-block sampling. [Read the worked PDF](HW5.pdf). |

One useful frame check in HW5 is to filter the [PPeS worksheet](SM%20625%20Homework%205%20PPeS%20%26%20Stratified%20PPeS%20frames%20winter%202025.xlsx) to rows with a block ID before computing cumulative size. The row containing 93,479 occupied units is the worksheet total. Including it explains the apparent oversized unit in the saved output.

## Revisit the calculations

Start with R, Quarto and `readxl` for the Excel inputs. From the repository root, render the allocation example to HTML with `quarto render HW2_625-1.qmd --to html`. Some other notebooks refer to a local Downloads folder. Point those reads at the corresponding files in this directory. Rendering to PDF also requires a TeX installation.

[Midterm functions](Midsemcodes.qmd) and [worked practice](Midsemsamplepaper.qmd) collect shorter examples, including inclusion probabilities, weights and effective sample size. [SURV625_FInal.qmd](SURV625_FInal.qmd) revisits the initial simple random sample.

Namit Shrivastava · SURV 625, Applied Sampling · Joint Program in Survey Methodology, University of Maryland · 2025
