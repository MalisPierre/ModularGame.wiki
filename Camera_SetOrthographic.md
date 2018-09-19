void [Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[SetOrthographic](https://github.com/MalisPierre/ModularGame/wiki/Camera_SetOrthographic)(Void)


_____________________________________________
## Description:

SetOrthographic Allow you to set the Camera to Orthographic Mode.
Usefull for 2d Games.


___________________________________________
## Parameters:
* Void

___________________________________________
## Code Example:

```
function Update()
	if  Framework.Input.CheckInput(Framework.CreateKeyCode("P")) then
		Framework.Camera.SetOrthographic()
        elseif  Framework.Input.CheckInput(Framework.CreateKeyCode("M")) then
                Framework.Camera.SetPerspective()
        end
end
```