## Create a new script:
Character**>x<**State 
Derive from CharacterState not MonoBehaviour
??Create empty constructor ?w/ :base(character)?
Add member functions & variables (EX: to Enter & exit state, start & end timers, etc.)

## Input Manager
Get**>x<**WasPressedThisFrame() => _inputActions.Character**.>x<.**WasPressedThisFrame();
In Unity: Scripts>Input>MyInputActions decide buttons

## Movement Data
change to include variables needed for functionality

## Character.cs
declare state
get state on Awake()
make timers in that region
make functionality in Functions region


Switch dash




