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


## `Run` object
### step_add(..)
adds a step to the run, more specifically to the StepManager instance of the run

### step_remove(..)
removes a step, at a certain index or a specific step object

### step_calculate(..)
receives the inputs as a dict, and calculates the current step, and goes to the next - TODO this maybe should be changed or optionalized

### step_next()
goes to the next step

### available_runs
returns a list of available runs as string

### run_disk_path
returns a Path of the current run, if the current run is actually named.

### current_messages

### current_plots

### current_outputs

## `StepManager` object

### all_steps
returns a list of all the steps of the current workflow, in order

### current_step
returns the object of the current step

### previous_steps
returns a list of all the previous steps, useful for finding a step of a specific type with is_instance

### intensity_df
tries to find the last step with a valid intensity_df in the output

### metadata_df
tries to find the last step with a valid metadata_df in the output, mostly the metadata import step

### add_step(..)
handles adding a step to the stepmanager

### remove_step(..)
removes a step

## What we still need to do to get the frontend in combination with the backend running

The new frontend consists of the following views:
* index (working)
* detail (not working)
* change_method (not working, should be fixed last)
* create (working)
* continue_ (not working (easy to fix))
* next_ (not working (easy to fix))
* back (not working (easy to fix))

The following views still need to be added to the new frontend. All of them are not working:
* navigate
* add
* delete_step
* export_workflow
* calculate
* plot
* add_name
* results_exist_json
* outputs_of_step
* download_plots
* tables
* tables_content
* protein_graph

### More granular Run related tasks
(Please also check the box if you work on task, so others can see which task is still free)

- [X] Get current step messages. (Needed for details view)
- [X] Get current plots. (Needed for details view)
- [ ] Get current outputs. (Needed for details view)
- [X] Get and display history. (Needed for details view)
- [X] Get result_df. (No longer needed, was replaced with finished attribute in Step) 
- [X] Get and display sidebar. (Needed for details view)
- [X] Check if run is at last step. (Needed for details view)
- [ ] Export the current workflow. (Needed for export workflow view)
- [ ] Create plot for current steps. (Needed for plot view)
- [ ] Set name to the results of a step (output). (Needed for add_name view)
- [X] Export plots. (Needed for download_plots)
