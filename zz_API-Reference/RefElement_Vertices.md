#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.Vertices Property
The vertices of the element in local coordinates;<br />  
Geometrically, the element is defined to be the convex hull of  
these points;  
```csharp
public BoSSS.Foundation.NodeSet Vertices { get; }
```
#### Property Value
[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')
### Remarks
Indices are defined as follows:  
<list type="bullet">
  <item>
                1st index: Vertex index
              </item>
  <item>
                2nd index: spatial dimension, 0 for 1D and 0,1 for 2D and 0,1,2
                for 3D
              </item>
</list>  
The average (center of gravity) of these points must be 0. The  
number of vertices must be at least <i>D</i>+1, where <i>D</i>  
denotes the spatial dimension. Furthermore, if the vertices are  
denoted as <i>p</i>[0], <i>p</i>[1], ... <i>p</i>[<i>D</i>],  
the vectors  
(<i>p</i>[1] - <i>p</i>[0], ... , <i>p</i>[<i>D</i>] - <i>p</i>[0])  
must form a basis of the <i>D</i>-dimensional space.  
