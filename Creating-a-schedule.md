# Schedule creation
A schedule must be created so that the AC remote knows what and when to do it.
The following actions are possible:
  * `AC_START`
  * `AC_STOP`
  * `SEND_MEASURE`
  * `UPDATE_CYCLE`
  * `UPDATE_SCHEDULE`

In the gist file for the schedule, the format is the following:

`<ACTION_TYPE>;<Execute_on_mondays?>;<Execute_on_tuesdays?>;<Execute_on_wednesdayss?>;<Execute_on_thursdays?>;<Execute_on_fridays?>;<Execute_on_saturdays?>;<Execute_on_sundays?>;<Hour>;<Minute>;<Second>;<Additional_Data>`

Each `<Execute_on_day>` can be `0` (not executed on that day) or `1` (executed on that day).

## `<ADDITIONAL_DATA>` Parameter
The `<ADDITIONAL_DATA>` depends on the action.

### `AC_STOP`, `SEND_MEASURE` and `UPDATE_SCHEDULE`
For `AC_STOP`, `SEND_MEASURE` and `UPDATE_SCHEDULE`, no additional data is required.

### `AC_START`
For `AC_START`, the following data is required:

`<AC_MODE>;<Temperature>;<Fan_Speed>;<Enable_Swing_LeftRight>;<Enable_Swing_UpDown>;<Enable_Powerful>;<Enable_Silent>;<Enable_IntelligentEye>`

`<AC_MODE>` is one of the following `HEAT`, `DRY`, `FAN`, `COOL`, `AUTO`.

`<Temperature>` is in degree Celsius.

All `<Enable>` functions are 0 (not activated) or 1 (activated).
### `UPDATE_CYCLE`
For `UPDATE_CYCLE`, the following data is required:

`<Cycle_Time>`

The `<Cycle_Time>` is set in seconds.
A value of `0` should not be set (would deepsleep forever)