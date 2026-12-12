# Week 1 Deliverables

## Question

Average annual and monthly prescription volume by ZIP.

Output: Rx scripts, monthly averages, annual average.

## Datasets

Medicare Part D Prescribers by Provider, 2024

1,416,883 rows, 84 columns nationwide

### Columns we need

- Prscrbr_NPI : int
- Prscrbr_State_Abrvtn : Str | Categorical
- Prscrbr_Zip5 : Str
- Prscrbr_Type : Str | Categorical
- Prscrbr_Ent_Cd:  Str | Categorical
- Tot_Clms : int
- Tot_30day_Fills : float
- Tot_Drug_Cst : float
- Prscrbr_Type_Src: Str
- Tot_Benes: int

### Note

Prescribers with less than 11 claims are dropped from the data set. So prescribers in rural areas may be underrepresented.

### California Specific

- Rows: 143,204 CA rows
- Rows: 143,180 valid entries (wrong ZIP range)
- Unique CA Zips: 1432
- Missing data:
  - Brnd_Tot_Drug_Cst   : 43%
  - Gnrc_Tot_Drug_Cst   :  3%
  - Tot_Benes           : 12%

Compiled Data in: rq2_data.csv, or generate the tsv

### Output headers

```python

d3_clean: ['Prscrbr_NPI', 'Prscrbr_Ent_Cd', 'Prscrbr_State_Abrvtn', 'Prscrbr_Zip5', 'Prscrbr_Type', 'Prscrbr_Type_Src', 'Tot_Clms', 'Tot_30day_Fills', 'Tot_Drug_Cst', 'Tot_Benes', 'Brnd_Tot_Drug_Cst', 'Gnrc_Tot_Drug_Cst']

rq2_result: ['zip','prescribers','annual_claims','annual_fills','monthly_claims','claims_per_prescriber','monthly_fills','fills_per_prescriber']
```
