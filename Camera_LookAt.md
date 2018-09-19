[Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[LookAt](https://github.com/MalisPierre/ModularGame/wiki/Camera_LookAt)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) Target)


_____________________________________________
## Description:

LookAt Rotate The Camera Toward The Target Immediatly.


___________________________________________
## Parameters:
* [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) Target: The Targeted Position

___________________________________________
## Code Example:

```
function Update()
        TargetPos = Ennemy.GetPosition()
        Framework.Camera.LookAt(TargetPos)
end
```