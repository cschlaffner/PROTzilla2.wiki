## general new architecture
Generally, in the folder `protzilla/`
To start, instead of going to [127.0.0.1/runs](127.0.0.1/runs) please go to  [127.0.0.1/runs_v2](127.0.0.1/runs_v2)
### `Run` - run_v2.py
this handles high-level run operations, like calculation and is the interface for the `views.py` file. is used in the `Run` class

### `StepManager` - steps.py

### `Step` - steps.py
This is the blank slate for any step, specific steps inherit from this

### `DiskOperator` - disk_operator.py
this encapsulates all the disk operations like writing and reading. is used in the `Run` class

## What we still need to do to get the frontend in combination with the backend running

The new frontend consists of the following views:
* change_method (not tested)

The following views still need to be added to the new frontend. All of them are not working:
* navigate
* export_workflow
* plot
* outputs_of_step
* download_plots

### More granular Run related tasks
(Please also check the box if you work on task, so others can see which task is still free)

- [ ] Create plot for current steps. (Needed for plot view)
- [ ] refactir the form submit() method to remove redundancy

# How to add a new step

1. Identify the method you want to add (via location_mapping.py)
2. Find the corresponding file to add it into in protzilla/methods/
3. Add the Method class
- display_name, operation (formerly known as step), method_description
- parameter_names and output_names for validating the input when calling the actual method and for making sure the output is good (meaning the method has worked correctly and results are fine)
+ method(): this is a method that just calls the actual method, nothing to do here really except implement it
+ get_input_dataframe(): this is for gathering the dataframes the method requires from previous steps
IMPORTANT: for getting the outputs of previous steps, ALWAYS use the method get_step_output() of the StepManager. 
If the front-end passes an instance_identifier here, please also pass this along to the get_step_output()
4. Add the MethodForm class in the corresponding file in ui/runs_v2/forms/
- add the parameters by setting a class variable with the same name of the parameter (IMPORTANT) 
- if required and sensible, add a field to select the output instance of the previous step that is used as input for the current step
5. test it
6. DONE :) 