#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## QuadRuleResource Class
This class reads quadrature rules, stored in text files  
and converts them to a binary format (base64-encoded string)  
which can be embedded in the assembly as a resource.  
This approach is somewhat cleaner than the traditional one used in BoSSS   
(large C# files with auto-generated code)  
since this, at some point ckacks the limits of compiler, JIT and other tools.  
```csharp
internal static class QuadRuleResource
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; QuadRuleResource  

| Methods | |
| :--- | :--- |
| [DecodeFromBase64(string)](QuadRuleResource_DecodeFromBase64_hMbmy1KcXVOGqxhnjnTzjQ.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource.DecodeFromBase64(string)') | Decodes quadrature rules from base64 - encoded binary Data.<br/> |
| [ExportRules(string, string, IEnumerable&lt;QuadRule&gt;)](QuadRuleResource_ExportRules_NsSBZITFjrkdXCVJ0wIqXg.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource.ExportRules(string, string, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | Exports quadrature rules to human-readable text files.<br/> |
| [Import(string)](QuadRuleResource_Import_uZ6LjOHVUxp3_FhMq++Maw.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource.Import(string)') | Imports quadrature rules from textfile to mem.<br/> |
| [ReadFromTextFile(string)](QuadRuleResource_ReadFromTextFile_jJCs0rnZn3OsqZDoIdISBw.md 'BoSSS.Foundation.Grid.RefElements.QuadRuleResource.ReadFromTextFile(string)') | Imports a quadrature rule from a text file.<br/> |
