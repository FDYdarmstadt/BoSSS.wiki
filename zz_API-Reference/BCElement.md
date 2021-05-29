#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic')
## BCElement Class
Represents a boundary element of the physical domain (i.e., an element  
where boundary conditions are applied).  
```csharp
public class BCElement : BoSSS.Foundation.Grid.Classic.Element,
System.ICloneable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Element](Element.md 'BoSSS.Foundation.Grid.Classic.Element') &#129106; BCElement  

Implements [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable')  

| Fields | |
| :--- | :--- |
| [Conformal](BCElement_Conformal.md 'BoSSS.Foundation.Grid.Classic.BCElement.Conformal') | Bool indicating whether this a conformal element.<br/> |
| [EdgeTag](BCElement_EdgeTag.md 'BoSSS.Foundation.Grid.Classic.BCElement.EdgeTag') | The tag of this element<br/> |
| [NeighCell_GlobalIDs](BCElement_NeighCell_GlobalIDs.md 'BoSSS.Foundation.Grid.Classic.BCElement.NeighCell_GlobalIDs') | Global ID's of neighboring cells.<br/> |

| Methods | |
| :--- | :--- |
| [Clone()](BCElement_Clone().md 'BoSSS.Foundation.Grid.Classic.BCElement.Clone()') | clone<br/> |
