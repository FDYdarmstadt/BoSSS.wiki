#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## QuadRule Class
a container for quadrature rules  
```csharp
public class QuadRule :
System.ICloneable,
System.IEquatable<BoSSS.Foundation.Quadrature.QuadRule>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; QuadRule  

Derived  
&#8627; [CellBoundaryQuadRule](CellBoundaryQuadRule.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule')  
&#8627; [DoubleEdgeQuadRule](DoubleEdgeQuadRule.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule')  

Implements [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Fields | |
| :--- | :--- |
| [Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes') | Nodes (i.e. Points in the domain at which the integrand is evaluated);<br /><br/>1st index: node index; <br /><br/>2nd index: spatial coordinate index,<br/>0 for 1D and 0,1 for 2D and 0,1,2 for 3D;<br/> |
| [OrderOfPrecision](QuadRule_OrderOfPrecision.md 'BoSSS.Foundation.Quadrature.QuadRule.OrderOfPrecision') | if applicable, the maximum degree of a polynomial which is integrated<br/>exactly by this quadrature rule.<br/> |
| [Weights](QuadRule_Weights.md 'BoSSS.Foundation.Quadrature.QuadRule.Weights') | quadrature weights; <br/><br/>index corresponds with 1st index of [Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes');<br/> |

| Properties | |
| :--- | :--- |
| [IsEmpty](QuadRule_IsEmpty.md 'BoSSS.Foundation.Quadrature.QuadRule.IsEmpty') | Guess What?<br/> |
| [NoOfNodes](QuadRule_NoOfNodes.md 'BoSSS.Foundation.Quadrature.QuadRule.NoOfNodes') | number of nodes <br/> |
| [RefElement](QuadRule_RefElement.md 'BoSSS.Foundation.Quadrature.QuadRule.RefElement') | the reference element on which this rule is valid<br/> |
| [SpatialDim](QuadRule_SpatialDim.md 'BoSSS.Foundation.Quadrature.QuadRule.SpatialDim') | spatial dimension of quad rule.<br/> |

| Methods | |
| :--- | :--- |
| [Clone()](QuadRule_Clone().md 'BoSSS.Foundation.Quadrature.QuadRule.Clone()') | Creates a deep copy of this object.<br/> |
| [CreateEmpty(RefElement, int, int)](QuadRule_CreateEmpty_Z6ofpDQYtpqwRPHf2EkQsw.md 'BoSSS.Foundation.Quadrature.QuadRule.CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement, int, int)') | creates a empty (i.e. all entries set to 0.0) [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') object <br/>with [noOfNodes](QuadRule_CreateEmpty_Z6ofpDQYtpqwRPHf2EkQsw.md#BoSSS_Foundation_Quadrature_QuadRule_CreateEmpty(BoSSS_Foundation_Grid_RefElements_RefElement_int_int)_noOfNodes 'BoSSS.Foundation.Quadrature.QuadRule.CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement, int, int).noOfNodes') quadrature nodes.<br/> |
| [Equals(QuadRule)](QuadRule_Equals_HLwx_Llzvq5tv2NF25QPNw.md 'BoSSS.Foundation.Quadrature.QuadRule.Equals(BoSSS.Foundation.Quadrature.QuadRule)') | Checks if two quad rules can be considered equal. This is true, if<br/>they have the same [Weights](QuadRule_Weights.md 'BoSSS.Foundation.Quadrature.QuadRule.Weights') and the same<br/>[Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes') |
| [Equals(object)](QuadRule_Equals_EZFzg9SZGUjEm0xNzGRQCw.md 'BoSSS.Foundation.Quadrature.QuadRule.Equals(object)') | See [Equals(QuadRule)](QuadRule_Equals_HLwx_Llzvq5tv2NF25QPNw.md 'BoSSS.Foundation.Quadrature.QuadRule.Equals(BoSSS.Foundation.Quadrature.QuadRule)') |
| [GetHashCode()](QuadRule_GetHashCode().md 'BoSSS.Foundation.Quadrature.QuadRule.GetHashCode()') | Creates a hash based on the hashes of [Weights](QuadRule_Weights.md 'BoSSS.Foundation.Quadrature.QuadRule.Weights') and<br/>[Nodes](QuadRule_Nodes.md 'BoSSS.Foundation.Quadrature.QuadRule.Nodes') |
