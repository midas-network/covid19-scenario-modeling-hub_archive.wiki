NOTE: Validation is currently disabled, but participants are still asked to submit files in accordance with the checks described below. 

* **header** - must only include `scenario_id`, `scenario_name`, `location`, `target`, `target_end_date`, `type`, `quantile`, `value`, `model_projection_date`

* **rows** - each row must have the same number of columns as header

* **location** - must be in "locations" column of locations.csv

* **scenario_id** - is in the format S-YYYY-MM-DD, were S is a single letter, per https://github.com/midas-network/covid19-scenario-modeling-hub#scenario-a-optimistic-scenario

* **scenario_name** - must be either `optimistic`, `fatigue`, `counterfactual`, or `moderate`

* **target** must meet one of the following criteria:
1.    `"N wk ahead inc death" where N is a number between 1 and 26`,
1.    `"N wk ahead cum death" where N is a number between 1 and 26`,
1.    `"N wk ahead inc case" where N is a number between 1 and 26`,
1.    `"N wk ahead cum case" where N is a number between 1 and 26`,
1.    `"N wk ahead inc hosp" where N is a number between 1 and 26`,
1.    `"N wk ahead cum hosp" where N is a number between 1 and 26`

county locations should have only "case" targets

* **model_projection_date** and **target_end_date** must be in YYYY-MM-DD format

* **quantile** - must be in

c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99)
quantile for "case" targets must be in

c(0.025, 0.100, 0.250, 0.500, 0.750, 0.900, 0.975)
checks quantile must be an int or float in [0, 1]

* **value** - must be an int or float and non-negative

Additionally:

validates date alignment as documented in the issue add additional validations

validates quantiles and values (i.e,. at the prediction level):

checks that entries in value must be non-decreasing as quantiles increase
checks that elements in the quantile are unique
validates quantiles as a group:

there must be exactly one point prediction for each location/target pair
validates if the prediction value for a location is at least less than the population of that location.

this check is run for all scenario submissions for all targets (in/cum deaths/cases).
the population truth data is present in the locations.csv file.
To check which predictions are violating, check the logs in the Github Actions build do your PR and it should be printed.