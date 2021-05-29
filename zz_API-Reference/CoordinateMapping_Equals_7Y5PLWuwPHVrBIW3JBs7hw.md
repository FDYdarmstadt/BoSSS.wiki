#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')
## CoordinateMapping.Equals(object) Method
Two [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping') are equal if all entries of their [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields')-properties are  
equal in reference. Note that this is a very strict condition; if the mappings should be compared just on  
[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')-level, the [EqualsUnsetteled(UnsetteledCoordinateMapping)](UnsetteledCoordinateMapping_EqualsUnsetteled_ey5FgICh7RG0fNOCSspUXQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.EqualsUnsetteled(BoSSS.Foundation.UnsetteledCoordinateMapping)')-comparison  
should be used.  
```csharp
public override bool Equals(object obj);
```
#### Parameters
<a name='BoSSS_Foundation_CoordinateMapping_Equals(object)_obj'></a>
`obj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
