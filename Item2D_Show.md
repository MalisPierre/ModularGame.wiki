string [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[Show](https://github.com/MalisPierre/ModularGame/wiki/Item2D_Show)()

_____________________________________________
## Description:
Show Show the UI Item if [Hide](https://github.com/MalisPierre/ModularGame/wiki/Item2D_Hide) has been called before)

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

function UnhidePanel()
     MyPanel = Framework.UserInterface_2D.FindPanel("MyPanelId")
     MyPanel.Show()
end
```