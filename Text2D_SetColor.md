void [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).[SetColor](https://github.com/MalisPierre/ModularGame/wiki/Text2D_SetColor)(Color NewColor)

_____________________________________________
## Description:

SetColor change the color of the [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).
___________________________________________
## Parameters:

* Color NewColor: The New Color to display (R,G,B,A)
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function ChangeTextColor()
	MyText= Framework.UserInterface_2D.FindPanel("LoadMenu").FindText("MyText")
	MyText.SetColor(Color(0.75, 0.75, 1.0, 1.0))
end
```