## Purpose

Oregon DOT currently uses multiple tools for population synthesis, including the MAG PopSyn III, the [Oregon Statewide Model](https://github.com/tlumip/tlumip) (SWIM) Synthetic Population Generator (SPG) I and II, and a population synthesizer implemented as part of [VisionEval](https://github.com/gregorbj/VisionEval). Each tool is somewhat different and has advantages and disadvantages that are documented elsewhere.  The purpose of this project is to replace the current tools with one open source population synthesizer that is integrated within SWIM and meets ODOT's needs for generating synthetic populations at the urban and regional level.

## Overview
PopulationSim will be implemented in the [ActivitySim](https://github.com/UDST/activitysim) framework.  As summarized [here](https://udst.github.io/activitysim/#software-design), being implemented in the ActivitySim framework means:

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
    - [ORCA](https://github.com/UDST/orca) is used for running the overall model system and for defining dynamic data tables, columns, and injectables (functions). Model steps are executed as steps registered with ORCA.
  - Expressions
    - Model expressions are in CSV files and contain Python expressions, mainly pandas/numpy expression that operate on the input data tables. This helps to avoid modifying Python code when making changes to the model calculations. 
  - [Code Documentation](https://udst.github.io/activitysim/development.html)
    - Python code according to [pep8](http://legacy.python.org/dev/peps/pep-0008/) style guide
    - Written in [reStructuredText](http://docutils.sourceforge.net/rst.html) markup, built with [Sphinx](http://www.sphinx-doc.org/en/stable/) and docstrings written in [numpydoc](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
  - [Testing](https://udst.github.io/activitysim/development.html)
    - A protected master branch that can only be written to after tests have passed
    - [pytest](https://udst.github.io/activitysim/development.html) for tests
    - [TravisCI](https://travis-ci.org) for building and testing with each commit

PopulationSim also requires an optimization library for integerizing results.  Currently the software makes use of the open source and easy to install [ortools](https://github.com/google/or-tools) and [cvxpy] (https://github.com/cvxgrp/cvxpy) packages.  The ortools package is used by PopSyn3 and has a more compiled, object-oriented design interface.  The cvxpy package is a more modern package and has a vectorized design interface, which better aligns with the framework design.  Both are currently supported by the prototype, but cvxpy is preferred for its vectorized interface.

## Model Steps (i.e. processors)
The model steps are likely to be:

  - `orca.run(['input_pre_processor'])` - read input tables, processes with pandas expressions, and creates tables in the datastore.
  - `orca.run(['setup_data_structures'])` - setup geographic correspondence, seeds, control sets, weights, expansion factors, and incidence tables
  - `orca.run(['initial_seed_balancing'])` - seed balancing
  - `orca.run(['meta_control_balancing'])` - meta level control balancing
  - `orca.run(['final_seed_balancing'])` - final balancing for each seed zone with aggregated low and mid-level controls and distributed meta-level controls
  - `orca.run(['integerize_final_seed_weights'])` - for each seed zone integerize the household weights
  - `orca.run(['sub_balancing'])` - iteratively loop through seed zones, balance all mid level zones within the seed zone, and integerize the resulting household weights.
  - `orca.run(['low_balancing'])` - iteratively loop through mid level zones, balance all low level zones within the mid level zone, and integerize the resulting household weights.
  - `orca.run(['expand_population'])` - expand household and person records with final weights to one household and one person record per weight with unique IDs
  - `orca.run(['summarize'])` - write summary files - balance and integerizer results by geography 
  - `orca.run(['write_results'])` - write the expanded household and person files to CSV files

## Folder / File Setup
  - run_populationsim.py - runs PopulationSim, which runs the steps described above
  - configs folder - configuration settings
    - settings.yaml - settings such as input table names, table key fields, expression files, etc.  An example settings file is below.
    - controls.csv - control variables input file which specifies the controls used for expanding the population.  Like ActivitySim, Python expressions are used for specifying control constraints.  An example file is below.  

### Settings File
```
store: calm_psim.h5
seed_households:
  filename : pums_hhs.csv     
  id : hhnum
  seed_zone_id : puma
  weight : wgtp
seed_persons: 
  filename : pums_pers.csv
  hh_id : SERIALNO
lower_level_geographies: mid,low
geographic_crosswalk:
  filename : geocwalk.csv
  seed_id : puma
  meta_id : district
  mid_id : taz
  low_id : maz
meta_control_data :
  filename : districts.csv
  id : district
mid_control_data :
  filename : tazs.csv
  id : taz
low_control_data :
  filename :  mazs.csv
  id : maz
input_pre_processor: 
  seed_households : seed_households_expressions.csv 
  seed_persons : seed_persons_expressions.csv 
  meta_control_data : meta_control_data_expressions.csv 
  mid_control_data : mid_control_data_expressions.csv 
  low_control_data : low_control_data_expressions.csv 
controls : controls.csv
maxExpansionFactor : 15
expanded_households :
  filename : households.csv
  output_fields : serialno, np, nwrkrs_esr, hincp
expanded_persons :
  filename : persons.csv
  output_fields : sporder, agep, relp, employed
```
  - data folder - scenario inputs
    - seed households records table
    - seed persons records table
    - meta zones data table (i.e. controls and other data)
    - mid level zones data table (i.e. controls and other data)
    - low level zones data table (i.e. controls and other data)
    - geographic crosswalk
  - outputs folder - key outputs
    - households.csv - expanded households
    - persons.csv - expanded persons
    - psim.hdf5 - HDF5 datastore

### Control Variables
The control variables input file (controls.csv) specifies the controls used for expanding the population.  Like ActivitySim, Python expressions are used for specifying control constraints.  An example file is below.  

| Description | Total HH Control | Geography | Seed Table | Importance | Control Field | Expression |
| ---------- | -------           | --------------| ----------    |  --------- | ------------- | ---------- |
| Num HHs  | True          |  low          | households | 10000 | HHBASE  | (WGTP > 0) & (WGTP < np.inf) |
| Num HHs by persons per HH | False |   low          | households | 5000 | HHSIZE1 | NP == 1 |
| Num HHs by persons per HH | False |  low          | households | 5000 | HHSIZE2 | NP == 2 |
| Num HHs by persons per HH | False |  low          | households | 5000 | HHSIZE3 | NP == 3 |
| Num students by housing type | False |  low          | persons | 10000 | OSUFAM | OSUTAG == 1 |
| Num HH by household type | False |  mid | households | 100 | SF| HTYPE == 1 |
| Num persons by occupation category | False |  meta | households | 100 | OCCP1 | OCCP == 1 |

Where:

  - Geography can be `meta` or a lower_level_geography (such as `mid`, and `low`)
  - Seed Table can be `households` or `persons` and if `persons`, then it aggregates to household using the `COUNT`

## Setting Up and Running PopulationSim
  - Setup / Installation
     - Clone the repository to your computer
     - Cd to the repository folder
     - Run `python setup.py develop` to install the package 
  - Run the existing CALM data example (prototype example)
    - Cd to the `example_calm` folder
    - Run `python run_populationsim.py`
  - Run the tested simple example (which is not currently working)
    - Cd to the `example_test` folder
    - Run `python run_populationsim.py`
  - Run the new/revised CALM data example (which is not currently working)
    - Cd to the `example_new_calm` folder
    - Run `python convert_rsg_data.py`
    - Run `python run_populationsim.py`

## Inputs Pre-processor
The inputs pre-processor reads each input table, runs pandas expressions (*_expressions.csv) against the table to create additional required table fields, and save the tables to the datastore.  For example, it processes raw Census tables to create the required fields for population synthesis.  The inputs pre-processor exposes all input tables to the expressions calculator so tables can be joined (such as households to persons for example). It reads the geographic crosswalk file in order to join meta, mid, and low level zone tables if needed.  The format of the expressions file follows ActivitySim, as shown in the example `seed_households` expressions file below which operates on the `NPF` field:

|  Description   |  Target |  Expression           |
| -------------- | ------- | -----------           |
| HH is a family | FAMTAG  | pd.notnull( NPF ) * 1 |
