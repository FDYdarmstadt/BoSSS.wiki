#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.GetGlobalId2CellIndexMap() Method
Returns a dictionary that maps GlobalId's (on the current MPI  
processor) to local cell indices.  
```csharp
public System.Collections.Generic.IDictionary<long,int> GetGlobalId2CellIndexMap();
```
#### Returns
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')  
a mapping from the GlobalID's to local cell indices;<br />  
Keys of the dictionary: GlobalId of a locally stored cell (also  
external cell);<br />  
Values of the dictionary: local cell indices;<br />  
Contains only internal cells.  
