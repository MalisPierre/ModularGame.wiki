void [UserInterface2D](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D).[DeletePanel](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D_DeletePanel)(string PanelId)


_____________________________________________
## Description:

DeletePanel Destroy the specified [Panel2D](https://github.com/MalisPierre/ModularGame/wiki/Panel2D) from the Game.


___________________________________________
## Parameters:
* String PanelId: The Id of the Panel To Delete

___________________________________________
## Returns:
* Void

_____________________________________
## Code Example:

```
function CloseDialogPanel()
	Framework.UserInterface_2D.DeletePanel("DialogMenu")
end
```