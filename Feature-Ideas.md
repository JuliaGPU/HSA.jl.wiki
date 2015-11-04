### Enable @hsa execution for precompiled Kernels
* Would no longer require the modified codegen 
* Could look something like:
```julia
const kernel = "/path/to/kernel.brig"
@hsa (N) kernel(a,b,c)
```
* without codegen, would generate code to check for a string