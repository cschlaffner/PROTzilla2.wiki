### How do the run, workflow, and history interact with one another?
The directory `user_data/workflows` contains **workflow** templates. 
They store the configuration of an analysis, which contains the order of steps and also their corresponding selected methods and parameters.
A workflow can be shared among users for reproducible results. <br>
When a user starts PROTzilla, they are asked to create a new **run** and select a workflow template.
A Run object from `protzilla/run.py` will be created, and a new folder with the name of the run will be generated in `user_data/runs`.
The selected workflow will be copied into the run directory and will be the `run.yaml` of this run. <br>
The run will follow the steps listed in the `run.yaml` and selected methods and parameter values as default. 
If no default methods or parameters are selected within `run.yaml`, default values from the django forms will be used. <br>
The **StepManger** instance of a run contains all steps and the corresponding inputs and outputs of the run. The Run class itself wraps higher-level operations for easier access, and usually is the the interface through which we operate.