<sub>**class** | namespace **CosmosEngine.Collections** </sub>  

An unsorted collection, which allows for easy random access to elements stored. It is not possible to access individual elements within the list nor to remove
```c#
public class RandomAssortment<T>
```
## Constructors
|Parameter|Description|
|:---|:---|
|RandomAssortment\<T>()|Creates a new empty RandomAssortment.|
|RandomAssortment\<T>([IEnumerable<T>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-7.0))|Create a new RandomAssortment with elements copied from an existing collection.|

## Properties
|Access|Type|Name|Description|
|:---|:---|:---|:---|
|get|int|Count|The amount of useable items in the collection.|
|get|int|Span|The total amount of items in the collection.|
|get, set|bool|NonSequential| Wether the item returned when using Peek is allowed to be the same as the previous.|

## Methods
|Type|Method|Parameters|Description|
|:---|:---|:---|:---|
|void|Add|T|Adds an item to the collection.|
|void|Add|[IEnumerable<T>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-7.0)|Adds collection of items to the collection.|
|void|Fill|[Func<T>](https://learn.microsoft.com/en-us/dotnet/api/system.func-1?view=net-7.0)|Allows the use of a [Func<T>](https://learn.microsoft.com/en-us/dotnet/api/system.func-1?view=net-7.0) to add new items to the collection.|
|T|Peek||Returns a random item from the collection.|
|T[]|PeekRange|int, bool|Returns a collection of random items from the collection.|
|T|Get||Returns a random item from the collection. An item returned by Get will be marked as **used** and will not be returned again.|
|T[]|GetRange|int|Returns a collection of random items from the collection. Item returned by Get will be marked as **used** and will not be returned again.|
|void|Remove|T|Removes the first occurrence of a specific object from the collection.|
|void|RemoveAll|[Predicate\<T>](https://learn.microsoft.com/en-us/dotnet/api/system.predicate-1?view=net-7.0)|Removes all the items, that match the conditions defined by the specified predicate, from the collection.|
|void|Reset||Resets the collection, allowing all items to be returned again when using the Get method.|
|void|Clear||Removes all elements from the collection.|