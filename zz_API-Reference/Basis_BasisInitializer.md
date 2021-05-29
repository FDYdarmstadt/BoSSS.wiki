#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.BasisInitializer Class
This class contains all necessary information to recreate a Basis.  
```csharp
public class Basis.BasisInitializer : BoSSS.Foundation.IO.Initializer<BoSSS.Foundation.Basis>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [BoSSS.Foundation.IO.Initializer&lt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;')[Basis](Basis.md 'BoSSS.Foundation.Basis')[&gt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;') &#129106; BasisInitializer  

| Fields | |
| :--- | :--- |
| [Degree](Basis_BasisInitializer_Degree.md 'BoSSS.Foundation.Basis.BasisInitializer.Degree') | The degree of the basis<br/> |
| [GridGuid](Basis_BasisInitializer_GridGuid.md 'BoSSS.Foundation.Basis.BasisInitializer.GridGuid') | The unique id of the grid.<br/> |
| [myInstance](Basis_BasisInitializer_myInstance.md 'BoSSS.Foundation.Basis.BasisInitializer.myInstance') | An instance of the basis of described by this object; prevents<br/>garbage collection.<br/> |

| Methods | |
| :--- | :--- |
| [Equals(Initializer&lt;Basis&gt;)](Basis_BasisInitializer_Equals_F3oUHvd08AApizMpsm_J+g.md 'BoSSS.Foundation.Basis.BasisInitializer.Equals(BoSSS.Foundation.IO.Initializer&lt;BoSSS.Foundation.Basis&gt;)') | Compares the given object [other](Basis_BasisInitializer_Equals_F3oUHvd08AApizMpsm_J+g.md#BoSSS_Foundation_Basis_BasisInitializer_Equals(BoSSS_Foundation_IO_Initializer_BoSSS_Foundation_Basis_)_other 'BoSSS.Foundation.Basis.BasisInitializer.Equals(BoSSS.Foundation.IO.Initializer&lt;BoSSS.Foundation.Basis&gt;).other') with respect<br/>to the [GridGuid](Basis_BasisInitializer_GridGuid.md 'BoSSS.Foundation.Basis.BasisInitializer.GridGuid') and the [Degree](Basis_BasisInitializer_Degree.md 'BoSSS.Foundation.Basis.BasisInitializer.Degree').<br/> |
| [GetHashCode()](Basis_BasisInitializer_GetHashCode().md 'BoSSS.Foundation.Basis.BasisInitializer.GetHashCode()') | Computes a hash code based on [GridGuid](Basis_BasisInitializer_GridGuid.md 'BoSSS.Foundation.Basis.BasisInitializer.GridGuid') and<br/>[Degree](Basis_BasisInitializer_Degree.md 'BoSSS.Foundation.Basis.BasisInitializer.Degree').<br/> |
| [Initialize(IInitializationContext)](Basis_BasisInitializer_Initialize_aIS6jsNWJWgTqnf8kY4BMw.md 'BoSSS.Foundation.Basis.BasisInitializer.Initialize(BoSSS.Foundation.IO.IInitializationContext)') | Instantiates the basis described by this object.<br/> |
