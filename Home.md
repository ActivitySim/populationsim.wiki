## Purpose

Oregon DOT currently uses multiple tools for population synthesis, including the MAG PopSyn III, the [Oregon Statewide Model](https://github.com/tlumip/tlumip) (SWIM) Synthetic Population Generator (SPG) I and II, and a population synthesizer implemented as part of [VisionEval](https://github.com/gregorbj/VisionEval). Each tool is somewhat different and has advantages and disadvantages that are documented elsewhere.  The purpose of this project is to replace the current tools with one open source population synthesizer that is integrated within SWIM and meets ODOT's needs for generating synthetic populations at the urban and regional level.

### Table of Contents
  - [Overview](#overview)
  - [Dependencies](#dependencies)
  - [Set Up and Run](#set-up-and-run)
  - [Model Steps](#model-steps)
  - [Folder & File Setup](#folder--file-setup)
  - [Inputs Pre Processor](#inputs-pre-processor)
  - [Outputs](#outputs)

## Overview
PopulationSim is implemented in the [ActivitySim](https://github.com/UDST/activitysim) framework.  As summarized [here](https://udst.github.io/activitysim/#software-design), being implemented in the ActivitySim framework means:

  - Overall Design
    - Implemented in Python, and makes heavy use of the vectorized backend C/C++ libraries in [pandas](http://pandas.pydata.org) and [numpy](http://www.numpy.org).
    - Vectorization instead of for loops when possible
    - Runs sub-models that solve Python expression files that operate on data tables
  - Data Handling
    - Inputs are in CSV format, with the exception of settings
    - CSVs are read-in as pandas tables and stored in an intermediate HDF5 binary file that is used for data I/O throughout the model run
    - Key outputs are written to CSV files
  - Key Data Structures
    - [pandas.DataFrame](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html) - A data table with rows and columns, similar to an R data frame, Excel worksheet, or database table
    - [pandas.Series](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.Series.html) - a vector of data, a column in a DataFrame table or a 1D array
    - [numpy.array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.array.html) - an N-dimensional array of items of the same type, such as a matrix
  - Model Orchestrator
    - [ORCA](https://github.com/UDST/orca) is used for running the overall model system and for defining dynamic data tables, columns, and injectables (functions). ActivitySim wraps ORCA functionality to make a Data Pipeline tool, which allows for re-starting at any model step.  
  - Expressions
    - Model expressions are in CSV files and contain Python expressions, mainly pandas/numpy expression that operate on the input data tables. This helps to avoid modifying Python code when making changes to the model calculations. 
  - [Code Documentation](https://udst.github.io/activitysim/development.html)
    - Python code according to [pep8](http://legacy.python.org/dev/peps/pep-0008/) style guide
    - Written in [reStructuredText](http://docutils.sourceforge.net/rst.html) markup, built with [Sphinx](http://www.sphinx-doc.org/en/stable/) and docstrings written in [numpydoc](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
  - [Testing](https://udst.github.io/activitysim/development.html)
    - A protected master branch that can only be written to after tests have passed
    - [pytest](https://udst.github.io/activitysim/development.html) for tests
    - [TravisCI](https://travis-ci.org) for building and testing with each commit

PopulationSim also requires an optimization library for integerizing results.  Currently the software makes use of the open source and easy to install [ortools](https://github.com/google/or-tools) and [cvxpy](https://github.com/cvxgrp/cvxpy) packages.  The ortools package is used by PopSyn3 and has a more compiled, object-oriented design interface.  The cvxpy package is a more modern package and has a vectorized design interface, which better aligns with the framework design.  Both are currently supported by the prototype, but cvxpy is preferred for its vectorized interface.

## Dependencies
  1. If you access the internet from behind a firewall, then you will need to configure your proxy server. To do so, create a .condarc file in your Anaconda installation folder (i.e. C:\ProgramData\Anaconda2), such as:
```
proxy_servers:
  http: http://proxynew.odot.state.or.us:8080
  https: https://proxynew.odot.state.or.us:8080
ssl_verify: false
```
  2. Install [Anaconda Python 2.7](https://www.continuum.io/downloads)
  3. Create and activate an Anaconda environment (basically a Python install just for this project)
    - Run ```conda create -n popsimtest python=2.7```
    - Run ```activate popsimtest``` to make this Python environment active.  You can re-use the environment on a later date by re-activating it.  
  4.  If you access the internet from behind a firewall, then you will need to configure your proxy server when downloading packages. For example:
```
pip install --trusted-host pypi.python.org --proxy=proxynew.odot.state.or.us:8080  activitysim
``` 
 5. Get and install other required libraries, which can be found on the [Python Package Index](https://pypi.python.org/pypi).  Run the following command on the activated conda Python environment: `pip install <packagename>` for each package.
    - [toolz](http://toolz.readthedocs.org/en/latest)
    - [zbox](https://github.com/jiffyclub/zbox)
    - [orca](https://synthicity.github.io/orca) - the application orchestration tool (i.e. the module runner)
    - [openmatrix](https://pypi.python.org/pypi/OpenMatrix/0.2.3) - OMX support
    - [activitysim](https://pypi.python.org/pypi/activitysim/0.3.dev1) - ActivitySim framework
    - [ortools](https://github.com/google/or-tools) - Google operations research tools solver
    - [cvxpy](http://www.cvxpy.org/en/latest/) - convex optimization problems Python library

## Set Up and Run
  - Setup / Installation
     - Clone the repository to your computer
     - Cd to the repository folder
     - Run `activate popsimtest`
     - Run `python setup.py develop` to install the package 
  - Run the existing CALM data example (which is the prototype example)
    - Cd to the `example_calm` folder
    - Run `python run_populationsim.py`
    - Takes approximately 12 minutes to run
      - using the ortools solver
      - low_balancing takes 11 minutes
  - Run the tested simple example (which is currently not working)
    - Cd to the `example_test` folder
    - Run `python run_populationsim.py`
  - Run the new/revised CALM data example (which is currently not working)
    - Cd to the `example_new_calm` folder
    - Run `python convert_rsg_data.py`
    - Run `python run_populationsim.py`
  - Tracing results (not yet implemented)
    - Add `trace_geography` to the settings file and specify one zone at each desired level to output trace results
    - Run the program as usual
   
## Model Steps
The model steps at this point are:

```
_MODELS = [
    'input_pre_processor',
    'setup_data_structures',
    'initial_seed_balancing',
    'meta_control_factoring',
    'final_seed_balancing',
    'integerize_final_seed_weights',
    'sub_balancing',
    'low_balancing',
    'expand_population',
    'summarize'
    'write_results'
]
```

Where: 

  - `input_pre_processor` - read input tables, processes with pandas expressions, and creates tables in the datastore.  More information on the input_pre_processor is [here](#inputs-pre-processor).
  - `setup_data_structures` - setup geographic correspondence, seeds, control sets, weights, expansion factors, and incidence tables
  - `initial_seed_balancing` - seed balancing
  - `meta_control_balancing` - meta level control balancing
  - `final_seed_balancing` - final balancing for each seed zone with aggregated low and mid-level controls and distributed meta-level controls
  - `integerize_final_seed_weights` - for each seed zone integerize the household weights
  - `sub_balancing` - iteratively loop through seed zones, balance all mid level zones within the seed zone, and integerize the resulting household weights
  - `low_balancing` - iteratively loop through mid level zones, balance all low level zones within the mid level zone, and integerize the resulting household weights
  - `expand_population` - expand household and person records with final weights to one household and one person record per weight with unique IDs
  - `summarize` - write summary files - balancer and integerizer results by geography, etc.
  - `write_results` - write the expanded household and person files to CSV files

## Folder & File Setup
  - run_populationsim.py - runs PopulationSim, which runs the steps described above
  - configs folder - configuration settings
    - settings.yaml - settings such as input table names, table key fields, expression files, etc.  The `geographies` setting specifies the system geographies in order from largest to smallest - meta, seed, first lower, second lower, etc.  For example, `[REGION, PUMA, TRACT, TAZ]` means REGION is the meta geography, PUMA is the seed geography, TRACT is the first lower geography, and TAZ is the second lower geography.  Any number of lower geographies is allowed.  Here is an [example settings file](#settings-file).
    - controls.csv - control variables input file which specifies the controls used for expanding the population.  Like ActivitySim, Python expressions are used for specifying control constraints.  Here is an [example control file](#controls-file).
  - data folder - scenario input files
    - seed households records table
    - seed persons records table
    - meta zones data table (i.e. controls and other data)
    - lower level zone data tables (i.e. controls and other data)
    - geographic crosswalk
  - outputs folder - key outputs
    - households.csv - expanded households
    - persons.csv - expanded persons
    - pipeline.hdf5 - HDF5 data pipeline / data store
    - summary / trace files

### Settings File
```
#setup 
control_file_name: controls.csv
household_weight_col: WGTP
household_id_col: hh_id
total_hh_control: num_hh
max_expansion_factor: 30
data_dir: data_calm
trace_geography:
  TAZ: 100
  TRACT: 10200

#geography setup
geographies: [REGION, PUMA, TRACT, TAZ]
seed_geography: PUMA
crosswalk_data_table: geo_cross_walk
geography_settings:
  REGION:
    control_data_table: meta_control_data
    id_column: REGION
  PUMA:
    controls_table: seed_controls
    id_column: PUMA
  TRACT:
    control_data_table: mid_control_data
    id_column: TRACT
  TAZ:
    control_data_table: low_control_data
    id_column: TAZ

# input data tables
input_pre_processor:
  - households
  - persons
  - geo_cross_walk
  - low_control_data
  - mid_control_data
  - meta_control_data

households:
  expression_filename: seed_households_expressions.csv
  filename : seed_households.csv
  index_col: hh_id
  column_map:
    hhnum: hh_id

persons:
  expression_filename: seed_persons_expressions.csv
  filename : seed_persons.csv
  column_map:
    hhnum: hh_id
    SPORDER: per_num

geo_cross_walk:
  filename : geo_cross_walk.csv
  column_map:
    TRACTCE: TRACT

low_control_data:
  filename : control_totals_maz.csv

mid_control_data:
  filename : control_totals_taz.csv

meta_control_data:
  filename : control_totals_meta.csv

#output files
expanded_households:
  filename : households.csv
  output_fields : serialno, np, nwrkrs_esr, hincp
expanded_persons:
  filename : persons.csv
  output_fields : sporder, agep, relp, employed
```

### Controls File
The control variables input file specifies the controls used for expanding the population.  Like ActivitySim, Python expressions are used for specifying control constraints.  An example file is below.  

| target                          | geography | seed_table | importance | control_field | expression                                                          |
|---------------------------------|-----------|------------|------------|---------------|---------------------------------------------------------------------|
| num_hh                          | TAZ       | households | 1000000000 | HHBASE        | (households.WGTP > 0) & (households.WGTP < np.inf)                  |
| hh_size_4_plus                  | TAZ       | households | 5000       | HHSIZE4       | households.NP >= 4                                                  |
| hh_age_15_24                    | TAZ       | households | 500        | HHAGE1        | (households.AGEHOH > 15) & (households.AGEHOH <= 24)                |
| hh_inc_15                       | TAZ       | households | 500        | HHINC1        | (households.HHINCADJ > -999999999) & (households.HHINCADJ <= 21297) |
| students_fam_housing            | TAZ       | persons    | 500        | OSUFAM        | persons.OSUTAG == 1                                                 |
| hh_wrks_3_plus                  | TRACT     | households | 1000       | HHWORK3       | households.NWESR >= 3                                               |
| hh_by_type_sf                   | TRACT     | households | 1000       | SF            | households.HTYPE == 1                                               |
| persons_occ_8                   | REGION    | persons    | 1000       | OCCP8         | persons.OCCP == 8                                                   |

Where:

  - target is the name of the control in PopulationSim
  - geography is the geographic level of the control, as specified in `geographies`
  - seed_table is the seed table the control applies to and it can be `households` or `persons`.  If persons, then persons are aggregated to households using the count operator
  - importance is the importance weight for the control
  - control_field is the field in the control data input files that this control applies to
  - expression is a valid Python/Pandas expression that identifies seed households or persons that this control applies to

## Inputs Pre-processor
The inputs pre-processor reads each input table, runs pandas expressions (*_expressions.csv) against the table to create additional required table fields, and save the tables to the datastore.  For example, it processes raw Census tables to create the required fields for population synthesis.  The inputs pre-processor exposes all input tables to the expressions calculator so tables can be joined (such as households to persons for example). It reads the geographic crosswalk file in order to join meta, mid, and low level zone tables if needed.  The format of the expressions file follows ActivitySim, as shown in the example below.  The `seed_households` expressions file below operates on the `seed_households` input file and processes the `NPF` field to create the `FAMTAG` field, which is then used by PopulationSim in later steps.

|  Description   |  Target |  Expression           |
| -------------- | ------- | -----------           |
| HH is a family | FAMTAG  | pd.notnull( NPF ) * 1 |

## Outputs
  - Synthetic population
    - Expanded household and person files in CSV format, as specified in the settings file
  - System & data management
    - pipeline.h5 - HDF5 data pipeline, with a copy of each table after each model step in pandas format
    - checkpoints.csv - List of data tables in the data pipeline
    - asim.log - log file
  - Copies of input files
    - control_spec.csv, crosswalk.csv, geo_cross_walk.csv, low_control_data.csv, mid_control_data.csv, meta_control_data.csv, TAZ_controls.csv, TRACT_controls.csv, PUMA_controls.csv, REGION_controls.csv
  - Household data by model step
    - hh_weights_summary.csv - household weights by model step
    - incidence_table.csv - household control data incidence table
  - Balanced and intergerized weights for individual households by zone
    - TAZ_weights.csv, TAZ_weights_sparse.csv, TRACT_weights.csv, TRACT_weights_sparse.csv
  - Aggregate final household totals versus control totals
    - REGION_summary.csv, TAZ_PUMA_summary.csv, TAZ_summary.csv, TRACT_PUMA_summary.csv, TRACT_summary.csv