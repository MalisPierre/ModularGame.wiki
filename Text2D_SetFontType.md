void [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).[SetFontType](https://github.com/MalisPierre/ModularGame/wiki/Text2D_SetFontType)(Font NewFont)

_____________________________________________
## Description:

SetFontType change the Font of the [Text2D](https://github.com/MalisPierre/ModularGame/wiki/Text2D).
___________________________________________
## Parameters:

* Font NewFont: The New Font to display the text in.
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