void [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D).[SetMinValue](https://github.com/MalisPierre/ModularGame/wiki/Slider2D_SetMinValue)(float NewValue)

_____________________________________________
## Description:

SetMinValue set the minimum value of the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) as a float

___________________________________________
## Parameters:

* float NewValue: The new minimum Value of the Slider.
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
        --SliderValue == 2
end
```