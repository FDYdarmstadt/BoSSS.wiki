#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IInitializer&lt;T&gt; Interface
Represents a type that is initializable during IO operations.  
```csharp
public interface IInitializer<out T>
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IInitializer_T__T'></a>
`T`  
The type of the initialized object.  
  

Derived  
&#8627; [Initializer&lt;T&gt;](Initializer_T_.md 'BoSSS.Foundation.IO.Initializer&lt;T&gt;')  

| Methods | |
| :--- | :--- |
| [Initialize(IInitializationContext)](IInitializer_T__Initialize_gdxQs4d5PFtYdegMHZahXA.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;.Initialize(BoSSS.Foundation.IO.IInitializationContext)') | Uses the given initialization context [c](IInitializer_T__Initialize_gdxQs4d5PFtYdegMHZahXA.md#BoSSS_Foundation_IO_IInitializer_T__Initialize(BoSSS_Foundation_IO_IInitializationContext)_c 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;.Initialize(BoSSS.Foundation.IO.IInitializationContext).c') in order<br/>create an object of the given type T.<br/> |
