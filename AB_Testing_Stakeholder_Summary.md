# A/B Testing – Stakeholder Summary
## Evaluating an E-commerce Checkout Redesign

### Business Objective
An e-commerce company wanted to evaluate whether a redesigned checkout page could improve the percentage of visitors completing a purchase.

### Experiment Approach
A randomized A/B testing experiment was simulated using Python.

- **Control Group (A):** Existing checkout page.
- **Treatment Group (B):** Redesigned checkout page.
- **Primary Metric:** Purchase conversion rate.
- **Sample Size:** 3,835 visitors per group.
- **Statistical Significance Level:** 5%.
- **Statistical Power:** 80%.

### Experiment Results

| Performance Metric | Control | Treatment |
|---|---:|---:|
| Conversion Rate | 9.60% | 11.73% |

**Relative conversion improvement:** 22.28%

**Absolute conversion improvement:** 2.14 percentage points.

### Statistical Findings

- Two-proportion Z-test p-value: 0.002418.
- 95% confidence interval for the conversion-rate difference: 0.76 to 3.52 percentage points.
- The result was statistically significant at the 5% level.
- The null hypothesis was rejected.

### Business Recommendation

The simulated results indicate that the redesigned checkout page performed better than the existing page.

The company could consider the redesigned page for further evaluation. Before a real rollout, the experiment should be conducted using actual customer data and reviewed alongside implementation costs and other business metrics.

### Project Limitations

This experiment uses simulated data. The results demonstrate an A/B testing methodology and do not represent measured improvements from a real e-commerce business.

### Tools Used
Python, NumPy, Pandas, SciPy, Statsmodels and Matplotlib.
