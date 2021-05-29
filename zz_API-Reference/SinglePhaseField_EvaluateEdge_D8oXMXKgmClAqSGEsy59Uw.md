#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')
## SinglePhaseField.EvaluateEdge(int, int, NodeSet, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, int, double) Method
Evaluates the field along edges.  
```csharp
public override void EvaluateEdge(int e0, int Len, BoSSS.Foundation.NodeSet NS, ilPSP.MultidimensionalArray ValueIN, ilPSP.MultidimensionalArray ValueOT, ilPSP.MultidimensionalArray MeanValueIN=null, ilPSP.MultidimensionalArray MeanValueOT=null, ilPSP.MultidimensionalArray GradientIN=null, ilPSP.MultidimensionalArray GradientOT=null, int ResultIndexOffset=0, double ResultPreScale=0.0);
```
#### Parameters
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_e0'></a>
`e0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Index of the first edge to evaluate.
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of edges to evaluate
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
nodes to evaluate at  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueIN'></a>
`ValueIN` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
If not null, contains the following output:   
On exit, the value of the DG field at the given nodes are  
<em>accumulated</em> (!) there. Before the values are added,   
the original content is scaled by [ResultPreScale](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ResultPreScale').<br />  
The array is 2-dimensional:  
<list type="bullet">
  <item>
              1st index: edge index <i>j</i> - <paramref name="e0" />;
              </item>
  <item>
              2nd index: node index <i>k</i>, corresponds with 1st index of
              the node set <paramref name="NS" />;
              </item>
</list>
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueOT'></a>
`ValueOT` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_MeanValueIN'></a>
`MeanValueIN` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
If not null, contains the following output:   
On exit, the mean values of the DG field at the given edges are  
<em>accumulated</em> (!) there. Before the values are added,   
the original content is scaled by [ResultPreScale](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ResultPreScale').<br />  
The array is 2-dimensional:  
<list type="bullet">
  <item>
              1st index: edge index <i>j</i> - <paramref name="e0" />;
              </item>
  <item>
              2nd index: node index <i>k</i>, corresponds with 1st index of
              the node set <paramref name="NS" />;
              </item>
</list>
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_MeanValueOT'></a>
`MeanValueOT` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Same as [MeanValueIN](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_MeanValueIN 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).MeanValueIN').  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_GradientIN'></a>
`GradientIN` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
If not null, contains the following output:   
On exit, the value of the gradient of DG field at the given nodes  
are <em>accumulated</em> (!) there. Before the values are added,   
the original content is scaled by [ResultPreScale](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultPreScale 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ResultPreScale').<br />  
The array is 3-dimensional:  
<list type="bullet">
  <item>
              1st index: edge index <i>j</i> - <paramref name="e0" />;
              </item>
  <item>
              2nd index: node index <i>k</i>, corresponds with 1st index of
              the node set <paramref name="NS" />;
              </item>
  <item>
              2rd index: spatial dimension;
              </item>
</list>
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_GradientOT'></a>
`GradientOT` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Same as [GradientIN](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_GradientIN 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).GradientIN').  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultIndexOffset'></a>
`ResultIndexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
An offset for the first index of [ValueIN](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueIN 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ValueIN') resp. [ValueOT](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueOT 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ValueOT'),  
i.e. the first result will be written to  
[ValueIN](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueIN 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ValueIN')[[ResultIndexOffset](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultIndexOffset 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ResultIndexOffset'),*].  
  
<a name='BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ResultPreScale'></a>
`ResultPreScale` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
Scaling that is applied to [ValueIN](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md#BoSSS_Foundation_SinglePhaseField_EvaluateEdge(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_double)_ValueIN 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double).ValueIN') and ValueOUT before  
the field evaluation is added  
  
