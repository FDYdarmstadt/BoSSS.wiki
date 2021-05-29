#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.Edge2CellTrafos_SqrtGramian Property
Square-root of the Gramian determinat for each transformation in [Edge2CellTrafos](IGeometricalEdgeData_Edge2CellTrafos.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Edge2CellTrafos'), i.e.  
if \f$ \myMatrix{M} \f$   
is the matrix of the transformation, this number is   
\f$ \sqrt{ \operatorname{det} ( \myMatrix{M}^T \cdot \myMatrix{M} ) } \f$.  
```csharp
ilPSP.MultidimensionalArray Edge2CellTrafos_SqrtGramian { get; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
