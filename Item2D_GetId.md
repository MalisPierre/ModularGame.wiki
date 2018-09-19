string [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[GetId](https://github.com/MalisPierre/ModularGame/wiki/Item2D_GetId)()

_____________________________________________
## Description:

GetId return the Id of the UI Item.
___________________________________________
## Parameters:

* Void
___________________________________________
## Returns:

* String: The Id of the UI Item.

___________________________________________
## Code Example:

```
function DisplayId()
     MyPanel = Framework.UserInterface_2D.FindPanel("MyPanelId")
     MyPanelId = MyPanel.GetId()
     Framework.IDebug("Panel id = {" .. MyPanelId .. "}")
end
```