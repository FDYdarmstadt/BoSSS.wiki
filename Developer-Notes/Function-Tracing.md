BoSSS contains a functionality for run-time instrumentation (how much time has been spend in which function), called _function tracing_, or just _FuncTracing_.
**If used correctly** it causes low overhead and can therefore also be used in production runs.

## Decorating functions

If a function should be traced, the developer need to add the following statements:
```csharp
   void ExampleFunction() {
       using(new FuncTrace()) {

           // Function/Method body

       } // end of tracing
   } // end of function
```




## Performance analysis



## Using FuncTracing for debugging




