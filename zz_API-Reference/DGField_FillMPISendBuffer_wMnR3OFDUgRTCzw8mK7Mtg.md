#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.FillMPISendBuffer(int, double[], int) Method
Copies the DG coordinates which must be send to process  
[proc](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md#BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_proc 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int).proc') to the send buffer  
([Buffer](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md#BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_Buffer 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int).Buffer')); This coordinates are those of the  
cells (with local index)  
[GridData.Parallelization.m_SendCommLists](https://docs.microsoft.com/en-us/dotnet/api/GridData.Parallelization.m_SendCommLists 'GridData.Parallelization.m_SendCommLists')[[proc](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md#BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_proc 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int).proc')];  
```csharp
public abstract int FillMPISendBuffer(int proc, double[] Buffer, int i0);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_proc'></a>
`proc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
MPI processor rank of the process to send data to.  
  
<a name='BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_Buffer'></a>
`Buffer` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
send buffer; the first item to send must be inserted at  
index [i0](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md#BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_i0 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int).i0');  
  
<a name='BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index offset into to the send buffer;  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of double's that were copied to [System.Buffer](https://docs.microsoft.com/en-us/dotnet/api/System.Buffer 'System.Buffer'),  
equal to the return value of  
[GetMPISendBufferSize(int)](DGField_GetMPISendBufferSize_zl1rZ69oWXvlaXai_EvUuQ.md 'BoSSS.Foundation.DGField.GetMPISendBufferSize(int)')([proc](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md#BoSSS_Foundation_DGField_FillMPISendBuffer(int_double___int)_proc 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int).proc'),...).  
