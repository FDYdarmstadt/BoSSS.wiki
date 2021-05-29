#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.CopyFromMPIrecvBuffer(int, double[], int) Method
Copies the DG coordinates which were received from processor [proc](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md#BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_proc 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int).proc')  
to the internal storage of this DG field.  
```csharp
public abstract int CopyFromMPIrecvBuffer(int proc, double[] Buffer, int i0);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_proc'></a>
`proc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
MPI processor rank of the process from which data was received;  
  
<a name='BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_Buffer'></a>
`Buffer` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
receive buffer; the first received item, which belongs to this DG field is   
located at index [i0](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md#BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_i0 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int).i0');  
  
<a name='BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index offset into the [Buffer](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md#BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_Buffer 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int).Buffer')
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of double's that were copied from [System.Buffer](https://docs.microsoft.com/en-us/dotnet/api/System.Buffer 'System.Buffer'),  
equal to the return value of [GetMPIRecvBufferSize(int)](DGField_GetMPIRecvBufferSize_fjEk4n+no75IE_qB7NWB2A.md 'BoSSS.Foundation.DGField.GetMPIRecvBufferSize(int)')([proc](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md#BoSSS_Foundation_DGField_CopyFromMPIrecvBuffer(int_double___int)_proc 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int).proc'),...).  
