# RQ6: prescribers per pharmacy, by California ZIP

## Notebooks

- `03_hersh_d4_pharmacy.ipynb`  D4 -> d4_clean
- `04_hersh_rq6_analysis.ipynb`  join + ratio -> rq6_result

Ratio: prescribers per ZIP over pharmacies per ZIP. Full outer join,
so ZIPs present on only one side are kept.

## Decisions

OPEN

### Decision 3, what counts as a pharmacy

- Retail only: 5,736 (current setting)
- plus hospital and clinic permits: 8,611

## Results

### d4_clean

5,736 rows, 6 fields, no header.

Source is 139,255 data rows and 23 columns, plain tab-separated ASCII

| Filter | Rows |
| --- | --- |
| CA licensees | 122,531 |
| with a valid CA ZIP | 122,521 |
| active | 117,426 |
| pharmacy premises | 5,736 |

Only 6 of 23 columns are kept.

`['License Type', 'License Number', 'County', 'State', 'Zip', 'License Status']`

### rq2_result (input)

1,432 ZIPs, 143,180 prescribers.

### Join

1,441 ZIPs = 1,432 + 1,090 - 1,081 overlap.

| Group | ZIPs |
| --- | --- |
| both sides | 1,081 |
| prescribers, no pharmacy | 351 |
| pharmacy, no prescribers | 9 |

### rq6_result_tsv

1,441 rows, 5 fields, no header, sorted by ZIP.

`zip | prescribers | pharmacies | prescribers_per_pharmacy | flag`

Flag values:

| Flag | Meaning |
| --- | --- |
| OK | both sides present, ratio computed |
| NO_PHARMACY | pharmacies 0, ratio field empty (decision 6) |
| NO_PRESCRIBERS | prescribers 0, ratio a true 0.0 |
