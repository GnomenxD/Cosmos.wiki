<sub>**static class** | namespace **CosmosEngine**</sub>  

A static Random class that can be used to retrive random values.

## Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get, set|int|Seed|Seed used to initialize the random number generator.|
|get|float|Value|Returns a random float within [0.0, 1.0] (range is inclusive)|
|get|int|Sign|Returns a random signed value, either 1 or -1.|

## Methods
|Type|Method|Description|
|:---|:---|:---|
|void|InitSeed()||
|void|InitSeed(int seed)||
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|InsideUnitCircle()|Returns a random point inside or on a circle with radius 1.0.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|OnUnitCircle()|Returns a random point on the edge of a circle with radius 1.0.|
|float|Range(float min, float max)|Returns a random floating-point number between [min, max] (range is inclusive).|
|int|Range(int min, int max)|Returns a random integer number between [min, max] (range is exclusive).
|bool|AbovePercentage(float percentage, bool inclusive)|Returns true if Random.Value is above the given percentage must be within [0.0, 1.0].|
|bool|BelowPercentage(float percentage, bool inclusive)|Returns true if Random.Value is below the given percentage must be within [0.0, 1.0].|