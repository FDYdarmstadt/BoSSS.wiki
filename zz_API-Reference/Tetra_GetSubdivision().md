#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Tetra](Tetra.md 'BoSSS.Foundation.Grid.RefElements.Tetra')
## Tetra.GetSubdivision() Method
Evenly partitions this tetrahedron into eight sub-tetrahedrons of equal  
size.  
```csharp
public override BoSSS.Platform.LinAlg.AffineTrafo[] GetSubdivision();
```
#### Returns
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array with eight elements containing the linear transformations  
### Remarks
Code taken from [Triangle](Triangle.md 'BoSSS.Foundation.Grid.RefElements.Triangle') and adapted to 3D.  
