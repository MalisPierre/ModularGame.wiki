void[Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D).[SetPadding](https://github.com/MalisPierre/ModularGame/wiki/Slider2D_SetPadding)(bool PaddingMode)

_____________________________________________
## Description:

SetPadding to true force the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) to change value step by step, one by one.

SetPadding to false allow the [Slider2D](https://github.com/MalisPierre/ModularGame/wiki/Slider2D) to change value smoothly.
___________________________________________
## Parameters:

* bool PaddingMode:true to enable padding, false to disable padding.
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
end
```