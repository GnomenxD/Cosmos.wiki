# GameObject
GameObjects are the fundamental behind any existing object in Cosmos.


### Constructors
GameObject()  
GameObject(string name)  
GameObject(string name, params Type[] components)  

| | | |
|---|---|---|
|GameObject()| | |
|GameObject(string name)| | |
|GameObject(string name, params Type[] components)| | |

# Methods


# Examples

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