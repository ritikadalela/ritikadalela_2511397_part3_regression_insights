# Residual Analysis - Part 3

## Method
Predicted monthly sales were calculated using the selected multiple regression model. Residuals were calculated as:

`Residual = Actual monthly_sales - Predicted monthly_sales`

Positive residuals mean the store performed better than the model expected. Negative residuals mean the store performed worse than expected.

## Largest positive residuals

| store_id   | month               | region   | store_type   |   monthly_sales |   predicted_monthly_sales |   residual |   marketing_spend |   footfall |   inventory_availability_pct |   customer_rating |
|:-----------|:--------------------|:---------|:-------------|----------------:|--------------------------:|-----------:|------------------:|-----------:|-----------------------------:|------------------:|
| STR-1058   | 2025-02-01 00:00:00 | East     | High Street  |          870937 |                    767424 |   103514   |          113736   |       8961 |                         86.2 |               4   |
| STR-1069   | 2025-04-01 00:00:00 | West     | High Street  |          686738 |                    589093 |    97644.7 |           38297.6 |       5893 |                         77.6 |               3   |
| STR-1030   | 2025-02-01 00:00:00 | West     | Residential  |          820519 |                    728664 |    91855.1 |           57360   |       8434 |                         84.1 |               4.7 |
| STR-1028   | 2025-04-01 00:00:00 | East     | Mall         |          713611 |                    623402 |    90208.8 |           52758   |       4063 |                         91.7 |               3.5 |
| STR-1059   | 2025-02-01 00:00:00 | West     | Residential  |          723305 |                    636466 |    86839.5 |           61650.8 |       5321 |                         89.2 |               4   |

## Largest negative residuals

| store_id   | month               | region   | store_type   |   monthly_sales |   predicted_monthly_sales |   residual |   marketing_spend |   footfall |   inventory_availability_pct |   customer_rating |
|:-----------|:--------------------|:---------|:-------------|----------------:|--------------------------:|-----------:|------------------:|-----------:|-----------------------------:|------------------:|
| STR-1023   | 2025-02-01 00:00:00 | South    | Mall         |          627172 |                    765255 |  -138083   |          141540   |       5400 |                         87   |               4.5 |
| STR-1017   | 2025-03-01 00:00:00 | West     | High Street  |          685379 |                    803620 |  -118241   |           79346.1 |       9628 |                         99   |               3.2 |
| STR-1068   | 2025-01-01 00:00:00 | East     | Mall         |          660634 |                    761574 |  -100940   |           48752.9 |       8052 |                         94.9 |               3.6 |
| STR-1012   | 2025-01-01 00:00:00 | West     | Residential  |          595468 |                    691725 |   -96257.5 |          138856   |       5145 |                         88.2 |               3.2 |
| STR-1007   | 2025-02-01 00:00:00 | West     | Mall         |          800452 |                    895528 |   -95076.5 |          172416   |       8927 |                         86.2 |               3.9 |

## Business interpretation
Large positive residuals may indicate stores with strong local execution, local demand, better merchandising, or unobserved promotional effects. Large negative residuals may indicate operational issues, weaker local demand, poor inventory execution, or competitive pressure not fully captured by the model.

## Over-prediction and under-prediction patterns
The residuals should be reviewed by region and store type. Stores with repeated positive residuals may deserve best-practice review. Stores with repeated negative residuals may need local diagnostics before leadership changes marketing, staffing, or inventory policy.

## Limitation
Residual analysis flags where the model is wrong, but it does not prove the reason for the error. Business context is needed to interpret each store-month.
