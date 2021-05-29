#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.SubdivisonVertices Property
returns the vertices for the first subdivision level;  
```csharp
public BoSSS.Foundation.NodeSet[] SubdivisonVertices { get; }
```
#### Property Value
[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
array indices: the 1st index corresponds with the return value of  
[GetSubdivision()](RefElement_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetSubdivision()');<br />  
2nd and 3rd index are defined like for [Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices')
