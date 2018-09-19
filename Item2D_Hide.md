string [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[Hide](https://github.com/MalisPierre/ModularGame/wiki/Item2D_Hide)()

_____________________________________________
## Description:

Hide Hide the UI Item but does not destroy it (you can still access it and modify it)

___________________________________________
## Parameters:

* Void
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function HidePanel()
     MyPanel = Framework.UserInterface_2D.FindPanel("MyPanelId")
     MyPanel.Hide()
end
```