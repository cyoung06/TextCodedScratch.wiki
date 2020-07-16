# Events Module

Event module contains blocks / events defined in Events tab except for broadcast

Event module can be imported via

```
Require "Events";
```

## Defined Functions

N/A

## Defined Events

`Events::OnGreenFlagClicked` : Triggers when green flag gets clicked

`Events::OnKeyPressed` : Triggers when key gets pressed (Requires constant parameter)

`Events::OnBackdropSwitch` : Triggers when backdrop switches (Requires constant parameter)

`Events::OnLoudnessGreaterThan` : Triggers when loudness gets greater than the parameter (Requires constant or variable parameter)

`Events::OnTimerGreaterThan` : Triggers when timer gets greater than the parameter (Requires constant/variable parameter)
