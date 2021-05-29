#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.GetSubdivBasisTransform(int, int, int) Method
Transformation matrices, for cell subdivision, as computed by [GetBasisTrafo(int)](RefElement_SubdivisionTreeNode_GetBasisTrafo_MvqwADQUPZZg6iLlBne26g.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetBasisTrafo(int)'),  
are cached by this method.  
```csharp
public System.Tuple<ilPSP.MultidimensionalArray,double> GetSubdivBasisTransform(int iKref, int iSubdiv, int p);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCorrelation_GetSubdivBasisTransform(int_int_int)_iKref'></a>
`iKref` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Reference element index, correlates with 1st index of [KrefS_SubdivLeaves](GridCorrelation_KrefS_SubdivLeaves.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.KrefS_SubdivLeaves').
  
<a name='BoSSS_Foundation_Grid_Classic_GridCorrelation_GetSubdivBasisTransform(int_int_int)_iSubdiv'></a>
`iSubdiv` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Subdivision leaf index, correlates with 2nd index of [KrefS_SubdivLeaves](GridCorrelation_KrefS_SubdivLeaves.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.KrefS_SubdivLeaves').
  
<a name='BoSSS_Foundation_Grid_Classic_GridCorrelation_GetSubdivBasisTransform(int_int_int)_p'></a>
`p` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Requested polynomial degree.
  
#### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
