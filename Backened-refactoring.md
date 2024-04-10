# `run` object
## step_add(..)
adds a step to the run, more specifically to the StepManager instance of the run

## step_remove(..)
removes a step, at a certain index or a specific step object

## step_calculate(..)
receives the inputs as a dict, and calculates the current step, and goes to the next - TODO this maybe should be changed or optionalized

## step_next()
goes to the next step

## available_runs
returns a list of available runs as string

## run_disk_path
returns a Path of the current run, if the current run is actually named.


# `StepManager` object

## all_steps
returns a list of all the steps of the current workflow, in order

## current_step
returns the object of the current step

## previous_steps
returns a list of all the previous steps, useful for finding a step of a specific type with is_instance

## intensity_df
tries to find the last step with a valid intensity_df in the output

## metadata_df
tries to find the last step with a valid metadata_df in the output, mostly the metadata import step

## add_step(..)
handles adding a step to the stepmanager

## remove_step(..)
removes a step