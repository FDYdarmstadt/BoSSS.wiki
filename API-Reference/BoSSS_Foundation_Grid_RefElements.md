#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.Grid.RefElements Namespace

| Classes | |
| :--- | :--- |
| [CellTypeExtensions](CellTypeExtensions.md 'BoSSS.Foundation.Grid.RefElements.CellTypeExtensions') | Extension methods<br/> |
| [Cube](Cube.md 'BoSSS.Foundation.Grid.RefElements.Cube') | The cubic reference element, i.e. \f$ K^{\textrm{cube} } = ( -1,1 )^3 \f$.<br/>Dies ist ein test <br/>\f[<br/>\testBoSSSmacro<br/>\f]<br/> |
| [Line](Line.md 'BoSSS.Foundation.Grid.RefElements.Line') | The line reference element, i.e. \f$ K^{\textrm{line}} = ( -1,1 ) \f$.<br/> |
| [Point](Point.md 'BoSSS.Foundation.Grid.RefElements.Point') | The point reference element, i.e. \f$ K^{\textrm{point}} = \{ 0 \} \f$.<br/> |
| [QuadRuleResource](QuadRuleResource.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource') | This class reads quadrature rules, stored in text files<br/>and converts them to a binary format (base64-encoded string)<br/>which can be embedded in the assembly as a resource.<br/>This approach is somewhat cleaner than the traditional one used in BoSSS <br/>(large C# files with auto-generated code)<br/>since this, at some point ckacks the limits of compiler, JIT and other tools.<br/> |
| [QuadRuleResource.Container](QuadRuleResource_Container.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource.Container') | Seems to be necessary, otherwise Json Deserializer refuses to work.<br/> |
| [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') | Base class that implements/defines features which all reference<br/>elements (Triangles, Lines, Tetras which build up the mesh) have in<br/>common.<br/> |
| [RefElement.CoFaceInfo](RefElement_CoFaceInfo.md 'BoSSS.Foundation.Grid.RefElements.RefElement.CoFaceInfo') | helper structure<br/> |
| [RefElement.SubdivisionTreeNode](RefElement_SubdivisionTreeNode.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode') | One node of a subdivision tree, as provided by [GetSubdivisionTree(int)](RefElement_GetSubdivisionTree_hLur6QWJy1vHpR5SW7wHsw.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetSubdivisionTree(int)') |
| [Square](Square.md 'BoSSS.Foundation.Grid.RefElements.Square') | a simplex [-1,1]x[-1,1] for 2D Cartesian grids; <br/> |
| [Tetra](Tetra.md 'BoSSS.Foundation.Grid.RefElements.Tetra') | The tetrahedral reference element \f$ K^{\textrm{tetra}}  \f$.<br/> |
| [Triangle](Triangle.md 'BoSSS.Foundation.Grid.RefElements.Triangle') | The triangular reference element \f$ K^{\textrm{tri}}  \f$.<br/> |

| Enums | |
| :--- | :--- |
| [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType') | Encoding of elementary cell types.<br/> |
| [Cube.Edge](Cube_Edge.md 'BoSSS.Foundation.Grid.RefElements.Cube.Edge') | The encoding to identify all six faces of the cube.<br/> |
| [Line.Edge](Line_Edge.md 'BoSSS.Foundation.Grid.RefElements.Line.Edge') | Indicates the "faces" -1 and 1 .<br/> |
| [RefElement.ExchangeFormats](RefElement_ExchangeFormats.md 'BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats') | List of known meshing tools / file formants<br/> |
| [Square.Edge](Square_Edge.md 'BoSSS.Foundation.Grid.RefElements.Square.Edge') | Indicates all four edges of the square<br/> |
| [Tetra.Edge](Tetra_Edge.md 'BoSSS.Foundation.Grid.RefElements.Tetra.Edge') | Indicator for the edges (which are triangles, see<br/>[Triangle](Triangle.md 'BoSSS.Foundation.Grid.RefElements.Triangle'))<br/> |
