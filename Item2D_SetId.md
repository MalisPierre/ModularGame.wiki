void [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[SetId](https://github.com/MalisPierre/ModularGame/wiki/Item2D_SetId)(string Id)

_____________________________________________
## Description:

SetId set the Id of the UI Item.
___________________________________________
## Parameters:

* string Id: The New Id of the item
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function ChangeId()
     MyPanel = Framework.UserInterface_2D.FindPanel("MyPanelId")
     MyPanel.SetId("NewId")
     MyPanel = Framework.UserInterface_2D.FindPanel("NewId")
end
```