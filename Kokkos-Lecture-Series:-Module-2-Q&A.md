# General Kokkos Questions
### Does Kokkos compile with MSVC on Windows?
- Yes, there is support for MSVC on Windows, also for CUDA. It's not as well tested as on other architectures, though.

### Can `Kokkos` use `UVM`
- Yes, configure `Kokkos` with `-DKokkos_ENABLE_CUDA_UVM=ON`.

### Is it also possible to instruct `Kokkos` to prefetch data?
- `Kokkos` does some prefetching for you, but no, we don’t have a performance portable wrapper for prefetching. We also focus on not moving data whenever possible

### Is there any support for `Cuda` Tensor Cores?
- There is no explicit support for Tensor Cores, i.e. half precision. 

### Does the new reduction feature also allow the possibility to reduce an array of variables (using the same reduction,e.g. sum)?
- No.

### What's that simd math library called? 
- https://github.com/kokkos/simd-math

### Are all calls to parallel_X are synchronous?
- For the most part, you should think of parallel_X calls and such as asynchronous. `parallel_for` is asynchronous, for `parallel_reduce` it depends what you are reducing into. If you use view for a host scalar it will be asynchronous.

### Does Kokkos only use the default stream on `Cuda`?
- You can specify a stream when you build a Cuda execution space. You pass it to the policy constructor to use it in your parallel algorithm, see https://github.com/kokkos/kokkos/wiki/API-View.

# Code Questions
### What is the difference between KOKKOS_LAMBDA and the standard C++ lambda notation?
- `KOKKOS_LAMBDA` is a macro with the capture clause that adds necessary annotations for `CUDA` or `HIP`.

### Why is "double***" chosen instead of two parameters such as "double,3"?
- It was ostensibly done so that someone who had a naive C code with tensors as pointers to pointers to pointers could just wrap that type with Kokkos::View directly. “double,3” would be surprising to people used to std::array or std::span.

### Would the compile-time view dimension specification work in the same way for both left and right memory layout types?
- Yes, the view dimension specification and memory layout are independent.

### How do I create a View from an existing array; say I want to create View (rank 1) form my int * (that already has elements). Can view just point to my int*?
- Yes, see https://github.com/kokkos/kokkos/wiki/Interoperability#1231-external-memory-management.

### What is the best way to extract a chunk of a multi-dimensional `Kokkos` `View` and collectively write it out to a file without a temporary copy?
- Kokkos::subview will be covered next week.

### Why is initialize not an object, that would be destroyed when going out of scope?
- We have Kokkos::ScopeGuard that does exactly that.

### In principle, could `Kokkos` function/lambda portability macros be policy type template parameters to ParallelFunctor/parallel_for? 
- No, the extensions that `Kokkos` needs are not part of the language so you can’t do that.

### What is the default data layout with CudaUVMSpace?
- LayoutLeft.

### Could I change the inner and outer iterate order in the MDRangePolicy to achieve comparable high performance on the GPU even using the right layout, for example?
- MDRangePolicy is covered next week, but yes you can, see https://github.com/kokkos/kokkos/wiki/Kokkos::MDRangePolicy#arguments-specific-to-mdrangepolicy.

### Can `view_type :: HostMirror hostView = Kokkos::create_mirror(deviceView);` return a host mirror in different precision?
- No, that doesn't work. You have to create `View`s with different memory spaces yourself and do a deep copy.