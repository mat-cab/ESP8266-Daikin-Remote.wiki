The scheduler can be tuned through the modification of the `source/include/Scheduler.h` file.

# `SCHEDULER_RESET_ERROR_SLEEP`
This set an arbitrary wait time in case the scheduler is not properly configured after a reset (for example, if the scheduler cannot be retrieved from the gist server).
Default value : 3600E3 (ms)

# `SCHEDULER_STRICT`
If set, this option allows the system to wake up approximately at the right timing for the next action execution.
This option is usefull if long cycles are used.  
For example, if using a 3600s, not setting this option would result in each action being executed between the scheduled time and the scheduled time + 3600s.  
If not set, then only the cycles are executed.  
Note that each measurements are still made when waking up for an action.
Default : defined