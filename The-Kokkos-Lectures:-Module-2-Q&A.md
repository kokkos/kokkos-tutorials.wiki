10:14:18     From Ben Shealy : The actual solution file used a KOKKOS_LAMBDA macro instead of [=], is that a standard feature of kokkos?
10:14:49     From Arnold Tharrington : Must the loop variables M and N be different for distinct kokkos::parallel_for directives or is just my misunderstanding?
10:15:23     From Daniel Arndt : @Ben KOKKOS_LAMBDA adds annotations necessary for CUDA and HIP so it should in general be preferred. over [=].
10:15:34     From Kim Liegeois : They must be different here as the two arrays can have different sizes.
10:21:41     From Alexei Strelchenko : Could one try to instruct kokkos to use UVM? 
10:22:26     From James C Phillips : Kokkos::kokkos_… seems redundant.
10:23:59     From Daniel Arndt : @Alexei Yes, Kokkos can use UVM and does that by default if you compile with -DKokkos_ENABLE_CUDA_UVM=ON
10:27:14     From Damien Lebrun-Grandie : > Kokkos::kokkos_… seems redundant.
10:27:17     From Damien Lebrun-Grandie : It is
10:28:16     From Alexei Strelchenko : Is it also possible to instruct kokkos to prefetch data ? 
10:30:38     From Daisy Hollman : @Alexei we do some prefetching for you, but no, we don’t have a performance portable wrapper for prefetching
10:31:13     From Daisy Hollman : but we also focus on not moving data whenever possible, so it might not be as important to do prefetching as you think
10:31:57     From Tim Williams : Why is "double***" chosen instead of two parameters such as "double,3"
10:32:26     From Daisy Hollman : @Tim because we were young and naive and now we’re stuck with it
10:32:34     From Juan Colmenares Fernandez : haha
10:32:47     From Tim Williams : :)
10:33:17     From Damien Lebrun-Grandie : @Tim what syntax would you suggest to mix with compile time dimensions then
10:33:52     From Daisy Hollman : (but in seriousness, it was ostensibly done so that someone who had a naive C code with tensors as pointers to pointers to pointers could just wrap that type with Kokkos::View directly)
10:34:19     From Tim Williams : @Damien I don't know. Maybe that is a good technical reason for this choice.
10:34:47     From Damien Lebrun-Grandie : “double,3” would be surprising to people used to std::array or std::span
10:35:18     From Tim Williams : @Daisy @Damien thanks
10:35:45     From Hang Song : Would the compile time view dimension specification work in the same way for both left and right memory layout types?
10:36:05     From Daniel Arndt : Yes
10:36:46     From Milos Gligoric : how do I create a View from an existing array; say I want to create View (rank 1) form my int * (that already has elements). Can view just point to my int*?
10:37:14     From Daniel Arndt : Yes, you can create an unmanaged View.
10:37:21     From Damien Lebrun-Grandie : @Milos this is not covered in this module
10:37:31     From Milos Gligoric : ok, thanks
10:37:34     From Damien Lebrun-Grandie : But I will post a wiki link in a sec
10:37:37     From Milos Gligoric : thanks
10:39:22     From Damien Lebrun-Grandie : https://github.com/kokkos/kokkos/wiki/Interoperability#1231-external-memory-management
10:40:40     From Minh Bau Luong : Normally I pass the address of an array as &an_kokkos_array to write out the full array.
However, what is the best way to extract a chunk of a multi-dimensional Kokkos array  and collective write it out to a file without tmp copy?
10:41:39     From Damien Lebrun-Grandie : Kokkos::subview
10:42:13     From Damien Lebrun-Grandie : Covered next week
10:42:20     From Daisy Hollman : Yeah we’ll talk about subview next week, but it’s basically arbitrary slicing and subsetting
10:42:47     From Ondřej Čertík : Does Kokkos compile with MSVC on Windows?
10:45:32     From Daniel Arndt : @Ondrej Yes, there is some support for MSVC on Windows, in particular also for CUDA.
10:46:08     From Daniel Arndt : It's not as well tested as on other architectures, though.
10:46:48     From Ondřej Čertík : @Daniel, thanks! I have some users who use Windows, so I always test with MSVC on Windows for most of my C++ codes. In the past I couldn't use Kokkos for this reason.
10:47:07     From Daniel Arndt : Yes, it's fairly recent that we added support.
10:48:16     From Ondřej Čertík : So Kokkos can now be used as multidimensional arrays for C++ and it should compile on all platforms? That is great.
10:51:08     From Philippe Blain : why is initialize not an object, that would be destroyed when going out of scope (an thus no need for Finalize) ?
10:52:13     From Daniel Arndt : We have Kokkos::ScopeGuard that does exactly that.
10:58:39     From Tim Williams : In principle, could kokkos function/lambda portability macros be policy type template parameters to ParallelFunctor/parallel_for? (I'm guessing there's some kind of semantic gotcha in doing it that way).
10:59:18     From Damien Lebrun-Grandie : No
11:00:16     From Daisy Hollman : @Tim because the extensions that Kokkos needs are not part of the language, you can’t do that. I don’t know how you would do that anyway, but certainly not the way it is now
11:08:59     From Philip Fackler : that would make more sense as a user-defined attribute, which also doesn't exist :)
11:09:01     From Tim Williams : @Daisy Naively, partial specializations could have the relevant specific non-C++-language bits in them, like the extra cuda qualifiers for that specialization? Not complaining about the macros, just trying to think about how things work.
11:12:32     From Junchao Zhang : Can I set a different precision for a hostView than its device view?
11:15:45     From Daniel Arndt : You can use different data types for host views and device views and copy between them.
11:16:47     From Ruslan Khamedov : Thanks for the session! How can we access the lecture notes and video recording?
11:17:01     From Ondřej Čertík : https://github.com/kokkos/kokkos-tutorials/wiki/Kokkos-Lecture-Series
11:18:01     From Ruslan Khamedov : Thanks!
11:22:36     From Glenn Brook : Why does LayoutRight jump up for GPU at large sizes?
11:22:50     From Junchao Zhang : With LayoutLeft, does it still require the runtime-sized dimensions must come first in view?
11:23:08     From Damien Lebrun-Grandie : @Junchao Yes
11:28:42     From Hang Song : Could I change the inner and outer iterate order in the MDRangePolicy to achieve a comparable high performance on the GPU even using the right layout, for example?
11:31:26     From Junchao Zhang : @Daniel, I meant, can “view_type :: HostMirror hostView = Kokkos::create_mirror(deviceView);” return a host mirror in different precision?
11:32:27     From David Roos Launchbury : is there any support for cuda tensorcores? and does the memory layout need to be adjusted? 
11:32:31     From Jaemin Choi : What is the default data layout with CudaUVMSpace?
11:32:56     From Damien Lebrun-Grandie : MDRangePolicy next week
11:33:04     From Daniel Arndt : @Junchao No, that doesn't work. You have to create View with different memory spaces and do a deep copy.
11:34:04     From Daniel Arndt : @David there is no explicit support for tensorcores, i.e. half precision.
11:34:07     From Damien Lebrun-Grandie : @Hang but yes you can
11:34:08     From Damien Lebrun-Grandie : https://github.com/kokkos/kokkos/wiki/Kokkos::MDRangePolicy#arguments-specific-to-mdrangepolicy
11:34:30     From David Roos Launchbury : k, thanks
11:36:18     From Juan Colmenares Fernandez : It would be useful to add a slide on this difference between creating two view or mirroring, so we can remember that without having to watch the recording. 
11:36:20     From Hang Song : Thank you, Damien!
11:36:51     From Damien Lebrun-Grandie : @Jaemin LayoutLeft
11:36:57     From Milos Gligoric : All calls to parallel_X are synchronous?
11:37:18     From Damien Lebrun-Grandie : No
11:37:27     From Damien Lebrun-Grandie : parallel_for is async
11:37:44     From Damien Lebrun-Grandie : For parallel_reduce it depends what you are reducing into
11:38:49     From Daisy Hollman : @Milos for the most part, you should think of parallel_X calls and such as asynchronous.
11:39:29     From Junchao Zhang : Does Kokkos only use the default stream on cuda?
11:40:04     From Damien Lebrun-Grandie : @Junchao you can specify a stream when you build a Cuda execution space
11:40:43     From Damien Lebrun-Grandie : You pass it to the policy constructor to use it in your parallel algo
11:41:02     From Junchao Zhang : I see. thanks.
11:43:38     From Damien Lebrun-Grandie : @Juan https://github.com/kokkos/kokkos/wiki/API-View
11:44:20     From Juan Colmenares Fernandez : @Damien thanks
11:44:21     From Junchao Zhang : If I use view for a host scalar, will the paralle_reduce become non-blocking?
11:47:09     From Jan Ciesko : Yes
11:47:10     From Damien Lebrun-Grandie : @Junchao I thin so
11:47:54     From David Roos Launchbury : does the new reduction feature also allow the possibility to reduce an array of variables (using the same reduction,e.g. sum)?
11:48:14     From Daisy Hollman : @David no
11:48:26     From Milos Gligoric : Thanks! Nice lecture
11:48:27     From Geoff Womeldorff : Thanks!
11:48:32     From Minh Bau Luong : Thanks!
11:48:34     From Joshua Nelson : Thanks!
11:48:35     From Sean Isaac Geronimo Anderson : Thank you!
11:48:36     From David Roos Launchbury : thanks a lot
11:48:42     From Kim Liegeois : Thanks!
11:48:44     From Daisy Hollman : @David There is already a way to do that though
11:48:47     From Peter Hakel : Thank you.
11:48:49     From Kyle Thompson : Thanks!
11:48:49     From Geoff Womeldorff : Even as a veteran, I learn something new every time.
11:48:53     From Tim Williams :  Thanks!
11:48:59     From Chris Edsall : Coming up on 7pm Friday in the UK now, brain full
11:49:05     From Neil Mehta : Thanks!
11:49:08     From David Roos Launchbury : @daisy i know, but i'm too lazy to write my own reducer :) 
11:49:37     From Minh Bau Luong : How can I join Slack channel? I tried to access but it seems require special email extension?
11:50:05     From Ondřej Čertík : Thanks!
11:50:14     From Minh Bau Luong : My email @kaust.edu.sa
11:50:23     From Minh Bau Luong : Could you ask my group in?
11:50:31     From Artur Gawryszczak : Thank you!
11:50:40     From Minh Bau Luong : minhbau.luong@kaust.edu.sa
11:51:04     From Minh Bau Luong : We are in Saudi Arabia, KAUST, could we join?
11:51:22     From Minh Bau Luong : Thank you so much!
11:56:54     From David Roos Launchbury : what's that simd math library called? 
11:58:25     From Damien Lebrun-Grandie : https://github.com/kokkos/simd-math
11:58:28     From Daisy Hollman : https://github.com/kokkos/simd-math
11:58:36     From Daisy Hollman : haha, race condition
11:58:40     From David Roos Launchbury : :D
11:58:41     From Damien Lebrun-Grandie : Beat ya
12:00:21     From Hang Song : Thank you!
