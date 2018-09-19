string [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[GetId](https://github.com/MalisPierre/ModularGame/wiki/Item2D_GetId)()


_____________________________________________
## Description:

GetId return the Id of the UI element.
___________________________________________
## Parameters:
* Void



___________________________________________
## Code Example:

```
function Update()
        CurrentZoom = Framework.Camera.GetZoom()
	if  Framework.Input.CheckInput(Framework.CreateKeyCode("P")) then
		Framework.Camera.SetZoom(CurrentZoom + 1.0)
        elseif  Framework.Input.CheckInput(Framework.CreateKeyCode("M")) then
                Framework.Camera.SetZoom(CurrentZoom - 1.0)
        end
end
```