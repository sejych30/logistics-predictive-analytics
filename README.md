# Logistics Predictive Analytics | Machine Learning & Cloud Integration

**Internship case study · SQL · ML.NET · C# · Azure · Python**

A real-world information systems internship project exploring how predictive analytics could support logistics planning. I independently developed a machine learning prototype to estimate the duration of a logistics operation and contributed to a test-environment integration workflow.

| My role | Solution | Status |
| --- | --- | --- |
| Independent model development during an internship | Regression-based duration prediction and data-quality checks | Working test prototype; not production |

## Business problem

Logistics activities have variable completion times. Without reliable duration estimates, planning teams may have difficulty coordinating work, allocating resources and anticipating delays.

The objective was to investigate whether historical operational information could be used to generate an estimated completion duration before a task begins.

## My contribution

- Independently developed a regression model using ML.NET and C# to predict an operational duration.
- Prepared historical data using SQL, including checks for incomplete and invalid records.
- Developed and evaluated model features and assessed prediction accuracy using regression evaluation measures.
- Worked on a cloud-based test deployment workflow to make predictions available for integration with an application.
- Developed a Python/Streamlit data-quality audit tool to help identify potential issues in the input data.

## Conceptual solution architecture

The diagram is a simplified illustration of a typical prediction workflow. It is not the employer's actual infrastructure or an internal system diagram.

```mermaid
flowchart LR
    A[Historical operational records] --> B[SQL preparation and data quality]
    B --> C[Feature preparation]
    C --> D[ML.NET regression model]
    D --> E[Model evaluation]
    E --> F[Cloud test environment]
    I[New operation details] --> F
    F --> G[Estimated duration]
    G --> H[Human-led scheduling and planning]
```

## Approach and technical decisions

| Stage | Focus | Why it matters |
| --- | --- | --- |
| Data preparation | Validate inputs and prepare relevant historical records | Unreliable data can produce unreliable estimates. |
| Feature engineering | Convert operational information into model-ready inputs | Predictions should use information available before the operation starts. |
| Model development | Regression with ML.NET and C# | The target is a continuous numeric duration, rather than a classification. |
| Model evaluation | Examine mean absolute error and R² | Absolute error is interpretable in the target unit; R² provides complementary information about fit. |
| Test integration | Connect prediction logic to a cloud-based test workflow | Evaluate the feasibility of making model outputs available to an application. |

## Business value

| Potential use | How the solution could help |
| --- | --- |
| Scheduling | Supplement existing duration estimates when planning operational activities. |
| Resource allocation | Provide an additional input when estimating staff and equipment requirements. |
| Exception handling | Flag uncertain or unusual estimates for review before relying on them. |
| Data quality | Identify missing or inconsistent inputs that could affect model reliability. |

These are potential benefits, not measured improvements. The prototype was deployed in a **test environment**, and no production adoption, cost savings, or operational outcome is claimed.

## Evaluation and next steps

The model was evaluated as a regression task during the internship. Exact evaluation values, data volumes, feature names, source data and internal system details are deliberately not published.

Before a production rollout, further work would include baselining, time-aware validation, monitoring prediction drift, measuring performance on new operations, and collecting feedback from operational users.

[Read the model evaluation and production readiness considerations](docs/evaluation-and-readiness.md).

## Skills demonstrated

- SQL and data preparation
- Data quality assessment and feature engineering
- Regression modelling with ML.NET and C#
- Model evaluation and error interpretation
- Azure cloud integration and test deployment
- Python and Streamlit prototyping
- Translating a business problem into a technological solution

## Portfolio and confidentiality note

This is an anonymised, documentation-only reflection on my internship work. The employer, proprietary implementation, customer information, source code, trained model, internal endpoints, dataset and private performance figures are not included. The conceptual architecture and documentation were prepared for the portfolio with AI assistance and do not reproduce any employer-owned implementation.
