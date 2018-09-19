string [Item2D](https://github.com/MalisPierre/ModularGame/wiki/Item2D).[Delete](https://github.com/MalisPierre/ModularGame/wiki/Item2D_Delete)()

_____________________________________________
## Description:

Delete Destroy Permanently the UI Item from the GUI.
___________________________________________
## Parameters:

* Void
___________________________________________
## Returns:

* Void

___________________________________________
## Code Example:

```
function DestroyText()
     MyPanel = Framework.UserInterface_2D.FindPanel("MyPanelId")
     MyText = MyPanel.FindText("MyTextId")
     MyText.Delete()
end
```