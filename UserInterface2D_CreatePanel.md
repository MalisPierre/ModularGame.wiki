void [UserInterface2D](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D).[CreatePanel](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D_CreatePanel)(string ScriptId, string PanelId)


_____________________________________________
## Description:

CreatePanelAllow you to Create a new Panel Prefab and Display it into the HUD.


___________________________________________
## Parameters:
* String ScriptId: The Path of the Script To load
* String PanelId: The New Id of the Panel

___________________________________________
## Code Example:

```
function OpenDialogPanel()
	Framework.UserInterface_2D.CreatePanel("C:ui:UI/DialogMenu", "DialogMenu")
	Framework.UserInterface_2D.FindPanel("DialogMenu").Initialize()
	Framework.UserInterface_2D.FindPanel("DialogMenu").Call("Init", {})
end
```