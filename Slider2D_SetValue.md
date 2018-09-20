void [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D).[SetValue](https://github.com/MalisPierre/ModularGame/wiki/Slider2D_SetValue)(float NewValue)

_____________________________________________
## Description:

SetValue  set the current value of the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) as a float

___________________________________________
## Parameters:

* float NewValue: The new current Value of the Slider.
___________________________________________
## Returns:

* void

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
end
```