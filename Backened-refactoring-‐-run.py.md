# step_add(..)
adds a step to the run, more specifically to the StepManager instance of the run

# step_remove(..)
removes a step, at a certain index or a specific step object

# step_calculate(..)
receives the inputs as a dict, and calculates the current step, and goes to the next - TODO this maybe should be changed or optionalized

# step_next()
goes to the next step

# available_runs
returns a list of available runs as string

# run_disk_path
returns a Path of the current run, if the current run is actually named.