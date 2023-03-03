## PROTZilla

### RunManager
- multiple runs
- lazy loading, only creates runs when they are started

The run manager creates, continues and deletes Run objects. It knows how many Run objects exist. 


### Run
- knows state actual df
- has a history object
- ablauf (geplant)

The run class is responsible for knowing the configuration of the run's workflow, as well as the current and previous dataframe. Its history is handled by a History object. 

### History
- List of dicts: location, params, plots, dfs + data class: {index:location;params;plots;df}
- input/outputs
- von/auf plate
- name_to_index mapping

The History class is mainly responsible for knowing which is the current step and the chosen method, parameters, plots, dropouts and output dataframe of all previous steps. Depending on the set storage mode, it reads the data from memory or disk. 

### Methods
Each method receives as an input a dataframe and returns a transformed dataframe together with a DataClass? object, which contains any possible dropouts.

 

questions: 
Doesn't it make ore sense for the previous and current df to be in the History class?
Where does the calculate method belong?


## GUI

### Backend?

### Frontend?

