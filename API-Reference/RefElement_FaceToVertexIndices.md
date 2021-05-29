#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.FaceToVertexIndices Property
For all faces, the vertex indices of the reference element that make up the face;<br /><list type="bullet">
  <item>
                    1st index: face index, in the range of 0 to <see cref="P:BoSSS.Foundation.Grid.RefElements.RefElement.NoOfFaces" />.
                </item>
  <item>
                    2nd index: face vertex index, in the range of 0 to <see cref="P:BoSSS.Foundation.Grid.RefElements.RefElement.FaceRefElement" />.
                </item>
</list>
```csharp
public int[,] FaceToVertexIndices { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
