# Final Recommendation - Part 3

## Factors most strongly associated with monthly sales
The selected multiple regression model has R-squared of **0.843**. The strongest statistically useful variables include: **store_type_Residential, store_type_High Street, customer_rating_prepared, inventory_availability_pct**.

## Variables leadership should focus on
Leadership should focus on factors that are both statistically useful and actionable. These typically include marketing spend, footfall generation, inventory availability, customer experience, and discount strategy. Store type effects should inform planning, but they are less immediately controllable.

## Variables not to over-interpret
Variables with high p-values or unstable interpretation should not drive major decisions alone. The simple regression results are useful screens but should not be treated as final because they omit other drivers.

## Recommended business action
Use the multiple regression model as a diagnostic tool to prioritise stores for deeper review. Stores with strong positive residuals should be studied for best practices. Stores with large negative residuals should be reviewed for operational issues such as local competition, staffing, inventory, or execution problems.

## Risks and limitations
- Regression shows association, not automatic causation.
- Some missing values were median-imputed.
- The model does not include every possible factor, such as local events, competitor promotions, or detailed product availability.
- Coefficients should be interpreted in the context of the data range rather than extrapolated beyond it.

## Why association is not causation
A regression coefficient can show that a variable moves together with sales after controlling for other variables, but it does not prove that changing the variable will cause sales to change. Controlled experiments or stronger causal designs are needed before making high-cost policy changes.
