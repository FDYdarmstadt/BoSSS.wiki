#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag')
## CellFaceTag.ConformalNeighborship Field
True, if the face vertices match 1-to-1 with the face vertices of  
some other cell. This information is optional, i.e. if this flag is  
set to false, the code will test if the connection to the neighbor  
is conformal. However, this causes some performance overhead and  
the result depends on certain tolerance thresholds.   
```csharp
public bool ConformalNeighborship;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
