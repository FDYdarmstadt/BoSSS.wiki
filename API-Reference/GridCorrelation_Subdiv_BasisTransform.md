#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.Subdiv_BasisTransform Field
Cache for [GetSubdivBasisTransform(int, int, int)](GridCorrelation_GetSubdivBasisTransform_NsEPgMwfADp_kJGH7XdJYg.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetSubdivBasisTransform(int, int, int)').  
- 1st index: reference element  
- 2nd index: subdivision node  
- Item 1: basis transformation matrix, [GetBasisTrafo(int)](RefElement_SubdivisionTreeNode_GetBasisTrafo_MvqwADQUPZZg6iLlBne26g.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetBasisTrafo(int)')  
- Item 2: Jacobian determinate, [Trafo2Root](RefElement_SubdivisionTreeNode_Trafo2Root.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.Trafo2Root')
```csharp
private Tuple<MultidimensionalArray,double>[][] Subdiv_BasisTransform;
```
#### Field Value
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
