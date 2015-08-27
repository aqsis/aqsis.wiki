# Aqsis core rewrite

## Introduction

The underlying framework of the aqsis core in versions 1.6 and below has been around for a while now and is showing its age in places. During the speed optimizations for aqsis-1.6 it became increasingly clear that some major changes are desirable for two major reasons. First, a lot of functionality in the old core has been added slowly over time and outgrown some of the original design decisions. Second, additional speedups are difficult within the constraints of some of the algorithms and data structures used in the old core. This implies either a lot of refactoring or a fresh start.

This page records ideas and plans for a new aqsis rendering core. The major overarching goals and guiding principles are

* **Speed**

    Simple operations should be fast, while complex operations should be possible. The presence of advanced features shouldn't cause undue slowdowns when they are disabled.

* **Quality**

    Speed is good, but not at the cost of quality. Any speed/quality tradeoffs should be under user control, and default settings should avoid damaging quality in typical use cases.

* **Simplicity**

    This is about the code - the old code has a lot to teach, but in many places it's overly complex. Hopefully hindsight will lead us toward a simpler implementation.

### Roadmap

Here's the TODO list.

*    Sampling
  *      Tile-based allocation for sample points
  *      Transparency - deep fragment buffer
  *      ~~Supersampling~~
  *      ~~Image output filtering~~
  *      ~~Motion Blur sampling~~
  *      ~~Depth of field sampling~~
  *      ~~Effective stratification~~
*    Bucket rendering
  *      Arbitrary bucket orders
*    Multithreading
*    Occlusion culling
*    Implement proper API (RI + RIB)
*    Variable flow
  *      Investigate copying architecture
  *      Make sure all standard vars are diced when necessary
  *      Allow geometry to fill in Ng, dPdu, dPdv if desired
  *      Make sure unneeded primvars are deleted
  *      Investigate performance benefits of unique VarSpec's when lots of variables are present
  *      ~~Handle general primvars~~
  *      ~~Handle AOVs~~
*    Investigate more robust inverse bilinear lookup (use exact method?)
*    Surface tessellation
  *      Transformation motion blur
  *      motionfactor approximation
  *      ~~Reyes split/dice pipeline~~
  *      ~~Deforming surfaces~~
  *      ~~focusfactor approximation~~
*    Grid crack solution via stitching
*    Point-based occlusion & colour bleeding
*    Output of deep data
*    Raytracer prototype
*    ~~Implement a basic shader interface~~

