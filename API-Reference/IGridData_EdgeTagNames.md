#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')
## IGridData.EdgeTagNames Property
This is a mapping from each used <em>EdgeTag</em>, (see [EdgeTags](IGeometricalEdgeData_EdgeTags.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.EdgeTags')) to a string that  
provides a name and additional information about the EdgeTag. The  
intention for this member is to provide both, a name (e.g.  
'Left wall') for different regions of the boundary as well as  
boundary condition type info (e.g. 'inlet' or 'wall' or 'outflow' ...).  
```csharp
System.Collections.Generic.IDictionary<byte,string> EdgeTagNames { get; }
```
#### Property Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
