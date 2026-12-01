# A/B Testing and Experiment Design Using Python

## Project Overview
This project demonstrates how A/B testing can be used to evaluate whether a redesigned e-commerce checkout page improves purchase conversion.

A randomized experiment was simulated using Python to compare an existing checkout page (Control Group) with a redesigned checkout page (Treatment Group).

## Business Problem
An e-commerce company wants to determine whether a new checkout design increases the percentage of visitors who complete a purchase.

## Experiment Objectives
- Compare conversion rates between two checkout designs.
- Calculate the required sample size using statistical power analysis.
- Perform hypothesis testing to evaluate statistical significance.
- Estimate the difference using a 95% confidence interval.
- Provide an evidence-based business recommendation.

## Tools and Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Statsmodels
- Google Colab

## Experiment Design

| Parameter | Value |
|---|---|
| Control conversion assumption | 10% |
| Expected treatment conversion | 12% |
| Significance level | 5% |
| Statistical power | 80% |
| Allocation ratio | 1:1 |
| Experiment type | Randomized A/B test |

## Methodology
1. Defined the business problem and experiment hypotheses.
2. Calculated the required sample size using statistical power analysis.
3. Simulated randomized control and treatment groups.
4. Calculated conversion rates and conversion lift.
5. Conducted a two-proportion Z-test.
6. Estimated a 95% confidence interval for the conversion-rate difference.
7. Visualized the results and prepared a business recommendation.

## Key Results

| Metric | Result |
|---|---:|
| Required sample size per group | 3,835 |
| Total sample size | 7,670 |
| Control conversion rate | 9.60% |
| Treatment conversion rate | 11.73% |
| Absolute conversion lift | 2.14 percentage points |
| Relative conversion lift | 22.28% |
| Z-test p-value | 0.002418 |
| 95% Confidence Interval | 0.76 to 3.52 percentage points |

## Statistical Interpretation

The p-value of 0.002418 is below the 0.05 significance level. Therefore, the null hypothesis was rejected.

The 95% confidence interval for the treatment-minus-control conversion-rate difference is approximately 0.76 to 3.52 percentage points. Since the interval does not include zero, the results support a positive difference between the two groups.

## Business Recommendation

Based on the simulated experiment, the redesigned checkout page is a promising option because it achieved a higher conversion rate than the existing page.

A real business should validate this result using actual customer data and consider implementation costs, user experience and other business metrics before adopting the redesign.

## Limitations
- The experiment uses simulated data rather than actual customer behavior.
- The results demonstrate statistical analysis skills, not verified commercial improvements.
- The conclusion depends on the assumptions used for sample-size calculation and simulation.

## Skills Demonstrated
- Experiment design
- Randomization
- Statistical power analysis
- Sample-size calculation
- Hypothesis testing
- Two-proportion Z-test
- Confidence interval estimation
- Data visualization
- Evidence-based business recommendations
