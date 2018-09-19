[Camera](https://github.com/MalisPierre/ModularGame/wiki/Camera).[MoveToward](https://github.com/MalisPierre/ModularGame/wiki/Camera_MoveToward)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) TargetPos, [Float](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/float) Speed)


_____________________________________________
## Description:

MoveToward Move The Camera Toward The Target Over Time, with Speed as parameter


___________________________________________
## Parameters:
* [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) TargetPos: The Targeted Position
* [Float](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/float) Speed: The Speed or Step to move the Camera

___________________________________________
## Code Example:


```
function Update()
        TargetPos = Observation.GetPosition()
        Framework.Camera.MoveToward (TargetPos, 5.0)
end
```
