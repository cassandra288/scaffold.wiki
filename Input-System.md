# Input System
Input system works via InputDevices, InputDrivers, InputProcessors and InputActions.

## InputDevices
InputDevices are creatable to allow for any input reading.
InputDevices contain many InputDeviceDrivers, one for each recognised input.
They also have access to PreUpdate() and PostUpdate() which is called before and after input processing respectively

## InputDrivers
InputDrivers come in different types, current types are:

- bool
- int
- float
- vec2
- vec3

## InputProcessors
There are no default InputProcessors as they can be used in tandem with InputActions to add post-processing to an input value. This can be used to, for example, clamp a value into ranges.

## InputActions
These are the most important part of the Input System. They allow you to create easy-to-interact with interfaces for drivers. They allow you to group drivers together and also allow you to add Input Processing. The most important part is the fact you can bind any number of functions to the InputAction that is called whenever the input changes. A code example of how to setup and use an input action is as follows:
```cpp
void TestInput(input::InputAction* action)
{
	if (action->GetData<bool>() == true)
		cpplog::Logger::Log("Input Down!", cpplog::Logger::DEBUG);
	else
		cpplog::Logger::Log("Input Up!", cpplog::Logger::DEBUG);
}

input::CreateAction("TestInput", "mouse/LButton")->onValueChange.connect<&TestInput>();
```
Note that the CreateAction function returns the action you create. You can store this pointer and also retrieve it later via the action name, like so.
```cpp
input::InputAction* action = input::GetAction("TestInput");
```