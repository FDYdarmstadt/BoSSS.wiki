#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[VertexData](GridData_VertexData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData')
## GridData.VertexData.Coordinates Property
all vertices/nodes of the gird;  
```csharp
public ilPSP.MultidimensionalArray Coordinates { get; set; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')

Implements [Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates')  
### Remarks
<list type="bullet">
  <item>1st index: vertex index</item>
  <item>2nd index: spatial dimension</item>
</list>  
            The vertices are sorted in a specific order:  
            <list type="bullet">
  <item>
                First, all pure local vertices, see
                <see cref="P:BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfPurelyLocal" /></item>
  <item>
                Second, all shared vertices owned by this MPI process,
                see <see cref="P:BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfRelayed" /></item>
  <item>
                Third, all shared vertices owned by other MPI processes,
                see <see cref="P:BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfBorrowed" /></item>
  <item>
                Fourth, all external vertices, see
                <see cref="P:BoSSS.Foundation.Grid.Classic.GridData.VertexData.NoOfExternal" /></item>
</list>
