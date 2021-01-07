In order to validate submissions locally, follow these steps:

# Install the validator

## 1. Clone the repository
`git clone https://github.com/midas-network/covid19-scenario-modeling-hub.git`

## 2. Install Python 3.x 
You can download an installer suitable for your operating system here: [https://www.python.org/downloads/](https://www.python.org/downloads/).  

## 3. Install pip
pip is a package manager for Python.  If you are unfamiliar with pip, you can install it to your operating system according to the docs found here: [https://pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/) 

## 4. Upgrade setuptools
`pip3 install --upgrade setuptools`

## 5. Install dependencies
`pip3 install -r code/validation/requirements.txt`

# Validate a single scenario file
To validate a single scenario file, run the following command: 
`python3 code/validation/validate_single_forecast_file.py <forecast>`

The `<forecast>` option should be a string. It can be specified with one of the following options:  
- `model_abbr`:
  - Specifying this for `<forecast>` will run the _forecast_ validation checks for all files with that `model_abbr`. Example: Specifying `COVIDhub-ensemble` will run validations for all Scenario files by the `COVIDhub-ensemble` model. 
- The path inside `data-processed` folder: 
  - You can also specify a path to the Scenario file _within_ the `data-processed` folder. Example: `data-processed/COVIDhub-ensemble/2020-04-13-COVIDhub-ensemble.csv`. You can also omit the extension.

You can also specify a path to the Scenario file _within_ the `data-processed` folder. Example: `data-processed/COVIDhub-ensemble/2020-04-13-COVIDhub-ensemble.csv`. You can also omit the extension.

# Validate several new scenario files

## 1. Load files into data-processed
`Add your files to `data-processed/<model_abbr>`

## 2. Run the validator
Validate new Scenario files added by running this command at the root of the repository.  
`python3 code/validation/test-formatting.py`

