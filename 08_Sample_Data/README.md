# Worked synthetic dataset

All school and learner codes, records, budgets and dates in this folder are invented to illustrate the tools. They provide no evidence of implementation, school agreements or impact.

| Dataset | Interpretation |
|---|---|
| [school-screening.csv](school-screening.csv) | Three schools are approved in this scenario. A fourth is pending because the site and access issues need review |
| [site-baseline.csv](site-baseline.csv) | Three zones reach commissioned status by the sample endline. Areas come from paired illustrative site measurements |
| [lesson-log.csv](lesson-log.csv) | 8 delivered sessions at each of 3 schools. Counts are attendances per session and cannot be summed as unique reach |
| [learning-assessment.csv](learning-assessment.csv) | 15 illustrative pupil pairs plus one baseline-only pupil. Average matched change is 2.4 points out of 12. The dataset is a small extract for demonstrating calculation |
| [plant-inventory.csv](plant-inventory.csv) | 42 of 50 original plants survive, or 84%. Replacement counts are tracked separately |
| [waste-monitoring.csv](waste-monitoring.csv) | Three ongoing prevention or sorting routines are recorded at endline |
| [budget-boq.csv](budget-boq.csv) | Illustrative budget totals PKR 605,000 including contingency |
| [results-tracker.csv](results-tracker.csv) | Example results from the records above. Actual projects must report verified dates and evidence |

To reproduce the learning result, match pre and post rows by school and pupil code, subtract pre from post for each match and calculate the mean across matched pupils. Exclude the incomplete pair from that mean and report its exclusion. Use program-level rates calculated from combined numerators and denominators.
