<sub> Inherits from: [Object](https://docs.unity3d.com/ScriptReference/Object.html) | namespace: CosmosEngine </sub>

Hello What can we do?
## Description

# Code

## Constructors
GameObject()  
GameObject(string name)  
GameObject(string name, params Type[] components)  

| | | |
|---|---|---|
|GameObject()| | |
|GameObject(string name)| | |
|GameObject(string name, params Type[] components)| | |

## Methods


# Examples
To create a Game Object the new
```c#
using CosmosEngine;

public class CreateGameObjectExample : GameBehaviour
{
	public void NewObject()
	{
		GameObject gameObject = new GameObject();
	}
	
	public void CreateObject()
	{
		GameObject gameObject = GameObject.Create();
	}
}
```

## Details

The background color should be `#ffffff` for light mode and `#0d1117` for dark mode.


| Methods| THING-TO-RANK |
|-----:|---------------|
|GameObject()|               |
|     2|               |
|     3|               |