Can we use GPUs on Google Colab or Kaggle?
- We have not tried, but if they can mount a docker image it might work. The reason we have the AWS instances is that we can exert pretty fine-grained control over the configuration so that our tutorial users don’t run into any unnecessarily complex hardware issues.

How “heavy” is `Kokkos`? How much extra am I going to have to deal with if I adopt `Kokkos` into my project?
- `Kokkos` is mostly header files, but you do need to build it and add it to your CMake or other build system. Compilation times will likely increase, but it really depends. You can't get something for nothing, of course, so you have to weigh the costs in terms of developer time to write portable code without `Kokkos` versus compilation time to write code with `Kokkos`.

Is there PETSc support for `Kokkos`?
- PETSc can perform some operations on GPUs and in some modes use 'user' pointers to data on the GPU that may be coming from a different GPU backend (e.g., `Kokkos`). https://www.mcs.anl.gov/petsc/features/gpus.html

Which part of `Kokkos` needs to be built?
- It’s not much. There are several things, but `Kokkos` itself takes only a few seconds to compile.

For optimizations like vectorization, does `Kokkos` still depend on compiler auto-vectorization?
- No, not really. To whatever extent we can, we tell the compiler what to do, since our semantics explicitly tell the compiler what it can vectorize. However, sometimes the compiler doesn’t give us enough control and so we have to rely on them a *little* bit.

Can `Kokkos` see “within” the Functor? E.g. can I use a Functor with state to do a reduction?
- No, but we’ll see how to do reductions in a bit. It’s not much more complicated than using the state of the functor, and you can always pass a type that contains the state as the reduction variable type if nothing else works.

Should I should use [&] with std::vector?
- Yeah, but you can’t use a `std::vector` on the GPU anyway.

What namespaces are in `Kokkos`?
- `Kokkos` and `Kokkos::Experimental`.

How does `parallel_reduce` know what operator to use on the thread-local results?
- You tell it, but it defaults to sum. We have a concept of a `Kokkos` reducer that allows you to customize every aspect of that.

In the example that was given on slide 43, the lambda was updating the value `valueToUpdtae`, but you also had to pass `totalIntegral` to `parallel_reduce`. When does `totalIntegral` get the value of `valueToUpdate`?
- The aggregation of the thread private variable (`valueToUpdate`) is handled by the runtime and is guaranteed to be in `totalIntegral` at the end of the loop (for scalars) or at a fence (barrier).

Should spaces be avoided in the kernel names?
- It doesn't matter.

What happens if you don’t call finalize()?
- Memory isn't deallocated memory, devices might not be synchronized, sanitizers will complain, your code might crash.

What is the difference between `KOKKOS_LAMBDA` and the standard C++ lambda notation?
- `KOKKOS_LAMBDA` is a macro with the capture clause that adds necessary annotations for `CUDA` or `HIP`.

How many GPUs can a single process running a `Kokkos` program make use of? 
- A single process can only use one GPU but you can use multiple processes using different GPUs.

What minimum CMake version is required?
- The minimum version is 3.10.

How to handle multiple reduction variables, like reduction(+:val1, val2) [from OpenMP]?
- Currently, you have to wrap multiple reduction variables in a struct.

Any plans to have `Kokkos` available in conda-forge?
- No current plan to add to condo-forge.

If HIP is enabled on CUDA, then will it create an executable which is a HIP version running on CUDA?
- HIP can target NVIDIA GPUs via CUDA but we do not support that. If you target NVIDIA GPUs, use the CUDA backend. If you want to run on AMD, use HIP.

Does `Kokkos` support AMD GPU (backend with HIP) now? If not fully, what kind of capabilities does `Kokkos` have now?
- More or less everything except for tasking and three-level parallelism should work.



