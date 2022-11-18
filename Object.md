<sub>**abstract class** | Inherits: [**Resource**](https://github.com/GnomenxD/Cosmos/wiki/Resource) | namespace **CosmosFramework.CoreModule** </sub>  
<sub>Implements: [IObject]()</sub>

Base class for all objects to derived from. Gives access to a lot of functionality that is automatically invoked through Cosmos Framework.
```c#
public abstract class Object : Resource, IObject
```
## Properties
|Access|Type|Property|Description|
|:---|:---|:---|:---|
|get, set|bool|ActiveSelf|
|get, set|bool|DestroyOnLoad|
|get, set|bool|Enabled|
|get|bool|Expired|
|get, set|bool|Name|

## Methods
|Type|Name|Parameters|Description|
|:---|:---|:---|:---|
|void|Awake|
|void|OnInstantiated|
|void|OnEnable|
|void|OnDisable|
|void|OnDestroyed|
|bool|Invoke|string|
|bool|Invoke|string, object[]|
|void|DestroyImmediate|
|string|ToString|

## Static Methods
|Type|Name|Parameters|Description|
|:---|:---|:---|:---|
|void|Destroy|[Object](https://github.com/GnomenxD/Cosmos/wiki/Object)|Removes an object, component or asset from the game loop.|
|void|Destroy|[Object](https://github.com/GnomenxD/Cosmos/wiki/Object), float|Removes an object, component or asset from the game loop, after an initial delay.|
|void|DontDestroyOnLoad|[Object](https://github.com/GnomenxD/Cosmos/wiki/Object)|Marks the *object* not to destroy when clearing all objects.|
|T : Object|Instantiate|[GameObject](https://github.com/GnomenxD/Cosmos/wiki/GameObject)|Creates a copy of the given object.|
|T : Object|Instantiate|[GameObject](https://github.com/GnomenxD/Cosmos/wiki/GameObject), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Creates a copy of the given object and places it on a certain position.|
|T : Object|Instantiate|[GameObject](https://github.com/GnomenxD/Cosmos/wiki/GameObject), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), float|Creates a copy of the given object and places it on a certain position with a rotation.|
|T : Object|FindObjectOfType||Returns the first loaded, active and enabled object of a type.|
|T : Object|FindObjectOfType|bool|Returns the first loaded object of a type, can include inactive objects.|
|T[] : Object|FindObjectsOfType||Returns a collection of all loaded, active and enabled objects of a type.|
|T[]:SpriteBatching|||
|T[] : Object|FindObjectsOfType|bool|Returns a collection of all loaded objects of a type, can include inactive objects.|
|[Object](https://github.com/GnomenxD/Cosmos/wiki/Object)[]|FindObjectsOfAll||Returns a collection of all loaded, active and enbaled objects.|
|[Object](https://github.com/GnomenxD/Cosmos/wiki/Object)[]|FindObjectsOfAll|bool|Returns a collection of all loaded objects, can include inactive objects.|