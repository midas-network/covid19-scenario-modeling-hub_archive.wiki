## File Check List

### File format (`test_column()`)

The name and number of the columns are corresponding to the expected format:

For quantiles submission:

| model_projection_date | scenario_name | scenario_id | target | target_end_date | location | type | quantile | value |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|

For sample submission:

| model_projection_date | scenario_name | scenario_id | target | target_end_date | location | sample | value |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|

The order of the column is not important but it should contain the
expected number of columns with each name correctly spelled.
*Remarks:*If one column is missing, the submission test will directly
stop and return an error message without running all the other tests.


### Scenario Information (`test_scenario()`)

 * The name and ID of the scenarios are corresponding to the expected name and
 ID of the expected round without any typo.

 * The names and ID of the scenarios are correctly matching (scenario ID A = 
 scenario name A).
 
### Column "model_projection_date" (`test_modelprojdate()`) 

 * The `model_projection_date` column contains:
     * one unique date value in the `YYYY-MM-DD` format.
     * the date in the submission file is matching the date in the name of the 
     file.
     * the date in the submission file matching the projection starting date.
      
 *Remarks:* Implemented since round 12 only. 
 
### Quantiles information and value (`test_quantile()`) 

 * The submission file should contains quantiles matching the expected quantiles 
 value: `0.01`, `0.025`, `0.05`, `0.1`, `0.15`, `0.2`, `0.25`, `0.3`, `0.35`, 
 `0.4`, `0.45`, `0.5`, `0.55`, `0.6`, `0.65`, `0.7`, `0.75`, `0.8`, `0.85`, 
 `0.9`, `0.95`, `0.975`, `0.99`. **If a submission is missing some (or all) 
 quantiles it will still be accepted but will not included in the Ensembles.**
 
 * Starting Round 10, two additional **optional** quantiles have been added to 
 the list: `0` and `1`. These 2 quantiles are not required. 
 
 * For each target/scenario/location group, the value increases with the 
 quantiles. For example, for the 1st week ahead of target X for the location Y
 and for the scenario A, if quantile `0.01`= "5" than quantile `0.5` should be 
 equal or greater than "5".
 
### Value and Types information (`test_val()`)
 
 * The projection contains point values that are noted as `type` = "point" and 
 `quantile` = NA
 
 * The projection contains X point values, X = number of unique targets in the 
 submission file * number of unique scenarios in the submission file * number 
 of unique locations in the submission file.
 
 * The projection contains only values greater than or equal to 0
 
 * For each target name/scenario/location group (except locations `66` (Guam), 
 `69` (Northern Mariana Island), `60` (American Samoa), `74` (US. Minor Outlying 
 Islands)), the whole projection does not contain only 1 unique value. For 
 example, the projection for the incidence cases for one location and for one
 scenario does not contain only one unique value for the whole time series. **
 As there is a possibility that 0 death or case might be projected, the 
 submission will still be accepted if the test failed but it will return a 
 warning message asking to verify the projection.**
 
 * Starting round 13: each projected value cannot by greater than the population
 size of the corresponding geographical entity. **As an individual can be 
 reinfected, the submission will still be accepted if the test failed but it
 will return a warning message asking to verify the projection.**
 
 * Starting round 13: for the cumulative cases and deaths projection, the 
 projected value should not be less than the week 0 (or week -1, depending on 
 the availability on the time of submission) of the observed cumulative cases and
 deaths, respectively. The test allow a difference of 5% to take into account
 the difference between time of pulling the observed data, sources, ...
 
 * Each quantile/target/scenario/location group combination has one unique value
 projected. For example: only 1 value for quantile `0.5`, location `US`, 
 target `1 wk ahead inc case` and, scenario `A`)
 
 
### Target information and value (`test_target()`) 
 
 * The target are corresponding to the target name as expressed in the SMH 
 Github README and wiki files: `"inc death"`, `"inc case"`, `"cum death"`, 
 `"cum case"`, `"inc hosp"`, `"cum hosp"`. Starting round 14, an additional
 optional target has been added: `"inc inf"`. Also, for round 14 and 15 only, 
 an other additional optional target is possible: `"prop X"`
 
 * The submission file contains projections for all the required targets. **The 
 submission file will be accepted if some targets are missing, but will return a
 warning message and the submission might not be included in the Ensembles**
 
 * Only for Round 14 and Round 15, and for the optional target `prop X`, the submission file should 
 contains only point value between 0 and 1 for this target. 
 
 * Each `target_end_date` should correspond to the end of the epiweek 
 (Saturday) and should correspond to the expected value. For example, if the 
  start date is defined as : "Start date for scenarios: January 9, 2022", than
  the `1 wk ahead` should be `"2022-01-15"`, `2 wk ahead` should be 
  `"2022-01-22"`, etc.
 
 * The submission file contains projection for an expected number of week. **If 
 the file contains more projected weeks than expected, the submission will still
 be accepted, but will return a warning message and the additional weeks will 
 not be included in the visualization on the SMH website. Starting round 13,
 if the file contains less projected weeks than expected, the submission will 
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
 
### Column "location" (`test_location()`)
 
 * The submission should contains projection by location, the 'location' column 
 contains the location FIPS number as available in the 
 [location table](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-locations/locations.csv) 
 in the SMH GitHub Repository. If the FIPS number are missing a trailing zero, 
 the submission will be accepted but a warning message will be returned.
 
*Remarks: *If a submission file contains only state level projection (one or 
multiple), the `location` column might be automatically identify as numeric even
if it was submitted in a character format. In this case, a warning message will
be automatically print on the validation but, please feel free to ignore it. 

## File Checks Running Locally

Starting Round 13, each submission will be validated using the `validate_submision()`
function from the [covid19SMHvalidation R package](https://github.com/midas-network/SMHvalidation/).
The package is currently only available on GitHub, to install it please follow
the next steps:

```{r}
install.packages("remotes")
remotes::install_github("midas-network/SMHvalidation", 
                        build_vignettes = TRUE,
                        ref = "main") 
```

or it can be manually installed by directly cloning/forking/downloading the 
package from GitHub.

To load the package, please do:

```{r}
library(SMHvalidation)
```
The package contains a `validate_submission()` function allowing the user to check their SMH submissions locally. 

### Prerequisite

To test a submission file, the function requires multiple parameters:

* `path`: path to the submission files. The SMHvalidation package contains 3 examples files 
that can be used to test the function. There paths can be accessed by using: 
`system.file("extdata", "FILENAME", package = "SMHvalidation")`. the
3 filenames (+ quick descriptions) are:
    * "2022-01-09_team-model.csv" : should returns no issues
    * "2021-08-15_team-model.gz" : should returns multiple warnings
    * "2021-11-14_team-model.zip" : should returns multiple warnings and errors
* `lst_gs`: named list of data frame containing the observed data. 
We highly recommend to use the output of the `pull_gs_data()` function as input.
This function will generate the output in the expected format with the expected 
data. For more information, please do `?pull_gs_data()`. This parameter can be 
set to `NULL` is no observed data comparison is required. 
* `pop_path`: path to a table containing the population size of each 
geographical entities by FIPS (in a column "location") and by location name. 
For example, path to the locations file in the 
[COVID19 Scenario Modeling Hub GitHub repository](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-locations/locations.csv)
* `js_def`: list containing the round specific and scenario information. The covid19-scenario-modeling-hub repository contains metadata files starting round 16. For example, for Round 16, the path could be:
```
# For quantile format:
js_def <- "https://raw.githubusercontent.com/midas-network/covid19-scenario-modeling-hub/master/code/validation/round_metadata/2022-10-30_metadata.json"
# For sample format:
js_def <- "https://raw.githubusercontent.com/midas-network/covid19-scenario-modeling-hub/master/code/validation/round_metadata/2022-10-30_metadata-sample.json"
```
### Validation

```{r}
lst_gs <- pull_gs_data()
pop_path <- "https://raw.githubusercontent.com/midas-network/covid19-scenario-modeling-hub/master/data-locations/locations.csv"
js_def <- "PATH/TO/METADATA.json"
validate_submission("PATH/TO/SUBMISSION", lst_gs, pop_path, js_def)
```
As a warning, if you wanted to test previous rounds submission:

  * The vast majority of submissions done in 2021 will returns an error on the 
model_projection_date column as the rules and tests on this column have been 
made and put in place only since 2022 (round 12).

  * Also the observed data might has been corrected after the previous round
submissions and so, previous submissions might have an error saying:
  `"Error: Some value(s) are inferior than the last observed cumulative death 
count. Please check location(s): 39 "` (location 39 for example)

These 2 errors can be ignored.

## File Visualization Running Locally

The [SMHvalidation R package](https://github.com/midas-network/SMHvalidation/) contains also a plotting functionality to output a plot of each location and target, with all scenarios and observed data incorporated.containing

To run in locally, please follow:

```
lst_gs <- pull_gs_data() # run this line if not done previously
generate_validation_plots(path_proj = "PATH/TO/SUBMISSION", lst_gs=lst_gs , save_path=getwd(), y_sqrt = FALSE, plot_quantiles = c(0.025, 0.975))
```


