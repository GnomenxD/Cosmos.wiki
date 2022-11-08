<sub> namespace: CosmosEngine | Inherits from: [Object](https://docs.unity3d.com/ScriptReference/Object.html) </sub>

Hello What can we do?
## Description

# Code

## Properties
|Type|Name|Description|
|:---|:---|:---|
|||

## Constructors
|Constructor|Description|
|:---|:---|
|GameObject()|Creates a new empty game object.|
|GameObject(string name)|Creates a new empty game object with a given name.|
|GameObject(string name, params Type[] components)|Creates a new game object with a given name and a list of [components](https://github.com/GnomenxD/Cosmos/wiki/Components) that will be added at instantiation.|

## Methods
|Type|Method|Description|
|:---|:---|:---|
|||

# Examples
Creating a game object is very simple. Either use **Create** method or create a **new** instance of the GameObject class.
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