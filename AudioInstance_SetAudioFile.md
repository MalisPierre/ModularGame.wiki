[AudioInstance](https://github.com/MalisPierre/ModularGame/wiki/AudioInstance).[SetAudioFile](https://github.com/MalisPierre/ModularGame/wiki/AudioInstance_SetAudioFile)(string SourcePath, bool IsLooping)


_____________________________________________
## Description:

SetAudioFile Allow you to set the Audio asset (mp3) to the AudioInstance.



___________________________________________
## Parameters:
* string SourcePath: The Path to the mp3 Asset.
* bool IsLooping: Boolean to loop the sound when it ends.


___________________________________________
## Code Example:

```
function SetAudio()
	Instance.SetAudioFile("ContentName:BundleName:AudioTest", true)
end
```