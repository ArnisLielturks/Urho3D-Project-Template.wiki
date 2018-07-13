# Input binding
This sample includes a way how to map controls to specific game actions, all code related to this is here: https://github.com/ArnisLielturks/Urho3D-Empty-Project/tree/master/Source/Input

To enable this functionality, `BaseApplication` class contains
```
context_->RegisterFactory<ControllerInput>();
context_->RegisterSubsystem<ControllerInput>();
```

ControllerInput is created as a subsystem which will deal with all the user controls.

For instance, this sample uses these actions:
```
static const unsigned CTRL_FORWARD = 1;
static const unsigned CTRL_BACK = 2;
static const unsigned CTRL_LEFT = 4;
static const unsigned CTRL_RIGHT = 8;
static const unsigned CTRL_JUMP = 16;
static const unsigned CTRL_ACTION = 32;
static const unsigned CTRL_SPRINT = 64;
static const unsigned CTRL_UP = 128;
```
## Mapping new keys to actions
each of these actions can be mapped against any keyboard/mouse/joystick key. To start mapping action to specific control, you must call this event

C++ and AngelScript
```
VariantMap data;
data["ControlAction"] = 1; //1 - CTRL_FORWARD
SendEvent("StartInputMapping", data);
```

When this event is called, ControllerInput will record the first key that was pressed after the event. One key can be used only once, if you use the same key for different action, previous action key will be cleared.

When mapping stops, `InputMappingFinished` event will be sent out with these parameters
```
eventData["Controller"].GetString(); 
eventData["Controller"].GetString(); 
eventData["Controller"].GetString(); 
eventData["Controller"].GetString(); 
```

## Reading the actual controls

C++
```
Controls controls = GetSubsystem<ControllerInput>()->GetControls();
if (controls.IsDown(CTRL_FORWARD)) {
    // DO something
}
```