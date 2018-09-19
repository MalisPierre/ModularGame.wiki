void [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).[SetFontSize](https://github.com/MalisPierre/ModularGame/wiki/Text2D_SetFontSize)(int Size)

_____________________________________________
## Description:

SetFontSize change the size of the [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).
___________________________________________
## Parameters:

* int Size: The new size of the font (recommended 6-94)
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function ChangeTextSize()
	MyText= Framework.UserInterface_2D.FindPanel("LoadMenu").FindText("MyText")
	MyText.SetFontSize(16)
end
```