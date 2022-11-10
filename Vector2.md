<sub>**struct** | namespace **CosmosEngine** </sub>  
<sub>Implements: [IEquatable\<Vector2>](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1?view=net-7.0)</sub>

The Vector2, is a data container with two floating-point values that represents a vector in from the world of mathematics.

CosmosEngine.Vector2 is build around a world space coordinate instead of using pixel space like MonoGame.Vector2. World space to pixel coordinates are ratioed `1:100`, a screen position of 200 pixels **X** and 100 pixel **Y** would be represented as `Vector2(2, 1)`.

```c#
public struct Vector2 : IEquatable<Vector2>
```

## Static Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Zero|Shorthand Vector2(0, 0).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Up|Shorthand Vector2(0, -1).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Down|Shorthand Vector2(0, 1).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Left|Shorthand Vector2(-1, 0).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Right|Shorthand Vector2(1, 0).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|One|Shorthand Vector2(1, 1).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|MinusOne|Shorthand Vector2(-1, -1).|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Half|Shorthand Vector2(0.5f, 0.5f).|

## Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get, set|float|X|X component of the vector.|
|get, set|float|Y|Y component of the vector.|
|get|float|Magnitude|Returns the length of this vector.|
|get|float|SqrMagnitude|Returns the squared length of this vector.|
|get|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Normalized|Returns this vector as a unit vector (magnitude of 1).|
|get|float|this[int]|Access the x or y component using [0] or [1] respectively.|

## Constructor
In the constructor section the **X** and **Y** of the [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) is referenced as coordinates. All other sections will reference it as the **X** and **Y** components.
|Parameter|Description|
|:---|:---|
|Vector2(float)|Creates a new vector where the x and y coordinates are the same.|
|Vector2(float, float)|Creates a new vector with a given x and y coordinates.|

## Methods
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|void|Normalize||Makes this vector into a unit vector (magnitude of 1).|
|void|Set|float, float|Sets the x and y components of the vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Round||Rounds the x and y components of the vector to nearest integer number.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Transform|Matrix|Creates a new [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) that contains a transformation of 2d-vector by the specified Matrix.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Transform|float|Creates a new [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) that is rotated by an angle.|
|bool|Equals|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns true two vectors are exactly equal to this vector. Due to floating point inaccuracies, this is inapproiate to use.|
|string|ToString||Returns the vector formatted as a string.|

## Static Methods
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|float|Distance|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns the distance between two vectors.]|
|float|DistanceSqrt|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns the squared distance between two vectors.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|MoveTowards|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), float|Moves the a vector towards another vector, ensures that the distance moved never exceeds a certain value.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Lerp|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), float|Linearly interpolates between two vectors by an interpolation value clamped from 0 to 1.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Lerp|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), float|Linearly interpolates between two vectors by an interpolation value.|
|float|Angle|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns the unsigned angle in degrees between two vectors|
|float|SignedAngle|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns the signed angle in degrees between two vectors|
|float|Dot|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns the Dot Product of two vectors.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Perpdendicular|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Return the vector perpendicular to the given vector. The result is always rotated 90-degrees in a counter-clockwise direction.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Min|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|description|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Max|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2), [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns a new vector that is made from the smallest components of two vectors.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Round|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns a new vector which components are rounded to nearest integer.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Abs|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns an absolute vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Invert|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns an inverted vector.|

## Operators
|Operation|Description|
|:---|:---|
|+[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns an absolute vector.|
|-[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns an inverted vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) + float|Adds a value to the x and y component of a vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) - float|Subtracts a value from the x and y component of a vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) * float|Multiplies the x and y component of a vector with a value.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) / float|Divides the x and y component of a vector with a value.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) + [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Adds the x and y component of one vector to x and y component of another vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) - [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Subtracts the x and y component of one vector from the x and y component of another vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) * [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Multiplies the x and y component of one vector with the x and y component of another vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) / [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Divides the x and y component of one vector with the x and y component of another vector.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) == [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns true if two vectors are approximately equal, to allow for floating point inaccuracies.|
|[Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2) != [Vector2](https://github.com/GnomenxD/Cosmos/wiki/Vector2)|Returns true if two vectors are not approximately equal, to allow for floating point inaccuracies.|

# Code Examples

*****
### MoveTowards
In this example we will move `currentPosition` towards the `targetPosition`, we want to accomplish this over a certain time. In an example like this, where the values are pretty easy, it's easy to calculate that with a `speed` of 2.5, this should be completed in 4 seconds.  
Gizmos are used to highlight the `currentPosition` with a green circle.
```c#
using CosmosEngine;

internal class MoveTowardsExmaple : GameBehaviour
{
	private Vector2 currentPosition = new Vector2(0, 0);
	private Vector2 targetPosition = new Vector2(10, 0);
	private float speed = 2.5f;

	protected override void Update()
	{
		currentPosition = Vector2.MoveTowards(currentPosition, targetPosition, speed * Time.DeltaTime);
	}

	protected override void OnDrawGizmos()
	{
		Gizmos.DrawCircle(currentPosition, 0.33f, Colour.Green);
	}
}
```
*****
### Lerp
In this example we will move the `currentPosition` between `startPosition` and `endPosition` with the help of user input. Using the horizontal input from the [InputManager]() (A and D or Left Arrow and Right Arrow), we can move the `interpolation` between 0 and 1.  
Gizmos are used to highlight the `currentPosition`, `startPosition` and `endPosition` with a small circles of different colours.
```c#
using CosmosEngine;

internal class Vector2Example : GameBehaviour
{
	private Vector2 currentPosition;
	private Vector2 startPosition = new Vector2(-5, 0);
	private Vector2 endPosition = new Vector2(5, 0);
	private float interpolation = 0.5f;

	protected override void Update()
	{
		interpolation += Mathf.Clamp01(InputManager.GetAxis("horizontal") * Time.DeltaTime);
		currentPosition = Vector2.Lerp(startPosition, endPosition, interpolation);
	}

	protected override void OnDrawGizmos()
	{
		Gizmos.DrawCircle(currentPosition, 0.33f, Colour.Green);
		Gizmos.DrawCircle(startPosition, 0.2f, Colour.Blue);
		Gizmos.DrawCircle(endPosition, 0.2f, Colour.Red);
	}
}
```
The same can be applied for the LerpUnclamped method, this will allow for interpolations outside the 0 to 1 range. Which can move the currentPosition further away than the start and end positions.
*****
### Angle

```c#
using CosmosEngine;

internal class Vector2Example : GameBehaviour
{
	private Vector2 direction;

	protected override void Update()
	{
		Vector2 mousePosition = Camera.Main.ScreenToWorld(InputManager.MousePosition);
		Transform.Rotate(InputManager.GetAxis("horizontal") * 90f * Time.DeltaTime);

		direction = (mousePosition - Transform.Position).Normalized;
		float angle = Vector2.SignedAngle(Transform.Up, direction);
		Debug.QuickLog($"Angle to mouse pointer: {angle:F0}");
	}

	protected override void OnDrawGizmos()
	{
		Gizmos.DrawRay(Transform.Position, direction, Colour.Blue);
		Gizmos.DrawRay(Transform.Position, Transform.Up, Colour.Red);
		Gizmos.DrawRay(Transform.Position, Vector2.Up, Colour.Green);
	}
}
```