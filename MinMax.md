# MinMaxFloat

## Constructor
|Constructor|Description|
|:---|:---|
|MinMaxFloat(float min, float max)|

## Properties
|Access|Type|Property|Description|
|:---|:---|:---|:---|
|get, set|float|Min|Minimum value.|
|get, set|float|Max|Maximum value.|

## Methods
|Type|Name|Parameters|Description|
|:---|:---|:---|:---|
|float|Clamp|float|Clamps a value between min and max.|
|bool|IsInRange|float|Returns true if a value is between min and max.|
|float|Lerp|float|Linearly interpolates between min and max by a value, clamping the interpolant between 0 and 1.|
|float|LerpUnclampled|float|Linearly interpolates between min and max by a value, without clamping the interpolant.|
|int|RandomInRange||Returns a random float between the min and max value.|

# MinMaxInt

## Constructor
|Parameter|Description|
|:---|:---|
|MinMaxInt(int min, int max)|

## Properties
|Access|Type|Property|Description|
|:---|:---|:---|:---|
|get, set|int|Min|Minimum value.|
|get, set|int|Max|Maximum value.|

## Methods
|Type|Name|Parameters|Description|
|:---|:---|:---|:---|
|int|Clamp|int|Clamps a value between min and max.|
|void|For|Action, bool|Iterates from the min value to max value, performing the action each iteration.|
|bool|IsInRange|int|Returns true if a value is between min and max.|
|float|Lerp|float|Linearly interpolates between min and max by a value, clamping the interpolant between 0 and 1.|
|float|LerpUnclampled|float|Linearly interpolates between min and max by a value, without clamping the interpolant.|
|int|RandomInRange||Returns a random int between the min and max value.|

## Code Examples
```c#
using CosmosEngine

public class MinMaxExample
{
	private void Iteration()
	{
		MinMaxInt minMax = new MinMaxInt(5, 10);
		minMax.For((int i) => Debug.Log($"Value: {i}"));
	}
}
```
This will result to an output:
```
Value: 5
Value: 6
Value: 7
Value: 8
Value: 9
```
