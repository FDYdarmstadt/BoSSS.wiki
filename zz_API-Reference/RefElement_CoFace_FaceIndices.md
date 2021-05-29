#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.CoFace_FaceIndices Property
For each co-face, the indices of the faces whose geometric intersection forms the <em>iCoFace</em>-th co-face.<br />  
1st index: co-face index <em>iCoFace</em><br />  
2nd index: in {0,1}, corresponds to first and second face.  
```csharp
public int[,] CoFace_FaceIndices { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
Note that each co-face can be described as the geometric intersection of 2 faces.  
