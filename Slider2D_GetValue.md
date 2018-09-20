float [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D).[GetValue](https://github.com/MalisPierre/ModularGame/wiki/Slider2D_GetValue)()

_____________________________________________
## Description:

GetValue get the current value of the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) as a float

___________________________________________
## Parameters:

* void
___________________________________________
## Returns:

* float: The Current Value of the Slider.Default value set in Unity Inspector.

___________________________________________
## Code Example:

```
function Init()
        SliderObj = Framework.UserInterface_2D.FindPanel("DialogMenu").FindSlider("Slider")
	SliderObj.Show()
	SliderObj.SetPadding(false)
	SliderObj.SetMinValue(0)
	SliderObj.SetMaxValue(10)
	SliderObj.SetValue(2)
        SliderValue = SliderObj.GetValue()
        --SliderValue == 2
end
```