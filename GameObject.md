<sub> Inherits from: [Object](https://docs.unity3d.com/ScriptReference/Object.html) | namespace: CosmosEngine </sub>

Hello What can we do?
## Description

# Code

## Constructors
|Constructor|Description|
|---------:|---|
|GameObject()|Creates a new empty game object.|
|GameObject(string name)|Creates a new empty game object with a given name.|
|GameObject(string name, params Type[] components)|Creates a new game object with a given name and a list of [components](https://github.com/GnomenxD/Cosmos/wiki/Components) that will be added at instantiation.|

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