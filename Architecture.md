## PROTZilla

### Run
On the class side, the Run deals with being able to continue runs and starting new ones.

On the instance side, the Run deals with making calculations by calling methods to transfrom the current dataframe it holds. 
It has a history.
The run class is responsible for knowing the configuration of the run's workflow.


### History
The History is mainly responsible for knowing the chosen method, parameters, plots, output dataframe and specific outputs (e.g. dropouts or p-values) of all previous steps. Depending on the set storage mode, it reads the data from memory or disk. It also holds the information what outputs were saved by the user during Data Analysis.


### Calculation Methods
Each method receives as an input a dataframe and returns a transformed dataframe together with a dict that contains other outputs specific to the method, such as dropouts or p-values.


Doesn't it make ore sense for the previous dataframe to be in the History class?


## GUI

The GUI follows Django's MVC architecture. There is an app that is responsible for executing runs and one that is responsible for creating workflows.
