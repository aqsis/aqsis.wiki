# Instrumentation

There are many circumstances whereby the user of Aqsis, be they an artist or a developer, needs to know more about what is actually going on inside.

Developers need this information in order to identify problems and area's for improvement, artists need it in order to improve what they produce, and how long it takes.

## Requirements

The data required falls into two categories, **Data Based**, and **Performance Based**.

Data based information encapsulates such things as counts of the various types of items produced and used in the rendering pipeline, from surfaces and shaders to micro-polygons and samples.

Performance based information details how much resources the process of rendering takes, including processor time, and memory allocation.

### Data Based Metrics

1. Number of `GPrims` in scene
2. Number of `GPrims` generated
3. Number of `GPrims` occlusion culled
4. Number of `GPrims` diced/shaded
  * Note: this equates to the number of grids generated
5. Grid size statistics (0–>8, 9–>16 etc.)
6. Number of micropolygons produced
7. Number of micropolygons sampled
8. Number of micropolygons occlusion culled
9. Number of micropolygons backface culled
  * Note: _produced-(sampled+occlusion culled+backface culled)_ = visibility culled
10. Average micropolygon boundary size
  * Note: includes alterations for motion blur and depth of field
11. Number of sample checks
  * Note: different from above, as each micro-polygon may be tested against many samples
12. Number of sample hits
13. Max, min, average depth of sample hit list

### Performance Based Metrics

1. Time spent in…
  1. Parsing
  2. Scene generation
  3. Splitting
  4. Dicing
  5. Shading
    1. Lighting
    2. Texturing
  6. Busting
  7. Occlusion culling
  8. Sampling
  9. Combining
  10. Filtering
  11. Quantisatiion
  12. Display
2. Memory used by…
  1. GPrims in scene
  2. GPrims generated
  3. Micropolygon Grids
    1. Primitive variables by type
  4. Micropolygons
  5. ShaderVM
  6. A-buffer

### Cache performance

For each cache:

1. Number of hits
2. Number of misses
3. Number of ejections
4. Peak memory used

