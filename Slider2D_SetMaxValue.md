void [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D).[SetMaxValue](https://github.com/MalisPierre/ModularGame/wiki/Slider2D_SetMaxValue)(float NewValue)

_____________________________________________
## Description:

SetMaxValue set the maximum value of the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) as a float

___________________________________________
## Parameters:

* float NewValue: The new maximum Value of the Slider.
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