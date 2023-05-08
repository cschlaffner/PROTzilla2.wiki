## PROTzilla2/protzilla

This folder contains the backend where calculations happen, plots are created, workflows can be automatically executed with the runner. It should be usable on it's own, without the Django GUI.


### PROTzilla2/protzilla/run.py

On the class side, the Run deals with being able to continue runs and starting new ones.

On the instance side, the Run deals with making calculations by calling methods that return a dataframe and other outputs in a dict (importing, data preprocessing) or just a dict of outputs (data analysis, data integration). It also creates plots that belong to another same step (preprocessing) or are a step on their own (analysis, integration) and exports them.
Workflow manipulation is also handled in the Run. The run class is responsible for knowing the configuration of the run's workflow and the current location.
Each run has a History, which holds the previous results that get added when `next` gets called.


### PROTzilla2/protzilla/history.py

The History is mainly responsible for knowing the chosen method, parameters, plots, output dataframe and specific outputs (e.g. dropouts or p-values) of all previous steps. Depending on the set storage mode, it returns the data from memory or disk when they are requested. It also holds the information what outputs were saved by the user during Data Analysis.


### PROTzilla2/protzilla/importing
This folder contains the methods used for importing mass spectrometry data and metadata. Its methods have the same signature as data preprocessing, returning a protein intensities dataframe and a dict of other outputs.

### PROTzilla2/protzilla/data_preprocessing
This folder contains the methods for filtering, imputation, normalisation, outlier detection and methods to create the corresponding plots. Its methods have the same signature as importing, receiving an input a dataframe and returning a transformed dataframe together with a dict that contains other outputs specific to the method, such as dropouts, p-values or other values. The dataframe that is used as input is the output of the previous importing/data preprocessing step.

### PROTzilla2/protzilla/data_analysis
This folder contains methods that are used to analyse the outputs of the data preprocessing section and previous data analysis steps. Always using the previous output dataframe as input gets replaced by naming the steps that should be used and choosing the right output as input. Methods also do not have to return a dataframe, but return dataframes together with other outputs in the dictonary.

## PROTzilla2/ui/runs

The GUI follows Django's MVC architecture. There is an app that is responsible for executing runs and one that is responsible for creating workflows.
