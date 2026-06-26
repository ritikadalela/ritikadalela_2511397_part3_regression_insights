# Part 3: Regression-Based Business Insights & Model Interpretation

## Business problem summary
A retail leadership team wants to understand which factors are associated with monthly sales performance across stores so they can prioritise marketing, inventory, staffing, discount, and store-type decisions.

## Dataset description
- Dataset: `data/business_regression_data.xlsx`
- Main sheet: `store_performance`
- Records: 320
- Dependent variable: `monthly_sales`

## Dependent and independent variables
- Dependent variable: `monthly_sales`
- Potential independent variables: `marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`, `inventory_availability_pct`, `competitor_distance_km`, `holiday_flag`, `customer_rating`, `region`, and `store_type`.
- Categorical variables: `region`, `store_type`.
- Numerical variables: marketing, footfall, discount, staff count, inventory availability, competitor distance, customer rating, sales, and profit.

## Regression approach
- Reviewed missing values and variable types.
- Prepared missing `competitor_distance_km` and `customer_rating` values using median imputation.
- Created dummy variables for `store_type`.
- Ran at least two simple regression models using `monthly_sales` as the dependent variable.
- Ran a multiple regression model with numerical predictors and store type dummies.
- Calculated predictions and residuals for the selected final model.

## Dummy variable approach
`store_type` dummy variables were created with **Airport** as the reference category. One category was omitted to avoid redundancy.

## Model comparison summary
The multiple model has R-squared of **0.843** and provides the most useful business view because it controls for several factors at once.

## Final model selected
The selected model is the multiple regression model using business drivers and store type dummy variables.

## Business recommendation
Use the model for prioritisation and diagnostics rather than direct causal claims. Focus on variables that are statistically useful and operationally controllable, and investigate stores with large residuals.

## Assumptions and limitations
- Regression evidence is associational.
- Missing values were median-imputed for modeling.
- Store-month observations are treated as independent for this assignment.
- The model does not include all possible local or seasonal factors.

## Screenshots included
- `screenshots/simple_regression_output.png`
- `screenshots/multiple_regression_output.png`
- `screenshots/residuals_preview.png`
- `screenshots/model_comparison_preview.png`
