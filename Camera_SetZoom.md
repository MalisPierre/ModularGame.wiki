[Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[SetZoom](https://github.com/MalisPierre/ModularGame/wiki/Camera_SetZoom)([Float](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/float) Value)


_____________________________________________
## Description:

SetZoom Allow you to set the zoom of the Camera.
In Perspective mode, the Zoom translate into the FieldOfView.
In Orthographic mode, the Zoom translate into the Camera Size.


___________________________________________
## Parameters:
* [Float](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/float) Value : The Value of the Zoom.


___________________________________________
## Code Example:

```
function Update()
	if  Framework.Input.CheckInput(Framework.CreateKeyCode("P")) then
		Framework.Camera.SetZoom(5.0)
        elseif  Framework.Input.CheckInput(Framework.CreateKeyCode("M")) then
                Framework.Camera.SetZoom(15.0)
        end
end
```