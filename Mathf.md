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
|float|Acos(float f)|Returns the angle whose cosine is the number.|
|float|Asin(float f)|Returns the angle whose sine is the number.|
|float|Atan2(float y, float x)|Returns the angle whose tangent is the quotient of two numbers.|
|float|Cos(float f)|Returns the cosine of the angle.|
|float|Exp(float f)|Returns e raised to the power.|
|float|Log(float f)|Returns the natural logarithm of a number.|
|float|Log10(float f)|Returns the base 10 logarithm of a number.|
|float|Pow(float f, float p)|Returns a number raised to the specified power.|
|float|Sign(float f)|Returns an integer that indicates the sign of a number.|
|float|Sin(float f)|Returns the sine of the specified angle.|
|float|Sqrt(float f)|Returns the square root of a number.|
|float|Sum(float[] value)|Returns the total sum of a collection of numbers.|
|float|Tan(float f)|Returns the tangent of the angle.|
|float|Truncate(float f)|Calculates the integral part of a number.

## Min / Max
|Type|Method|Description|
|:---|:---|:---|
|float|Max(float a, float b)|Returns the largest value of a or b.|
|float|Max(float[] values)|Returns the largest of two or more values.|
|int|Max(int a, int b)|Returns the largest value of a or b.|
|int|Max(int[] values)|Returns the largest of two or more values.|
|float|Min(float a, float b)|Returns the smallest value of a or b.|
|float|Min(float[] values)|Returns the smallest of two or more values.|
|int|Min(int a, int b)|Returns the smallest value of a or b.|
|int|Min(int[] values)|Returns the smallest of two or more values.|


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

## Lerp
|Type|Method|Description|
|:---|:---|:---|

## Cosmos
|Type|Method|Description|
|:---|:---|:---|
