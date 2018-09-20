# Class [Element](https://github.com/MalisPierre/ModularGame/wiki/Element)



_______________________________________
## Description:

This Class allow you to easily handle a GameObject in Unity, like the player, the obstacles or the AI.

______________________________________
## Functions:

void [SetParent](https://github.com/MalisPierre/ModularGame/wiki/Element_SetParent)(Element Obj)

void [Hide](https://github.com/MalisPierre/ModularGame/wiki/Element_Hide)()

void [Show](https://github.com/MalisPierre/ModularGame/wiki/Element_Show)()

string [GetTag](https://github.com/MalisPierre/ModularGame/wiki/Element_GetTag)()

string [GetLayer](https://github.com/MalisPierre/ModularGame/wiki/Element_GetLayer)()

string [GetName](https://github.com/MalisPierre/ModularGame/wiki/Element_GetName)()

void [Delete](https://github.com/MalisPierre/ModularGame/wiki/Element_Delete)()

-----------------------------

int [GetElementCount](https://github.com/MalisPierre/ModularGame/wiki/Element_GetElementCount)()

Element [GetElement](https://github.com/MalisPierre/ModularGame/wiki/Element_GetElement)(int Idx)

Element [FindElement](https://github.com/MalisPierre/ModularGame/wiki/Element_FindElement)(string Id)

---------------------------

void [LookAtY](https://github.com/MalisPierre/ModularGame/wiki/Element_LookAtY)(Vector3 TargetPos, Vector3 Offset)

void [LookAt](https://github.com/MalisPierre/ModularGame/wiki/Element_LookAt)(Vector3 TargetPos)

Vector3 [GetPosition](https://github.com/MalisPierre/ModularGame/wiki/Element_GetPosition)()

void [SetPosition](https://github.com/MalisPierre/ModularGame/wiki/Element_SetPosition)(Vector3 Pos)

void [MoveUp](https://github.com/MalisPierre/ModularGame/wiki/Element_MoveUp)(float Speed)

void [MoveRight](https://github.com/MalisPierre/ModularGame/wiki/Element_MoveRight)(float Speed)

void [MoveForward](https://github.com/MalisPierre/ModularGame/wiki/Element_MoveForward)(float Speed)

void [MoveToward](https://github.com/MalisPierre/ModularGame/wiki/Element_MoveToward)(Vector3 TargetPos, float Speed)
