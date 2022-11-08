<sub>namespace: CosmosEngine.CoreModule | Inherits from: [Resource](), [IObject]()</sub>

Base Class in Cosmos framework

# Code

## Properties
|Type|Name|Description|
|:---|:---|:---|
|[string](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=net-7.0)|Name|The name of this object.|
|[bool]()|Enabled|The enabled state of this object. A disabled object will suppress most functionality. Methods OnEnable and OnDisable are invoked when the object goes from one state to another.|
|[bool](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) <sup>readonly</sup>|ActiveSelf|The local enabled state of the object. Used by components and game objects.|
|[bool](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) <sup>readonly</sup>|Expired|Returns the state of an Object, if the object has expired it means it's no longer part of the game loop and all references should be nullified when possible, to allow for Garbage Collection.|
|[bool](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)|DestroyOnLoad|If the object should be desroyed when clearing all objects i.e. between scene loads. This is defaulted to true.|

## Methods
|Type|Name|Description|
|:---|:---|:---|
|[void](https://learn.microsoft.com/en-us/dotnet/api/system.void?view=net-6.0)|Awake()|Awake is invoked when the script instance is being loaded even if the object is disabled.|
|[void](https://learn.microsoft.com/en-us/dotnet/api/system.void?view=net-6.0)|OnInstantiated()|Invoked right before the object is instantiated, this will be invoked before any other methods is invoked. The use of transform and other game behaviour methods may be limited.|
|[void](https://learn.microsoft.com/en-us/dotnet/api/system.void?view=net-6.0)|OnEnable()|This method is invoked when the object becomes enabled and active.|
|[void](https://learn.microsoft.com/en-us/dotnet/api/system.void?view=net-6.0)|OnDisable()|This method is invoked when the behaviour becomes disabled.|
|[void](https://learn.microsoft.com/en-us/dotnet/api/system.void?view=net-6.0)|OnDestroyed()|Destroying an Object will disable it before it is destroyed. If the Object is enabled, OnDisable will be invoked before OnDestroy.|
|[bool](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)|Invoke(string methodName)|Invokes the method on this object.|

## Static Methods