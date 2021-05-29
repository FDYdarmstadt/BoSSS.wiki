#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag')
## CellFaceTag.EdgeTag Property
Tags (i.e. numbers) which define information for edge (connection  
between cells);  
```csharp
public byte EdgeTag { get; set; }
```
#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')
### Remarks
In BoSSS, different regions of the computational boundary (e.g.  
inlet, wall, moving wall,...) are identified by numbers (edge tags)  
which are assigned to the grid edges on the boundary. These numbers  
are small, in the region of 1 (including) to  
[FIRST_PERIODIC_BC_TAG](GridCommons_FIRST_PERIODIC_BC_TAG.md 'BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG');  
in total, there are three different ranges of edge tags:  
<list type="bullet">
  <item>
                 _Internal edges_:
                 A value 0 indicates an internal edge (this information is
                 redundant, however);
               </item>
  <item>
                 _Boundaries_:
                 Values between 1 (including) and
                 <see cref="F:BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG" /> (excluding)
                 are reserved for user defined boundary conditions (by using
                 border-edge-flux functions);
               </item>
  <item>
                 _Periodic boundaries_:
                 Values between <see cref="F:BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG" />
                 (including) and 255 (including) are reserved for periodic
                 boundary conditions (which are, in contrast to user defined
                 boundary conditions, implemented on a lower level by
                 <see cref="M:BoSSS.Foundation.Grid.Classic.GridCommons.GetCellNeighbourship(System.Boolean)" /> and the
                 <see cref="P:BoSSS.Foundation.Grid.Classic.GridCommons.PeriodicTrafo" />-transformations. So,
                 e.g. a tag of
                 <see cref="F:BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG" /> + 3 indicates
                 a periodic boundary condition with transformation
                 <see cref="P:BoSSS.Foundation.Grid.Classic.GridCommons.PeriodicTrafo" />[3].
                </item>
</list>  
This entry may be null if the cell has only internal edges, i.e.  
all edge tags are 0.  
