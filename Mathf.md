<sub> namespace: CosmosEngine </sub>  
Provides constants and static methods for trigonometric, logarithmic, common mathematical functions, linear interpolation, clamping and other useful functionality to use within the Cosmos framework.

It's an extension build on top of the [System.Math](https://learn.microsoft.com/en-us/dotnet/api/system.math?view=net-7.0) library. So many of the same functions are present in both classe, [Mathf]() is just build on using floating-point number.

## Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get|float|E|Represents the natural logarithmic base.|
|get|float|PI|Represents the ratio of the circumference of a circle to is diameter.|
|get|float|Infinity|Represents the largest possible value of float.|
|get|float|Deg2Rad|Degrees-to-radians conversion contant.|
|get|float|Rad2Deg|Radians-to-degrees conversion contant.|
|get|float|kEpsilon||
|get|NumberFormatInfo|NumberFormat||

## Math
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Abs|float value|Returns the absolute value of a floating-point number.|
|int|Abs|int value|Returns the absolute value of an integer number.|
|float|Acos|float f|Returns the angle whose cosine is the number.|
|float|Asin|float f|Returns the angle whose sine is the number.|
|float|Atan2|float y, float x|Returns the angle whose tangent is the quotient of two numbers.|
|float|Cos|float f|Returns the cosine of the angle.|
|float|Exp|float f|Returns e raised to the power.|
|float|Log|float f|Returns the natural logarithm of a number.|
|float|Log10|float f|Returns the base 10 logarithm of a number.|
|float|Pow|float f, float p|Returns a number raised to the specified power.|
|float|Sign|float f|Returns an integer that indicates the sign of a number.|
|float|Sin|float f|Returns the sine of the specified angle.|
|float|Sqrt|float f|Returns the square root of a number.|
|float|Sum|float[] value|Returns the total sum of a collection of numbers.|
|float|Tan|float f|Returns the tangent of the angle.|
|float|Truncate|float f|Calculates the integral part of a number.

## Min / Max
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Max|float a, float b|Returns the largest value of a or b.|
|float|Max|float[] values|Returns the largest of two or more values.|
|int|Max|int a, int b|Returns the largest value of a or b.|
|int|Max|int[] values|Returns the largest of two or more values.|
|float|Min|float a, float b|Returns the smallest value of a or b.|
|float|Min|float[] values|Returns the smallest of two or more values.|
|int|Min|int a, int b|Returns the smallest value of a or b.|
|int|Min|int[] values|Returns the smallest of two or more values.|

```c#
internal class MathExample : GameBehaviour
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
|Type|Method|Description|
|:---|:---|:---|
|float|Ceil(float f)|Returns the smallest integral value less than or equal to the number.|
|float|Floor(float f)|Returns the largest integral value less than or equal to the number.|
|int|CeilToInt(float f)|Returns the smallest integral value less than or equal to the number, as an interger.|
|int|FloorToInt(float f)|Returns the largest integral value less than or equal to the number, as an interger.|
|float|Round(float f)|Rounds value to the nearest integral value, and rounds midpoint values to the nearest even number.|
|float|Round(float f, int digits)|Rounds value to a specified number of fractional digits, and rounds midpoint values to the nearest even number.
|float|Round(float f, MidpointRounding mode)||
|float|Round(float f, int digits, MidpointRounding mode)||
|int|RoundToInt(float f)||

## Clamp
|Type|Method|Description|
|:---|:---|:---|
|float|ClampBetween(float value, float min, float max)|Clamps the value between min and max.|
|int|ClampBetween(int value, int min, int max)|Clamps the value between min and max.|
|float|Clamp(float value, float min, float max)|Clamps  value between min and max, returned value is scaled from 0 to 1. Returned value can be above 1 and below 0.|
|float|Clamp(float value, float min, float max, float low, float high)|Clamps value between min and max, returned value is scaled from low to high.|
|float|Clamp01(float value)|Clamps value between 0 and 1.|
|int|Clamp01(int value|Clamps value to 0 or 1.|
|float|Clamp01(flaot value, float min, float max)|Clamps value between min and max, returns the value on a scale from 0 to 1.|

## Lerp
|Type|Method|Description|
|:---|:---|:---|
|float|Lerp(float min, float max, float t)|Linearly interpolates between min and max by t, while clamping the interpolant between 0 and 1.|
|float|LerpUnclamped(float min, float max, float t)|Linearly interpolates between min and max by t, without clamping the interpolant.|
|float|LerpAngle(float min, float max, float t)|Linearly interpolates between  min and max by t, but interpolate correctly when they wrap around 360 degrees.|
|float|InverseLerp(float a, float b, float value)|Calculates the InverseLerp parameter between of two values.|
|float|MoveTowards(float current, float target, flaot delta)|Moves current towards target by delta.|
|bool|MoveTowards(float current, float taget, float delta)||
|float|MoveTowardsAngle(float current, float target, float delta)|Moves current towards target by delta, but interpolate correctly when they wrap around 360 degrees.|
|float|SmoothStep(float from, float to, float t)|Interpolates between from and to by t with smoothing at the limits.|

## Other Methods
|Type|Method|Description|
|:---|:---|:---|
|float|Bias(float x, float bias)||
|float|DeltaAngle(float current, float target)|Calculates the shortest difference between two given angles.|
|float|Repeat(float t, float length)|Loops the value so that is is never larget than length and never smaller than 0.|
