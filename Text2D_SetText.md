void [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).[SetText](https://github.com/MalisPierre/ModularGame/wiki/Text2D_SetText)(string NewText)

_____________________________________________
## Description:

SetText change the text of the [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).
___________________________________________
## Parameters:

* string NewText: The New Text to display.
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function ChangeText()
	MyText= Framework.UserInterface_2D.FindPanel("LoadMenu").FindText("MyText")
	MyText.SetText("My New Text To Display")
end
```