#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic')
## Element Class
Base class for elements for the physical domain.  
```csharp
public abstract class Element
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Element  

Derived  
&#8627; [BCElement](BCElement.md 'BoSSS.Foundation.Grid.Classic.BCElement')  
&#8627; [Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')  

| Fields | |
| :--- | :--- |
| [GlobalID](Element_GlobalID.md 'BoSSS.Foundation.Grid.Classic.Element.GlobalID') | Global identification number of the element,<br/>which remains constant under re-ordering.<br/> |
| [NodeIndices](Element_NodeIndices.md 'BoSSS.Foundation.Grid.Classic.Element.NodeIndices') | Global Node indices: usually, the connectivity information of cells<br/>is derived from this information. Alternatively, cell connectivity<br/>may be specified by [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags').<br/> |
| [TransformationParams](Element_TransformationParams.md 'BoSSS.Foundation.Grid.Classic.Element.TransformationParams') | Parameters for the transformation from reference to physical domain.<br/> |
| [Type](Element_Type.md 'BoSSS.Foundation.Grid.Classic.Element.Type') | Element/Cell type;<br/> |
