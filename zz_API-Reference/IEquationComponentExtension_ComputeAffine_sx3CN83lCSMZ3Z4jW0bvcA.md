#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentExtension](IEquationComponentExtension.md 'BoSSS.Foundation.IEquationComponentExtension')
## IEquationComponentExtension.ComputeAffine(SpatialOperator, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, double) Method
legacy interface  
```csharp
public static double[] ComputeAffine(this BoSSS.Foundation.SpatialOperator op, BoSSS.Foundation.UnsetteledCoordinateMapping DomainMap, System.Collections.Generic.IList<BoSSS.Foundation.DGField> Parameters, BoSSS.Foundation.UnsetteledCoordinateMapping CodomainMap, double time=0.0);
```
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeAffine(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_double)_op'></a>
`op` [SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeAffine(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_double)_DomainMap'></a>
`DomainMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeAffine(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_double)_Parameters'></a>
`Parameters` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeAffine(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_double)_CodomainMap'></a>
`CodomainMap` [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_ComputeAffine(BoSSS_Foundation_SpatialOperator_BoSSS_Foundation_UnsetteledCoordinateMapping_System_Collections_Generic_IList_BoSSS_Foundation_DGField__BoSSS_Foundation_UnsetteledCoordinateMapping_double)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
