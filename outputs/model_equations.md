# Model Equations - Part 3

## Dummy variable approach
Dummy variables were created for `store_type`. The reference category is **Airport**. This avoids redundancy because including every category plus an intercept would create perfect multicollinearity.

## Equations
### Simple: marketing_spend
`monthly_sales = 560777.35 + 2.1296*marketing_spend`

### Simple: footfall
`monthly_sales = 446410.58 + 35.6780*footfall`

### Simple: inventory_availability_pct
`monthly_sales = 484814.26 + 2217.8319*inventory_availability_pct`

### Multiple: business drivers + store type
`monthly_sales = 112718.94 + 1.2075*marketing_spend + 33.4945*footfall - 53647.6824*avg_discount_pct + 3117.0904*inventory_availability_pct + 12309.4775*customer_rating_prepared - 3039.4860*competitor_distance_km_prepared + 12000.5253*holiday_flag - 24123.1698*store_type_High Street - 12174.8869*store_type_Mall - 42968.1026*store_type_Residential`

## Coefficient explanation
- Intercept: expected monthly sales baseline when numeric predictors are zero and store type is the reference category. Coefficient = 112,718.94.
- marketing_spend: a one-unit increase is associated with a 1.2075 change in monthly sales, holding other variables constant. p-value = 0.0000.
- footfall: a one-unit increase is associated with a 33.4945 change in monthly sales, holding other variables constant. p-value = 0.0000.
- avg_discount_pct: a one-unit increase is associated with a -53,647.6824 change in monthly sales, holding other variables constant. p-value = 0.1229.
- inventory_availability_pct: a one-unit increase is associated with a 3,117.0904 change in monthly sales, holding other variables constant. p-value = 0.0000.
- customer_rating_prepared: a one-unit increase is associated with a 12,309.4775 change in monthly sales, holding other variables constant. p-value = 0.0077.
- competitor_distance_km_prepared: a one-unit increase is associated with a -3,039.4860 change in monthly sales, holding other variables constant. p-value = 0.0000.
- holiday_flag: a one-unit increase is associated with a 12,000.5253 change in monthly sales, holding other variables constant. p-value = 0.0593.
- store_type_High Street: compared with Airport, this store type is associated with a -24,123.17 change in monthly sales, holding other variables constant. p-value = 0.0069.
- store_type_Mall: compared with Airport, this store type is associated with a -12,174.89 change in monthly sales, holding other variables constant. p-value = 0.1912.
- store_type_Residential: compared with Airport, this store type is associated with a -42,968.10 change in monthly sales, holding other variables constant. p-value = 0.0000.

## Final model selected
The final selected model is the multiple regression model because it has the best explanatory power and includes a mix of controllable business drivers and store type effects.