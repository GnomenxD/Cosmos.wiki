<sub>**static class** | namespace **CosmosEngine**</sub>  
Provides constants and static methods for trigonometric, logarithmic, common mathematical functions, linear interpolation, clamping and other useful functionality to use within the Cosmos framework.

It's a static class, using a lot of the functionality found in [System.MathF](https://learn.microsoft.com/en-us/dotnet/api/system.mathf?view=net-7.0), but with some additional methods. It was created to contain functionality in one namespace instead of constantly referencing multiple namespaces where the same could be used.

```c#
public static class Mathf
```

## Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get|float|E|Represents the natural logarithmic base.|
|get|float|PI|Represents the ratio of the circumference of a circle to is diameter.|
|get|float|Infinity|Represents the largest possible value of float.|
|get|float|Deg2Rad|Degrees-to-radians conversion contant.|
|get|float|Rad2Deg|Radians-to-degrees conversion contant.|
|get|float|kEpsilon|An arbitrary small number, used when comparing floating point to work with inaccuracies.|
|get|[NumberFormatInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberformatinfo?view=net-7.0)|NumberFormat|The [NumberFormatInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberformatinfo?view=net-7.0) which is commonly used in the Cosmos Framework.|

## MathF
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Abs|float|Returns the absolute value of a floating-point number.|
|int|Abs|int|Returns the absolute value of an integer number.|
|float|Acos|float|Returns the angle whose cosine is the number.|
|float|Asin|float|Returns the angle whose sine is the number.|
|float|Atan2|float, float|Returns the angle whose tangent is the quotient of two numbers.|
|float|Cos|float|Returns the cosine of the angle.|
|float|Exp|float|Returns e raised to the power.|
|float|Log|float|Returns the natural logarithm of a number.|
|float|Log10|float|Returns the base 10 logarithm of a number.|
|float|Pow|float, float|Returns a number raised to the specified power.|
|float|Sign|float|Returns an integer that indicates the sign of a number.|
|float|Sin|float|Returns the sine of the specified angle.|
|float|Sqrt|float|Returns the square root of a number.|
|float|Sum|float[]|Returns the total sum of a collection of numbers.|
|float|Tan|float|Returns the tangent of the angle.|
|float|Truncate|float|Calculates the integral part of a number.

## Min / Max
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Max|float, float|Returns the largest value of a or b.|
|float|Max|float[]|Returns the largest of two or more values.|
|int|Max|int, int|Returns the largest value of a or b.|
|int|Max|int[]|Returns the largest of two or more values.|
|float|Min|float, float|Returns the smallest value of a or b.|
|float|Min|float[]|Returns the smallest of two or more values.|
|int|Min|int, int|Returns the smallest value of a or b.|
|int|Min|int[]|Returns the smallest of two or more values.|

```c#
public class MathExample : GameBehaviour
{
	protected override void Start()
	{
		float[] values = new float[] { 10, 6, 2, 8, 13, 5 };
		Debug.Log($"Min: {Mathf.Min(values)}"); //Will output 2.
		Debug.Log($"Max: {Mathf.Max(values)}"); //Will output 13.
	}
}
```

## Round
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Ceil|float|Returns the smallest integral value less than or equal to the number.|
|float|Floor|float|Returns the largest integral value less than or equal to the number.|
|int|CeilToInt|float|Returns the smallest integral value less than or equal to the number, as an interger.|
|int|FloorToInt|float|Returns the largest integral value less than or equal to the number, as an interger.|
|float|Round|float|Rounds value to the nearest integral value, and rounds midpoint values to the nearest even number.|
|float|Round|float, int|Rounds value to a specified number of fractional digits, and rounds midpoint values to the nearest even number.
|float|Round|float, MidpointRounding||
|float|Round|float, int, MidpointRounding||
|int|RoundToInt|float||

## Clamp
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|[ClampBetween](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clampbetweenfloat-value-float-min-float-max)|float, float, float|Clamps the value between min and max.|
|int|[ClampBetween](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clampbetweenfloat-value-float-min-float-max)|int, int, int|Clamps the value between min and max.|
|float|[Clamp](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clampfloat-value-float-min-float-max)|float, float, float|Clamps value between min and max, returned value is scaled from 0 to 1.|
|float|[Clamp](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clampfloat-value-float-min-float-max-float-low-float-high)|float, float, float, float, float|Clamps value between min and max, returned value is scaled from low to high.|
|float|[Clamp01](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clamp01float-value)|float|Clamps value between 0 and 1.|
|int|[Clamp01](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clamp01float-value)|int|Clamps value to 0 or 1.|
|float|[Clamp01](https://github.com/GnomenxD/Cosmos/wiki/Mathf#clamp01float-value-float-min-float-max)|flaot, float, float|Clamps value between min and max, returns the value on a scale from 0 to 1.|

## Interpolation
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Lerp|float, float, float|Linearly interpolates between min and max by t, while clamping the interpolant between 0 and 1.|
|float|LerpUnclamped|float, float, float|Linearly interpolates between min and max by t, without clamping the interpolant.|
|float|LerpAngle|float, float, float|Linearly interpolates between  min and max by t, but interpolate correctly when they wrap around 360 degrees.|
|float|InverseLerp|float, float, float|Calculates the InverseLerp parameter between of two values.|
|float|MoveTowards|float, float, float|Moves value towards the target by a certain amount.|
|bool|MoveTowards|ref float, float, float|Moves value towards the target by a certain amount, returns true or false depending if value has reached the target.|
|float|MoveTowardsAngle|float, float, float|Moves current towards target by delta, but interpolate correctly when they wrap around 360 degrees.|
|float|SmoothStep|float, float, float|Interpolates between two values by t with smoothing at the limits.|

## Methods
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Bias|float, float||
|float|DeltaAngle|float, float|Calculates the shortest difference between two given angles.|
|float|Repeat|float, float|Loops the value so that is is never larget than length and never smaller than 0.|

# Code Examples
*****
### ClampBetween(float value, float min, float max)
Also works for interger numbers.
```c#
using CosmosEngine;

public class ClampExample : GameBehaviour
{
	protected override void Start()
	{
		float v1 = Mathf.ClampBetween(10, 5, 15);   //Output: 10
		float v2 = Mathf.ClampBetween(2, 5, 15);    //Output: 5
		float v3 = Mathf.ClampBetween(20, 5, 15);   //Output: 15
	}
```
### Clamp(float value, float min, float max)
```c#
using CosmosEngine;

public class ClampExample : GameBehaviour
{
	protected override void Start()
	{
		//Clamp can return below 0 and above 1. Use Clamp01 to only return value between 0 and 1.
		float v1 = Mathf.Clamp(15, 10, 20);	//Output: 0.5
		float v2 = Mathf.Clamp(10, 10, 20);	//Output: 0.0
		float v3 = Mathf.Clamp(20, 10, 20);	//Output: 1.0
	}
}
```
### Clamp(float value, float min, float max, float low, float high)
```c#
using CosmosEngine;

public class ClampExample : GameBehaviour
{
	protected override void Start()
	{
		float v1 = Mathf.Clamp(15, 10, 20, 50, 100);	//Output: 75
		float v2 = Mathf.Clamp(10, 10, 20, 50, 100);	//Output: 50
		float v3 = Mathf.Clamp(20, 10, 20, 50, 100);	//Output: 100
	}
}
```
### Clamp01(float value)
Clamp01 also works for interger numbers, will clamp the value to either 0 or 1.
```c#
using CosmosEngine;

public class ClampExample : GameBehaviour
{
	protected override void Start()
	{
		float v1 = Mathf.Clamp01(0.5f);		//Output: 0.5
		float v2 = Mathf.Clamp01(-0.5f);	//Output: 0.0
		float v3 = Mathf.Clamp01(1.5f);		//Output: 1.0
	}
```
### Clamp01(float value, float min, float max)
```c#
using CosmosEngine;

public class ClampExample : GameBehaviour
{
	protected override void Start()
	{
		float v1 = Mathf.Clamp01(10, 5, 15);	//Output: 0.5
		float v2 = Mathf.Clamp01(2, 5, 15);	//Output: 0.0
		float v3 = Mathf.Clamp01(15, 5, 15);    //Output: 1.0
	}
```
*****