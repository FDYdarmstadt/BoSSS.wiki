#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[VectorField&lt;T&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')
## VectorField&lt;T&gt;.VectorField(int, Basis, string, Func&lt;Basis,string,T&gt;) Constructor
ctor  
```csharp
public VectorField(int D, BoSSS.Foundation.Basis b, string id, System.Func<BoSSS.Foundation.Basis,string,T> fac);
```
#### Parameters
<a name='BoSSS_Foundation_VectorField_T__VectorField(int_BoSSS_Foundation_Basis_string_System_Func_BoSSS_Foundation_Basis_string_T_)_D'></a>
`D` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of components, i.d. dimension (see [Dim](VectorField_T__Dim.md 'BoSSS.Foundation.VectorField&lt;T&gt;.Dim'))  
  
<a name='BoSSS_Foundation_VectorField_T__VectorField(int_BoSSS_Foundation_Basis_string_System_Func_BoSSS_Foundation_Basis_string_T_)_b'></a>
`b` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
  
<a name='BoSSS_Foundation_VectorField_T__VectorField(int_BoSSS_Foundation_Basis_string_System_Func_BoSSS_Foundation_Basis_string_T_)_id'></a>
`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
identification string ('name') for the vector   
field; the name of the components is constructed from this name  
  
<a name='BoSSS_Foundation_VectorField_T__VectorField(int_BoSSS_Foundation_Basis_string_System_Func_BoSSS_Foundation_Basis_string_T_)_fac'></a>
`fac` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Basis](Basis.md 'BoSSS.Foundation.Basis')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[T](VectorField_T_.md#BoSSS_Foundation_VectorField_T__T 'BoSSS.Foundation.VectorField&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')  
factory for instantiation of [DGField](DGField.md 'BoSSS.Foundation.DGField')-objects; By the  
factory model, it becomes possible to use this container for  
different subclasses of [DGField](DGField.md 'BoSSS.Foundation.DGField').  
  
