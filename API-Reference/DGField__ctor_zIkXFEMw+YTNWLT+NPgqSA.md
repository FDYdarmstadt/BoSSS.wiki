#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.DGField(Basis, string) Constructor
constructs a new field.   
```csharp
protected DGField(BoSSS.Foundation.Basis __Basis, string __Identification);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_DGField(BoSSS_Foundation_Basis_string)___Basis'></a>
`__Basis` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
The basis that is used for this field
  
<a name='BoSSS_Foundation_DGField_DGField(BoSSS_Foundation_Basis_string)___Identification'></a>
`__Identification` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
identification string for this field;  
This can be null or empty,   
however, if IO should be preformed for this object, the identification must be unique   
within the given [GridData](https://docs.microsoft.com/en-us/dotnet/api/GridData 'GridData')-instance  
  
