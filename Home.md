## Purpose

Oregon DOT currently uses multiple tools for population synthesis, including the MAG PopSyn III, the [Oregon Statewide Model](https://github.com/tlumip/tlumip) (SWIM) Synthetic Population Generator (SPG) I and II, and a population synthesizer implemented as part of [VisionEval](https://github.com/gregorbj/VisionEval). Each tool is somewhat different and has advantages and disadvantages.  The purpose of this project is to replace the current tools with one open source population synthesizer that is integrated within SWIM and meets ODOT's needs for generating synthetic populations at the urban and regional level.

### Design
  - [[Initial Software Design| Software Design]]

### Setting Up and Running PopulationSim
  - Setup 
     - Clone the repo
     - Cd to the repo folder
     - Run `python setup.py develop`
  - Tested Example
    - Cd to the `example_test` folder
    - Run `python run_populationsim.py`
  - CALM Example
    - Cd to the `example_calm` folder
    - Run `python convert_calm_data.py`
    - Run `python run_populationsim.py`
