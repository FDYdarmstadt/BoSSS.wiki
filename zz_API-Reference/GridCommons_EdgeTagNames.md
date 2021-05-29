#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.EdgeTagNames Property
This is a mapping from each used <em>EdgeTag</em> to a string that  
provides a name and additional information about the EdgeTag. The  
intention for this member is to provide both, a name (e.g.  
'Left wall') for different regions of the boundary as well as  
boundary condition type info (e.g. 'inlet' or 'wall' or 'outflow' ...).  
```csharp
public System.Collections.Generic.IDictionary<byte,string> EdgeTagNames { get; }
```
#### Property Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')

Implements [EdgeTagNames](IGridInfo_EdgeTagNames.md 'BoSSS.Foundation.IO.IGridInfo.EdgeTagNames')  
### Remarks
The names have no impact on the application on this application  
layer (L2-layer of BoSSS). They may be used on a higher application  
layer; Usually, this member (as like mostly all other public  
variable of this class) should be initialized by grid generator  
programs (see [DefineEdgeTags](https://docs.microsoft.com/en-us/dotnet/api/DefineEdgeTags 'DefineEdgeTags')).  
