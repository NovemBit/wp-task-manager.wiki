## Create plugin main class, which should
* be singleton
* load the files / bootstrap

* handle plugin activation, deactivation, removal
* manage hooks and run appropriate controllers
* provide plugin-wide options like URLs and paths
* provide environmental options like debugging or developing
***
## Design the DB structure
***

## Design task runner controller interface specifying that an instance should
* be provided only once, should be used only from the task manager (PHP doesn't provide such a mechanism)

* run a given task
* log the results
### Implement enum for task execution result statuses
***

## Design task manager controller interface specifying that an instance should
* be singleton, run in a single thread
* use the task runner, holding its instance in a property

* keep itself running for a specified period of time
* decide should it run any task or not (may return constant true for the current phase)
* have a loop to start running the tasks
* choose the next task to run
* run a given task
* log management states
### Implement enum for management states
***

## Design the DAO and model interfaces
***
