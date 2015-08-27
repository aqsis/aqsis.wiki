# Aqsis Development Guide

This section contains links to pages covering all developement topics, from obtaining and building the source, to the papers describing the internal workings of Aqsis itself. It's also intended to be a place for discussing implementation of features.
Before editing/submitting any content be sure to read the information on the Index page first.

## Getting Started Developing Aqsis

 * [Source Tree](wiki/SourceTree) - A guide to the aqsis source tree layout.
 * [General Guidelines](wiki/General-Guidelines) - Tips on creating patches, branching sources and so on.
 * [Coding Guidelines](wiki/Coding-Guidelines) - Coding standards/styles and related information.
 * [Regression Testing](wiki/Regression-Testing) - Using the regression testing suite and writing new test cases.
 * [Performance Testing](wiki/Performance-Testing) - Guidelines for testing aqsis performance.
 * [How to Contribute](wiki/How-To-Contribute) - How to contribute code to the Aqsis project.

### Advanced Topics

 * [Release Procedure](wiki/ReleaseProcedure) -  Instructions for primary developers on the process of officially preparing an Aqsis update/release.

## Aqsis Internals

These pages describe the existing, implemented features of aqsis, and the techniques they are based on.

 * [Pipeline](wiki/Pipeline) - The internal Aqsis pipeline.
 * [Boost Shared Pointers](BoostSharedPointers) - How to work with the Boost libraries shared pointers system.
 * [Micropolygon Dumps](wiki/MicropolygonDumps) - This page describes the process and format for dumping micro polygon grid data.
 * [Code Review](wiki/CodeReview) - A full, module by module, review of the Aqsis code.
 * [Sampling](wiki/Sampling) - How does the micropolygon sampling work in Aqsis? Covers static, motion blurred and focus blurred sampling.
 * [API Coverage](wiki/APICoverage) - List of what RI API calls are implemented and to what level.
 * [Template Tricks](wiki/TemplateTricks) - A list of neat template tricks which have been used somewhere in the Aqsis source.

## Designs and Discussions

 * [Aqsis File Format](wiki/AqsisFileFormat) - Aqsis file format specification.
 * [Grid Crack Solutions](wiki/GridCrackSolutions) - Discussion of the nature of the grid crack problem, and possible solutions.
 * [Primitive Visibility During Auto Passes](wiki/PrimitiveVisibility) - Provide fine control over primitive visibility to auto passes, such as autoshadows.
 * [Object Allocation Tracking](wiki/ObjectAllocationTracking) - Propose a system to allow easy tracking of object allocation to determine memory and performance hotspots.
 * [Instrumentation](wiki/Instrumentation) - What performance and other statistics information do we need and how do we best gather and present it?
 * [Exceptions Specification](wiki/Exceptions) - Aqsis exception heirarchy and how to use it.
 * [Network Distributed Parallel Processing](wiki/NetworkDistributedParallelProcessing) - A new method for natively processing aqsis renders over a network.
 * [Aqsis Core Rewrite](wiki/AqsisCoreRewrite) - A complete overhaul of the main sampling and data transfer part of the core, with performance and feature support in mind.

   This new project encapsultes much of the planned changes listed in the following earlier discussion documents.
    * [Sampling Rewrite](wiki/SamplingRewrite) - Designs for a new micropolygon sampling strategy.
    * [Refactored Data Storage](wiki/RefactoredDataStorage) - A new data storage mechanism for the pipeline.
    * [Surface Parameter Rewrite](wiki/SurfaceParameterRewrite) An alternative strategy for managing and accessing surface parameters.

### Focused Projects

 * [Project Guidelines](wiki/ProjectGuidelines)
 * [Beaker](wiki/Beaker) - Global optimisation project
 * [Animal](wiki/Animal) - Aqsis innovation project

## Proposals

 * [Papaya](wiki/Papaya) - Official Aqsis/RenderMan Maya Plugin.
 * [Mango](wiki/Mango) - Official Aqsis/RenderMan 3DSMax Plugin.
 * [Kiwi](wiki/Kiwi) - Official Aqsis/RenderMan Softimage XSI Plugin.
 * ["Unnamed Standalone GUI"](wiki/StandaloneGui) - An as yet unnamed standalone GUI designed to work with assets from various sources.