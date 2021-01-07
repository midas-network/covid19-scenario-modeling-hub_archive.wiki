The metadata checks are implemented to conform to the specifications specified [in this file](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-processed/METADATA.md). In addition to them, the following checks are run:  
- Metadata file must have proper [yaml format](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).
- `team_name` needs to be distinct from any already existing `team_name`.
- `model_name` needs to be distinct from any already existing `model_name`.
- `model_abbr` needs to be distinct from any already existing `model_abbr`.
- `model_contributors` must include at least one email address and written in the format specified [here](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-processed/METADATA.md#model_contributors).
- `team_model_designation` should be one of [`primary`, `secondary`, `proposed`, or `other`](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-processed/METADATA.md#team_model_designation). There should be only one `primary` model for every `team_abbr`.
- `license` should be one of the licenses specified in the `license` column of [this CSV](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/code/validation/accepted-licenses.csv).
- `website_url` field must be specified. This should be a valid URL. 
- `methods` is under 200 characters.
- The name of the directory under which all the forecasts and metadata files are added must be the `model_abbr` specified in the metadata file. 

