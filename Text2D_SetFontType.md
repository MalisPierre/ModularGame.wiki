void [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).[SetFontSize](https://github.com/MalisPierre/ModularGame/wiki/Text2D_SetFontSize)(Font NewFont)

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
function ChangeTextFont()
        NewFont = Framework.GetAssetManager().GetFont("ContentName:BundleName:Fonts/FontName")
	MyText= Framework.UserInterface_2D.FindPanel("LoadMenu").FindText("MyText")
	MyText.SetFont(NewFont)
end
```