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
|Type|Method|Description|
|:---|:---|:---|
|float|Abs(float value)|Returns the absolute value of a floating-point number.|
|int|Abs(int value)|Returns the absolute value of an integer number.|
|float|Acos(float f)|Returns the angle whose cosine is the specified number.|
|float|Asin(float f)|Returns the angle whose sine is the specified number.|
|float|Atan2(float y, float x)|Returns the angle whose tangent is the quotient of two specified numbers.|
|float|Cos(float f)|Returns the cosine of the specified angle.|
|float|Exp(float f)|Returns e raised to the specified power.|
|float|Log(float f)|Returns the natural logarithm of a specified number.|
|float|Log10(float f)|Returns the base 10 logarithm of a specificed number.|
|float|Pow(float f, float p)|Returns a specified number raised to the specified power.|
|float|Sign(float f)|Returns an integer that indicates the sign of a floating-point number.|
|float|Sin(float f)|Returns the sine of the specified angle.|
|float|Sqrt(float f)|Returns the square root of a specified number.|
|float|Sum(float[] value)|Returns the total sum of a collection of numbers.|
|float|Tan(float f)|Returns the tangent of the specified angle.|
|float|Truncate(float f)|Calculates the integral part of a specified floating-point number.

## Min / Max

## Round

## Clamp

## Lerp

## Cosmos
