## File Check List

The following list indicates the conditions that must be met for submissions to be considered valid.

### File format (`test_column()`)

The name and number of the columns are corresponding to the expected format:

| model_projection_date | scenario_name | scenario_id | target | target_end_date | location | type | type_id | value |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|

The order of the column is not important but it should contain the
expected number of columns with each name correctly spelled.
If one column is missing, the submission test will directly
stop and return an error message without running all the other tests.

### Scenario Information (`test_scenario()`)

 * The ID of the scenarios are corresponding to the expected
 ID of the expected round without any typo.
 
### Column "origin_date" (`test_origindate()`) 

 * The `origin_date` column contains:
     * one unique date value in the `YYYY-MM-DD` format.
     * the date in the submission file matches the date in the name of the 
     file.
     * the date in the submission file matches the projection starting date.

### Samples information and value (`test_sample()`)

 *   The column `type_id` for the type 'sample' rows should only contain
    expected integer values (between 1 and 100).

 *   The submission should contain a unique sample identifier for each
    scenario/target/location/horizon combination.
 
### Quantiles information and value (`test_quantile()`) 

If the submission contains quantiles value only, 

 * The submission file should contains quantiles matching the expected quantiles 
 value: `0.01`, `0.025`, `0.05`, `0.1`, `0.15`, `0.2`, `0.25`, `0.3`, `0.35`, 
 `0.4`, `0.45`, `0.5`, `0.55`, `0.6`, `0.65`, `0.7`, `0.75`, `0.8`, `0.85`, 
 `0.9`, `0.95`, `0.975`, `0.99`. 
 
 * For each target/scenario/location group, the value increases with the 
 quantiles. For example, for the 1st week ahead of target X for the location Y
 and for the scenario A, if quantile `0.01`= "5" then quantile `0.5` should be 
 equal or greater than "5".
 
### Value and Types information (`test_val()`)
 
 * Each type/type_id/target/scenario/location/(age_group, etc.) group
 combination has one unique value projected. For example: only 1
 value for quantile `0.5`, location `US`, target `inc hosp`, horizon
 `1` and, scenario `A`)
 
 * The projection contains only values greater than or equal to 0
 
 * For each target/scenario/location group (except locations `66` (Guam), 
 `69` (Northern Mariana Island), `60` (American Samoa), `74` (US. Minor Outlying 
 Islands)), the whole projection must not contain a unique value for the complete
 time serie. 
 For example, the projection for the incidence hospitalization for one location and 
 for one scenario must contain more than one unique value for the whole time 
 series. **As there is a possibility that 0 death or hospitalization might be 
 projected, the submission will still be accepted if the test failed but it 
 will return a warning message asking to verify the projection.**
 
 * Each projected value cannot by greater than the population
 size of the corresponding geographical entity. **As an individual can be 
 reinfected, the submission will still be accepted if the test failed but it
 will return a warning message asking to verify the projection.**
 
### Target information and value (`test_target()`) 
 
 * The target are corresponding to the target name as expressed in the SMH 
 Github README and wiki files: `"inc death"`, `"inc hosp"`, `"cum death"`, etc. 
 
 * The submission file contains projections for all the required targets. **The 
 submission file will be accepted if some targets are missing, but will return a
 warning message and the submission might not be included in the Ensembles**
 
 * The submission file contains projection for an expected number of weeks. **If 
 the file contains more projected weeks than expected, the submission will still
 be accepted, but will return a warning message and the additional weeks will 
 not be included in the visualization on the SMH website. Starting with round 13,
 if the file contains fewer projected weeks than expected, the submission will 
 still be accepted, but will return a warning message and might not be included 
 in the Ensembles**
 
|Round|Minimal number of weeks| Maximal number of weeks|
|:---|:---:|:---:|
|1 to 9 (included)|13|26|
|10|26|52|
|11 to 12 (included)|12|12|
|13 to 14 (included)|52|52|
|15|40|40|
|16|26|26|
|17|104|260|
 
### Column "location" (`test_location()`)
 
 * The submission should contains projection by location for the expected location, 
 and the 'location' column contains the location FIPS number as available in the 
 [location table](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-locations/locations.csv) 
 in the SMH GitHub Repository. If the FIPS number is missing a trailing zero, 
 the submission will be accepted but a warning message will be returned.
 
*Remarks:* If a submission file contains only state level projections (one or 
multiple), the `location` column might be automatically identified as numeric even
if it was submitted in a character format. In this case, a warning message will
be automatically print on the validation. Please feel free to ignore this error.

## File Checks Running Locally

Starting with Round 13, each submission will be validated using the `validate_submision()`
function from the [SMHvalidation R package](https://github.com/midas-network/SMHvalidation/).

The package is currently available on GitHub. To install it please follow
the following steps:

```{r}
install.packages("remotes")
remotes::install_github("midas-network/SMHvalidation", 
                        build_vignettes = TRUE) 
```

This package can also be manually installed by directly cloning/forking/downloading the 
package from GitHub.

To load the package, execute the following command:

```{r}
library(SMHvalidation)
```
The package contains a `validate_submission()` function allowing the user to check their SMH submissions locally. 

### Prerequisite

To test a submission file, the function requires multiple parameters:

* `path`: path to the submission file(s). The SMHvalidation package contains multiple examples
 files that can be used to test the function. Please refer to the package documentation for 
 more information
* `js_def`: path to a JSON file containing the round specific and scenario information, 
 following the [Consortium of Infectious Disease Modeling Hubs standard](https://github.com/Infectious-Disease-Modeling-Hubs/schemas)
* `lst_gs`: named list of data frames containing the observed data. 
We highly recommend to use the output of the `pull_gs_data()` function as input.
This function will generate the output in the expected format with the expected 
data. For more information, please do `?pull_gs_data()`. This parameter can be 
set to `NULL` is no observed data comparison is required. 
* `pop_path`: path to a table containing the population size of each 
geographical entities by FIPS (in a column "location") and by location name. 

### Run the validation 

Run without testing against observed data:

```
js_def <- "https://raw.githubusercontent.com/midas-network/covid19-scenario-modeling-hub/master/hub-config/tasks.json"
pop_path <- "https://raw.githubusercontent.com/midas-network/covid19-scenario-modeling-hub/master/data-locations/locations.csv"
lst_gs <- NULL
validate_submission("PATH/TO/SUBMISSION", js_def, lst_gs, pop_path)
```
If you want to test a previous round's submission:

As the submission file format has been updated in April 2023 and in August 2023, 
To test round 17 submissions, please use the `SMHvalidation` package version 0.0.1.
To use the validation on submission before round 17 please use the `SMHvalidation` 
package version 0.0.0.9.

  * The vast majority of submissions done in 2021 will return an error on the 
model_projection_date column as the rules and tests on this column have been 
made and put in place only since 2022 (round 12).

  * Also the observed data might have been corrected after the previous round's
submissions and so, previous submissions might have an error saying:
  `"Error: Some value(s) are inferior than the last observed cumulative death 
count. Please check location(s): 39 "` (location 39 for example)

These 2 errors can be ignored.

## File Visualization Running Locally (only for quantiles values)

The [SMHvalidation R package](https://github.com/midas-network/SMHvalidation/) contains plotting functionality to output a plot of each location and target, with all scenarios and observed data incorporated.

To run this visualization locally:

```
lst_gs <- pull_gs_data() # run this line if not done previously
generate_validation_plots(path_proj = "PATH/TO/SUBMISSION", lst_gs=lst_gs , save_path=getwd(), y_sqrt = FALSE, plot_quantiles = c(0.025, 0.975))
```

