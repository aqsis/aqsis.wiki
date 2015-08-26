# Performance Testing

This page provides guidlines on how to identify performance bottlenecks in the aqsis codebase. There's sections on how to compile aqsis for profiling, available test cases, and an overview of some of the tools we have used for profiling both speed and memory usage.

## Performance test suite

Aqsis has a small set of performance tests in the performance subdirectory of the test suite. These cover most of the following areas of interest, but many are real scenes so they aren't as focussed on a particular area as they might be.

* **Scene input**

    Large RIB, lots of primitives, fairly simple, constant shading to focus on scene generation. High shading rate, low samples, low filtering width, make the render really fast, but the load slow. (`capsules.rib`)

* **Sampling**

  Lots of primitives covering all of the view, and deep. Simple primitives, simple shading, lots of samples, high shading rate, low filter width. (`capsules.rib`, `0mm.rib`, `depthcomplexity*.rib`)

* **Shading**

  Few simple primitives, large, covering most of the view, not deep. Really complex/heavy shaders, artificially so, lots of unnecessary operations, make the shading path deep, test the VM. (`smoky.rib`)

* **Texturing**

  Large textures, mipmapped and not, simple geometry, large. Multiple textures per shader, lots, many calls to texture() per shade pass. Test the texture cache. (`makehuman.rib`)

* **Polygons**

  (Hate them but everyone uses them, we need to be faster/more efficient). Very high detail polygon models, lots of them. Texture coordinates too, test the primitive variables pipeline. (no test cases yet)

* **Motion blur**

  Massive amounts of camera, deformation and transformation MB. Large movements, many motion segments. (petunia.rib)

* **Depth of field**

  Complex geometry, very deep in terms of field, finely focussed, lots of blur close and far from the focal point. High samples, low filtering. (`250mm.rib`, `25mm.rib`)

## Compiling a profiling build

Generally speaking, a profiling build should be as close as possible to the release build, that is, all relevant optimisations should be turned on. This typically means setting the compile flags to include at least `-O3 -DNDEBUG`. For at least some types of profiling, it's also helpful to have debug information (`-g` under linux) enabled.

## Speed Profiling

### Processor simulation using valgrind

The [valgrind](http://www.valgrind.org/) tool suite is really excellent for fine-grained profiling of code on linux. Valgrind simulates the processor in software which has both benefits and drawbacks. The major benefit is extremely fine-grained information about what the processor's doing. This includes _exact_ instruction counts for every source line and exact call graph construction. The main disadvantage is speed - programs are very slow when run under Valgrind; typically ten times slower or more. Valgrind also does not give runtimes, though to some extent these can be estimated as discussed below.

Valgrind comes with several profiling and analysis tools. For speed profiling, the callgrind tool is most useful, though cachegrind and massif can also be valuable and memcheck is great for finding leaks.

#### Speed profiling with callgrind

To run aqsis under Valgrind, make sure a profiling build of aqsis is in your path (for best results the build should include debug information to allow a per-line breakdown of the profile). Run the command

```
valgrind --tool=callgrind --simulate-cache=yes aqsis some_file.rib
```

and be prepared to wait for a while! Eventually valgrind will exit and leave behind a file `callgrind.out.pid>`. To analyse the results it's best to use the excellent `kcachegrind` visualisation tool. 

#### Fire it up:

```
kcachegrind callgrind.out.<pid>
```

and you'll be presented with an interface listing the functions and their associated costs. Since we've specified cache simulation with the `–simulate-cache` option, there are a bunch of different costs that we can investigate. Costs include:

* **Instruction fetch** - this is the number of instructions executed by the processor, which is not directly proportional to the time taken, but is a useful indication nonetheless. Apparently it's very difficult to simulate the full processor pipeline, see [here](http://thread.gmane.org/gmane.comp.debugging.valgrind/5997/focus=6002) for more details.
* **Cache miss rates** - miss rates for the various processor caches. High cache miss rates will make the program run very slowly because the main memory access is very slow compared to on-chip cache.
* **Cycle estimation** - this is an interesting cost from a profiling point of view because it combines the instruction fetch cost with an estimate of the time wasted waiting for memory to come into cache after a miss.

The valgrind manual has some interesting advice regarding [acting on the results](http://www.valgrind.org/docs/manual/cg-manual.html#cg-manual.acting-on) of a cachegrind run. They say to start with investigating the instruction fetch cost, and also to pay attention to the L2 cache miss rates. As mentioned above, the cycle estimation cost is a nice way to get a rough overview of all the costs at once.

An excellent feature of callgrind is that it also constructs exact call graphs, so the per-function inclusive cost can be calculated instead of just the self-cost. kcachegrind has the ability to make use of this inclusive cost to display a call graph showing which functions call and are called by any given function.

Finally, if you specify the path to the source tree, kcachegrind will give you a line-by-line annotation of the costs attached to the source code of any function. Note that costs for any inlined functions are included in a separate section at the bottom of the function after the closing brace.

### Built-in instrumentation

Aqsis has some built-in timing code for various parts of the rendering process and also collects a number of statistics as it renders the scene. To see the internal timings, run aqsis with the `-endofframe=3` command line option:

```
aqsis -endofframe=3 some_file.rib
```

A list of timings will be displayed at the end of each frame, provided that aqsis has been compiled with timing enabled. These can be quite useful since they give a fast coarse-grained overview of the performance of various parts of the code. Additional statistics are also displayed, such as the number of surfaces/grids/micropolygons created which can also be useful for diagnosing performance problems.

### Sampling profilers

Profiling tools like `gprof`, `oprofile`, `vtune` etc. do stochastic sampling to determine runtimes and other information. That is, they inspect the state of the program every so often to determine which function it's inside. At the end of the run, the frequency found for a particular function indicates the proportion of the total runtime spent inside that function. The benefit of sampling is that it measures performance on the real processor. The impact of the measurement process on the runtime can be made small by modifying the sampling interval.

Note that `gprof` also instruments the code to extract additional information; in general this can disturb the measured runtime. Further details could be provided here if we start using sampling profilers extensively.

## Memory profiling

If aqsis is using too much memory, it's best to first check for leaks with the valgrind memcheck tool:

```
valgrind --tool=memcheck --leak-check=yes  aqsis some_file.rib
```

This isn't a profiling tool as such - it's more a debugging tool - but an outright leak is often much easier to deal with than some of the more subtle memory problems. Memcheck will provide a text report to stdout, highlighting a variety of memory errors including any leaks which are detected.

Note that some parts of aqsis use memory pooling mechanisms (via `CqPool` for instance), and errors in a pool can hide leaks from the memcheck tool because the pool still holds a reference to the memory. If you've got what looks like a memory leak but memcheck doesn't find it, the various pooling mechanisms are another place to start looking.

### Memory profiling with massif

It's possible to profile the aqsis heap usage using the valgrind `massif` tool:

```
valgrind --tool=massif aqsis some_file.rib
```

The output is a text file showing a breakdown of functions which did the most memory allocation. Some versions of massif also produce a “space-time” diagram showing allocation of memory over time. Generally speaking the curve should increase at the start of rendering and whenever a bucket with a particularly heavy section of geometry is encountered. However, the memory usage should be fairly flat for most scenes, since geometry is discarded as soon as it has been rendered. If you observe a constant increase in memory over time there's probably a bug somewhere.

### Memory profiling using a shader

An interesting approach to memory profiling is to use a shader to overlay colour information about the total amount of memory aqsis is using _onto the output image_. The great thing about this is that it directly shows which constructs in a scene are triggering excessive memory usage. The idea relies on an operating system call inside a DSO shadop as [described by Hal Bertram](http://www.halbertram.com/notes/prman/memory_shadeop.html). (Note that the shadeop given only works on linux but there's probably some equivalent system call for windows.)

A useful imager shader to visualise the output of the `hal_memory_allocated` shadeop is the following:

```
imager memory_debug(float maximum = 200)
{
    uniform float m = hal_memory_allocated();
    printf("%f\n", m);
    Ci += color(m/maximum, 0, 0);
}
```