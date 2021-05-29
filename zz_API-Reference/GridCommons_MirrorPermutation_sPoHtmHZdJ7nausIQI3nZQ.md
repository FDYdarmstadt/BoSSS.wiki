#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.MirrorPermutation(CellType, int[], int[]) Method
For some reference element, this computes the permutation of nodes under a mirror operation.  
The purpose of this operation is to fix cells with negative Jacobian determinant by mirroring them,  
since the mirror operation flips the sign of the Jacobian determinant.  
The reference element must be centered around the origin, so that the mirror operation maps it onto itself.  
```csharp
private void MirrorPermutation(BoSSS.Foundation.Grid.RefElements.CellType ct, out int[] NodesPerm, out int[] VertxPerm);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_MirrorPermutation(BoSSS_Foundation_Grid_RefElements_CellType_int___int__)_ct'></a>
`ct` [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_MirrorPermutation(BoSSS_Foundation_Grid_RefElements_CellType_int___int__)_NodesPerm'></a>
`NodesPerm` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Permutation of interpolation nodes, see [GetInterpolationNodes(CellType)](RefElement_GetInterpolationNodes_9m4Rn_9_0NqWOyMAn0VxzA.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes(BoSSS.Foundation.Grid.RefElements.CellType)').
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_MirrorPermutation(BoSSS_Foundation_Grid_RefElements_CellType_int___int__)_VertxPerm'></a>
`VertxPerm` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Permutation of reference element vertices, see [Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices').
  
