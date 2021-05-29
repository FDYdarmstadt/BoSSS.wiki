#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.ComputeForeignElementMapping(CellType, MultidimensionalArray) Method
provides a permutation between BoSSS element numbering convention  
and other tools  
```csharp
public int[] ComputeForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType type, ilPSP.MultidimensionalArray ForeignNodes);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_ComputeForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_ilPSP_MultidimensionalArray)_type'></a>
`type` [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType')  
The BoSSS type of the cell  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_ComputeForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_ilPSP_MultidimensionalArray)_ForeignNodes'></a>
`ForeignNodes` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Interpolation nodes, in any user defined sequence; however, the  
nodes must be the same as the ones that BoSSS is using;  
Use an Affine transformation, if necessary (see  
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')).  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
the mapping from BoSSS to Foreign elements; <br />  
index <em>i</em>: BoSSS node index; <br />  
content <em>c</em>[<em>i</em>]: node index in the 'foreign'  
specification;<br />  
If the return value is null, the specific element, determined by  
the [type](RefElement_ComputeForeignElementMapping_zm3CFx42DZ1y3+n7CXEIwA.md#BoSSS_Foundation_Grid_RefElements_RefElement_ComputeForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_ilPSP_MultidimensionalArray)_type 'BoSSS.Foundation.Grid.RefElements.RefElement.ComputeForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, ilPSP.MultidimensionalArray).type'), is not supported in the foreign  
specification;  
