# Image Count and Recorded Sharing of Mashable Articles

**A reproducible editorial analytics project | Python · Statistical Inference · Experiment Design**

This project examines whether the number of images in an article is associated with recorded social sharing, and whether an editorial team should prioritize an image-count category for a follow-up experiment.

**Author:** Nguyễn Thị Thu Hiền  
**Context:** Academic project, University of Economics and Law, VNU-HCM.

## Business question

How does recorded sharing differ among articles with 0, 1, and 2+ images after accounting for content channel, article length, and publication timing?

A category is prioritized only if it has both an adjusted geometric-mean advantage of at least 10% and a Bonferroni-adjusted p-value below 0.05 against **each** alternative category.

## Dataset

- Source: [Online News Popularity — UCI Machine Learning Repository](https://doi.org/10.24432/C5NS3V).
- Analytical sample: 39,644 Mashable articles (2013–2014); 61 raw variables.
- Image groups: 0 images (6,987), 1 image (18,119), and 2+ images (14,538).
- All observations retained; the original CSV is validated against a reference SHA-256 checksum.

The public UCI metadata reports a different nominal record count (39,797); this project uses the 39,644 rows in the actual reference CSV.

## Analytical approach

1. Data cleaning, integrity checks, feature engineering and exploratory visualization.
2. Multiple linear regression on log recorded shares, controlling for content channel, nonlinear article length and zero-length records, with publication-day fixed effects.
3. Publication-day-clustered standard errors (724 clusters), pairwise Bonferroni-adjusted inference and simultaneous-family confidence intervals.
4. Unadjusted and controls-only benchmarks, sensitivity analyses, residual and influence diagnostics, and independent numerical verification.
5. Decision audit and illustrative randomized experiment design.

## Key findings

| Image-count comparison | Adjusted difference in geometric-mean recorded shares | 95% family confidence interval | Adjusted p-value |
| --- | ---: | ---: | ---: |
| 0 vs. 1 | +12.44% | +8.16% to +16.89% | < 0.0001 |
| 2+ vs. 1 | +17.06% | +13.88% to +20.33% | < 0.0001 |
| 2+ vs. 0 | +4.11% | −0.21% to +8.61% | 0.0687 |

![Adjusted comparisons from the original analysis notebook](figures/figure02_primary_comparisons.png)

**Decision:** No image-count category satisfies both decision criteria against both alternatives. The conclusion is consistent across the reported sensitivity analyses.

**Recommendation:** Retain editorial judgment and evaluate 0, 1 and exactly 2 images through a randomized three-arm experiment before changing editorial policy. The illustrative sample-size calculation using historical log-share variability gives 1,996 articles per arm (5,988 total) for a 10% difference at 80% pairwise power with Bonferroni adjustment.

The findings represent historical observational associations, not causal effects. They come from a single publisher with unequal recorded sharing horizons.


