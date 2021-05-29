#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.Edge2CellTrafos_SqrtGramian Property
Square-root of the Gramian determinat for each transformation in [Edge2CellTrafos](GridData_EdgeData_Edge2CellTrafos.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.Edge2CellTrafos'), i.e.  
if \f$ \myMatrix{M} \f$   
is the matrix of the transformation, this number is   
\f$ \sqrt{ \operatorname{det} ( \myMatrix{M}^T \cdot \myMatrix{M} ) } \f$.  
```csharp
public ilPSP.MultidimensionalArray Edge2CellTrafos_SqrtGramian { get; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')

Implements [Edge2CellTrafos_SqrtGramian](IGeometricalEdgeData_Edge2CellTrafos_SqrtGramian.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Edge2CellTrafos_SqrtGramian')  
