#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IInitializer&lt;T&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')
## IInitializer&lt;T&gt;.Initialize(IInitializationContext) Method
Uses the given initialization context [c](IInitializer_T__Initialize_gdxQs4d5PFtYdegMHZahXA.md#BoSSS_Foundation_IO_IInitializer_T__Initialize(BoSSS_Foundation_IO_IInitializationContext)_c 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;.Initialize(BoSSS.Foundation.IO.IInitializationContext).c') in order  
create an object of the given type T.  
```csharp
T Initialize(BoSSS.Foundation.IO.IInitializationContext c);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IInitializer_T__Initialize(BoSSS_Foundation_IO_IInitializationContext)_c'></a>
`c` [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext')  
Context containing already initialized objects and information  
about the grid  
  
#### Returns
[T](IInitializer_T_.md#BoSSS_Foundation_IO_IInitializer_T__T 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;.T')  
A properly initialized object instance.  
