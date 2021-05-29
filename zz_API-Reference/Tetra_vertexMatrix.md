#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Tetra](Tetra.md 'BoSSS.Foundation.Grid.RefElements.Tetra')
## Tetra.vertexMatrix Field
Matrix based on the vertices (see [Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices'))  
of this object. Required by [IsWithin(double[], double)](Tetra_IsWithin_SN5KXgnQQX814nRK89w3dA.md 'BoSSS.Foundation.Grid.RefElements.Tetra.IsWithin(double[], double)'). Its layout is:  
(x1, y1, z1, 1; x2, y2, z2, 1; x3, y3, z3, 1; x4, y4, z4, 1)  
```csharp
private MultidimensionalArray vertexMatrix;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
