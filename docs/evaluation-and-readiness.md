# Model evaluation & production readiness

This document describes the analytical principles behind a duration-prediction system and considerations for future production readiness. It does not disclose original company data or the proprietary model's results.

## How to interpret regression performance

| Metric | Interpretation | Why useful |
| --- | --- | --- |
| Mean absolute error (MAE) | Average absolute difference between predicted and actual duration, in the same unit as the target | An intuitive estimate of how far the prediction is from the observed outcome. |
| R² (coefficient of determination) | Compares squared prediction errors with the variation in the target | Complements MAE by assessing model fit relative to a constant reference prediction. |
| Baseline comparison | Compare with a simple historical median or mean estimate | Establish whether additional model complexity provides useful improvement. |

Overall statistics should not be treated as evidence that every operation will be predicted accurately. Error distributions and performance for different operational conditions are important.

## Suggested checks before production

These are proposed follow-up actions, not completed production work.

1. **Input quality:** monitor missing values, unexpected categories, invalid timestamps and unusual durations.
2. **Data leakage:** confirm that every feature is available at the time a new prediction is required.
3. **Validation:** evaluate on genuinely unseen records; consider time-ordered evaluation when operational conditions evolve.
4. **Baseline:** use a simple historical estimate to quantify the value of modelling.
5. **Error analysis:** assess the spread of prediction errors, particularly large underestimates and overestimates.
6. **Deployment verification:** test the prediction interface, invalid inputs, fallbacks and model versioning in a controlled environment.
7. **Human oversight:** present estimates with appropriate context so planners can review and override them.
8. **Monitoring:** compare predictions with completed task durations, and reassess model quality as processes change.

## Potential business success measures

- Difference between estimated and actual duration.
- Planning accuracy and scheduling adjustments.
- Rate of prediction errors above an agreed operational tolerance.
- Time spent on manual estimation.
- User confidence and feedback.

A business would need approved operational data and real-world testing to establish improvements on these measures. No measured savings, production performance, or business adoption are asserted in this portfolio case study.
