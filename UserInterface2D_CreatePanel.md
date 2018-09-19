Void [UserInterface2D](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D).[CreatePanel](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D_CreatePanel)(string ScriptId, string PanelId)


_____________________________________________
## Description:

CreatePanelAllow you to Create a new [Panel2D](https://github.com/MalisPierre/ModularGame/wiki/Panel2D) Prefab and Display it into the HUD.


___________________________________________
## Parameters:
* String AssetId: The Path of the Prefab To load into the GUI
* String PanelId: The New Id of the Panel

___________________________________________
## Returns:
* Void

_____________________________________
## Code Example:

```
function OpenDialogPanel()
	Framework.UserInterface_2D.CreatePanel("C:ui:UI/DialogMenu", "DialogMenu")
	Framework.UserInterface_2D.FindPanel("DialogMenu").Initialize()
	Framework.UserInterface_2D.FindPanel("DialogMenu").Call("Init", {})
end
```