#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetSubdivision() Method
Provides transformations for a subdivision of this simplex.  
```csharp
public abstract BoSSS.Platform.LinAlg.AffineTrafo[] GetSubdivision();
```
#### Returns
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An list of transformations, which map the vertices of this simplex  
([Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices')) to the vertices of the sub-simplexes.  
### Remarks
By a subdivision (of an simplex), we mean a complete, disjoint  
partitioning into a number of <i>n</i> simplexes of similar shape.  
<br />  
Note for implementers: The return value of this method should be  
equal every time;  
