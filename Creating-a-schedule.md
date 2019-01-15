# Schedule creation
A schedule must be created so that the AC remote knows what and when to do it.
The following actions are possible:
  * AC\_START
  * AC\_STOP
  * SEND\_MEASURE
  * UPDATE\_CYCLE
  * UPDATE\_SCHEDULE

In the gist file for the schedule, the format is the following:

`<ACTION\_TYPE>;<Execute\_on\_mondays?>;<Execute\_on\_tuesdays?>;<Execute\_on\_wednesdayss?>;<Execute\_on\_thursdays?>;<Execute\_on\_fridays?>;<Execute\_on\_saturdays?>;<Execute\_on\_sundays?>;<Hour>;<Minute>;<Second>;<Additional\_Data>`

Each `<Execute\_on\_day>` can be 0 (not executed on that day) or 1 (executed on that day).

## `<ADDITIONAL\_DATA>` Parameter
The `<ADDITIONAL\_DATA>` depends on the action.

### `AC\_STOP`, `SEND\_MEASURE` and `UPDATE\_SCHEDULE`
For `AC\_STOP`, `SEND\_MEASURE` and `UPDATE\_SCHEDULE`, no additional data is required.

### `AC\_START`
For `AC\_START`, the following data is required:

`<AC\_MODE>;<Temperature>;<Fan\_Speed>;<Enable\_Swing\_LeftRight>;<Enable\_Swing\_UpDown>;<Enable\_Powerful>;<Enable\_Silent>;<Enable\_IntelligentEye>`

`<AC\_MODE>` is one of the following `HEAT`, `DRY`, `FAN`, `COOL`, `AUTO`.

`<Temperature>` is in degree Celsius.

All `<Enable>` functions are 0 (not activated) or 1 (activated).

### `UPDATE\_CYCLE`
For `UPDATE\_CYCLE`, the following data is required:

`<Cycle\_Time>`

The `<Cycle\_Time>` is set in seconds.