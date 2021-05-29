#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int) Method
finds the owning processor ([TargetProc](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_TargetProc 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).TargetProc')) and the local index on this processor   
([iLocalTargetProc](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalTargetProc 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).iLocalTargetProc')) which corresponds to   
a local index in the external range of this processor.  
```csharp
public void TransformLocalExternal(int iLocalExt, out int TargetProc, out int iLocalTargetProc);
```
#### Parameters
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalExt'></a>
`iLocalExt` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
a local index on this processor; If this argument is not within the external range (greater or equal to  
[NUpdate](https://docs.microsoft.com/en-us/dotnet/api/NUpdate 'NUpdate') and smaller than [Ntotal](UnsetteledCoordinateMapping_Ntotal.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.Ntotal')), this method still works  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_TargetProc'></a>
`TargetProc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, the process rank of the owner process of local external index [iLocalExt](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalExt 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).iLocalExt');  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalTargetProc'></a>
`iLocalTargetProc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, the local index on process [TargetProc](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_TargetProc 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).TargetProc') which corresponds to  
[iLocalExt](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalExt 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).iLocalExt')
  
