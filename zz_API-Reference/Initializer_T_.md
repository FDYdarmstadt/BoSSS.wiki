#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## Initializer&lt;T&gt; Class
Base class of all initializers that provides a default behavior for  
comparison operations.  
```csharp
public abstract class Initializer<T> :
BoSSS.Foundation.IO.IInitializer<T>,
System.IEquatable<BoSSS.Foundation.IO.Initializer<T>>
```
#### Type parameters
<a name='BoSSS_Foundation_IO_Initializer_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Initializer&lt;T&gt;  

Derived  
&#8627; [BasisInitializer](Basis_BasisInitializer.md 'BoSSS.Foundation.Basis.BasisInitializer')  
&#8627; [FieldInitializer](DGField_FieldInitializer.md 'BoSSS.Foundation.DGField.FieldInitializer')  

Implements [BoSSS.Foundation.IO.IInitializer&lt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[T](Initializer_T_.md#BoSSS_Foundation_IO_Initializer_T__T 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.T')[&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[BoSSS.Foundation.IO.Initializer&lt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;')[T](Initializer_T_.md#BoSSS_Foundation_IO_Initializer_T__T 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.T')[&gt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Methods | |
| :--- | :--- |
| [Equals(Initializer&lt;T&gt;)](Initializer_T__Equals_HImPjeblCn4CNmhRt7fZNA.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.Equals(BoSSS.Foundation.IO.Initializer&lt;T&gt;)') | Checks for reference equality. May be overridden in sub-classes to<br/>provide a different notion of equality<br/> |
| [Equals(object)](Initializer_T__Equals_0n3_knP+rW0KK2y0a4HNIA.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.Equals(object)') | Uses [Equals(Initializer&lt;T&gt;)](Initializer_T__Equals_HImPjeblCn4CNmhRt7fZNA.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.Equals(BoSSS.Foundation.IO.Initializer&lt;T&gt;)') to check for equality<br/> |
| [GetHashCode()](Initializer_T__GetHashCode().md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.GetHashCode()') | See [System.Object.GetHashCode](https://docs.microsoft.com/en-us/dotnet/api/System.Object.GetHashCode 'System.Object.GetHashCode') |
| [Initialize(IInitializationContext)](Initializer_T__Initialize_nYoRWnhcMlNBRNA9KONgrQ.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;.Initialize(BoSSS.Foundation.IO.IInitializationContext)') | See [Initialize(IInitializationContext)](IInitializer_T__Initialize_gdxQs4d5PFtYdegMHZahXA.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;.Initialize(BoSSS.Foundation.IO.IInitializationContext)') |
