[Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[SetZoom](https://github.com/MalisPierre/ModularGame/wiki/Camera_SetZoom)


_____________________________________________
## Description:

SetZoom Allow you to set the zoom of the Camera.
In Perspective mode, the Zoom translate into the FieldOfView.
In Orthographic mode, the Zoom translate into the Camera Size.


___________________________________________
```

function Update()

	if  Framework.Input.CheckInput(Framework.Engine.Call("GetKey", {"CameraUp"})) then
		Framework.Camera.RotateUp(1.0)
	elseif  Framework.Input.CheckInput(Framework.Engine.Call("GetKey", {"CameraDown"})) then
		Framework.Camera.RotateDown(1.0)
	end

	if  Framework.Input.CheckInput(Framework.Engine.Call("GetKey", {"CameraRight"})) then
		Framework.Camera.RotateRight(1.0)
	elseif  Framework.Input.CheckInput(Framework.Engine.Call("GetKey", {"CameraLeft"})) then
		Framework.Camera.RotateLeft(1.0)
	end
end
```