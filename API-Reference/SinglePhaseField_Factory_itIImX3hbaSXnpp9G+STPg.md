#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')
## SinglePhaseField.Factory(Basis, string) Method
an implementation of [FieldFactory<T>](https://docs.microsoft.com/en-us/dotnet/api/FieldFactory<T> 'FieldFactory<T>') that creates  
[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')-DG-fields.  
```csharp
public static BoSSS.Foundation.SinglePhaseField Factory(BoSSS.Foundation.Basis __Basis, string __Identification);
```
#### Parameters
<a name='BoSSS_Foundation_SinglePhaseField_Factory(BoSSS_Foundation_Basis_string)___Basis'></a>
`__Basis` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
The basis that is used for this field
  
<a name='BoSSS_Foundation_SinglePhaseField_Factory(BoSSS_Foundation_Basis_string)___Identification'></a>
`__Identification` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
identification string for this field; This can be null or empty,  
however, if IO should be performed for this object, the  
identification must be unique within the given context.  
  
#### Returns
[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')  
a [SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')-instance
