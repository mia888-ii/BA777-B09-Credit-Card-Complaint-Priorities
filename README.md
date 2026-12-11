# Credit Card Complaint Priorities

BA777 final project, Team B09 (Cohort B, Team 9).

We looked at 313,144 credit card complaints sent to the CFPB from 2020 to 2025, from the point of view of a card company's complaint team. We asked three things: what should we fix first, are we handling complaints worse than other companies, and what can warn us before complaints go up.

## Contributors

| Name | Part |
|---|---|
| Jim | Project manager, data cleaning, Q1, Q3 and Q12, merged the notebook, dashboard and front end |
| Dhruv | Q2 and Q4 |
| Ricardo | Q5 and Q8 |
| Mia | Q6 and Q7 |
| Daniel | Q9, Q10 and Q11 |

## Main findings

- Complaints tripled, from 28,526 in 2020 to 89,978 in 2025.
- Purchase disputes are the biggest issue (23.7% of all complaints), and about 7 in 10 of them are disputes the card company didn't resolve.
- Over 99% of complaints are answered on time, so companies differ on relief, not speed. On purchase disputes, Bank of America gave money back in 52.7% of cases and JPMorgan Chase in 22.2%.
- Interest rates did not work as a warning sign for interest and fee complaints.
- Servicemembers' complaints were closed with only an explanation more often than other customers' (71.3%).

## Files

| File | What it is |
|---|---|
| `B09-Credit-Card-Complaint-Priorities.ipynb` | Final notebook: ERD, questions, SQL, results, dashboard, conclusions |
| `images/B09-ERD.png` | Entity relationship diagram |
| `images/B09-Dashboard-Page1.png` | Dashboard page 1 (Q1 to Q4, Q12) |
| `images/B09-Dashboard-Page2.png` | Dashboard page 2 (Q5 to Q11) |

## Links

- Tableau dashboard: https://us-east-1.online.tableau.com/#/site/msbafall2026/workbooks/6202353/views
- Front end: https://jimwangwwr.github.io/BA777-B09-Credit-Card-Complaint-Explorer/
- Front end code and prompts: https://github.com/jimwangwwr/BA777-B09-Credit-Card-Complaint-Explorer

## Data

- CFPB Consumer Complaint Database, credit card complaints received 2020 to 2025
- FRED, credit card interest rate (one rate per quarter)
- U.S. Census Bureau, state population estimates 2020 to 2025

The data was loaded and cleaned in Google BigQuery (dataset `ba777-group9.team9`). The raw CSV files are not in this repo because they are large; they can be downloaded from the CFPB website.

![ERD](images/B09-ERD.png)
