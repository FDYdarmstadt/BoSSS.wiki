#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')
## Cell.CellFaceTags Field
Alternative method to describe cell neighborship, can be used  
instead of [NodeIndices](Element_NodeIndices.md 'BoSSS.Foundation.Grid.Classic.Element.NodeIndices').  
Mandatory  
to specify periodic boundary conditions and connection between  
cells with hanging nodes. Should be null, or of length 0 if not  
used.  
```csharp
public CellFaceTag[] CellFaceTags;
```
#### Field Value
[CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
