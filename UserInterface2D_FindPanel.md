[Panel2D](https://github.com/MalisPierre/ModularGame/wiki/Panel2D) [UserInterface2D](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D).[FindPanel](https://github.com/MalisPierre/ModularGame/wiki/UserInterface2D_FindPanel)(string PanelId)


_____________________________________________
## Description:

FindPanel Allow you to get a [Panel2D](https://github.com/MalisPierre/ModularGame/wiki/Panel2D) from its Id.

___________________________________________
## Parameters:
* String PanelId: The Id of the Panel

___________________________________________
## Returns:
* [Panel2D](https://github.com/MalisPierre/ModularGame/wiki/Panel2D): The Panel Object Referene Or Nill

_____________________________________
## Code Example:

```
function FindSomePanel()
	PanelObj = Framework.UserInterface_2D.FindPanel("MyPanelId")
end
```