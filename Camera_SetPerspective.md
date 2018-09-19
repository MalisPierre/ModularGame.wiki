[Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[SetPerspective](https://github.com/MalisPierre/ModularGame/wiki/Camera_SetPerspective)(Void)


_____________________________________________
## Description:

SetPerspective Allow you to set the Camera to Perspective Mode.
Usefull for 3d Games.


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