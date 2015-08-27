# Aqsis Pipeline

Here you can read how Aqsis processes a .rib file. This information will be very important for you if you want to understand what happens when, and which classes are involved.

This is a brief overview of the rendering process:

## Parsing

> Not documented yet

## Ri Calls

> Not documented yet

## Data Storage

### Parameters

In Renderman&trade; the majority of information is passed accross the interface using 'parameters'. These are name/value pairs. The value can be any combination of the types and classes indicated by the spec. Aqsis uses the classes derived from `CqParameter` to hold these values. The `CqParameter` class contains a name, which is the name indicated by the parameter passed across the interface exactly as specified. They manage the value storage by subclassing based on the class, then using templates to specialise the class based on the type. For example, the class `CqParameterTypedVarying` is used the store data in the varying class, it is instantiated using template specification for the type of data it will be storing, for example `CqParameterTypedVarying<TqFloat, type_float, TqFloat>` would specify a parameter of class varying and type float. To clarify the use of the three template arguments, the first identifies the internal storage type of the parameter, in our example, the data will be stored in floats. The second is a type ID, used internally to indicate the type of the parameter as it is passed around. The third is used to indicate the storage type in shading terms, the reason for this is that sometimes there is a discrepancy between the storage type for parameters and for shader variables, usually because there is no equivalent in the shading language for a particular type, thus it must be converted to a suitable type. As an example of this sort of situation, it is perfectly feasible to have a parameter of type integer, but there is no integer type in SL, so the parameter declaration for this would look like `CqParameterTypedVarying<TqInt, type_int, TqFloat>`, to indicate that the parameter is an integer, but must be converted to a float when passed to the shading engine.

### Named Parameter Lists

In addition to primitive variables, Parameters are also used to store data on Attributes and Options. These are stored in the form of a named list of parameters. For instance, the attribute request `RiAttribute(“displacementbound”, “sphere”, &b, “coordinatesystem”, &name, NULL);` would result in a named parameter list with the name “displacementbound” which contains two parameters, one called “sphere” and the other called “coordinatesystem”. For more information on the use of named parameter lists, see Attributes and Options. The class Aqsis uses to store named parameter lists is `CqNamedParameterList`, in `parameters.h`, it simply stores a name, and a vector of pointers to `CqParameter` derived objects.

## Transformation

The transformations inside Aqsis are stored within stack of `CqTransform` classes. The stack is managed by the `CqModeBlock` classes, in the same way as the attributes are, pushing the current state and popping it at appropriate times to ensure proper scoping.

Much of the complexity of the `CqTransform` class lies in the handling of transformation motion blur. The `CqTransform` class derives from `CqMotionSpec` with a type of `SqTransformation`. This derivation provides the CqTransform class with the ability to store _keyframes_ of type `SqTransformation`. The `SqTransformation` structure is a simple storage structure for all the information needed by the current transform, i.e. a transformation matrix, and a flag indicating the current _handedness_, false for left handed, and true for right.

In addition to the storage of the transformation keyframes for transformation under motion, the CqTransform class stores a static transformation in the same way, a transformation matrix, and a handedness flag.

Whenever a Ri request is processed that alters the current transformation, it calls through to one of three main functions on the `CqTransform` class.

* `SetTransform`
* `SetCurrentTransform`
* `ConcatCurrentTransform`

What these functions do, depends on the current state, it takes into account whether the request was recieved while inside a MotionBegin/End block, whether there has already been motion specified, and whether or not a keyframe already exists at the current time. The function then alters, the moving transformation data, or the static transformation data accordingly. The rules regarding what data gets altered and how is described in the table below.

<table>
  <tr>
    <th> State </th><th> SetTransform(M) </th><th> SetCurrentTransform(M) </th><th> ConcatCurrentTransform(M) </th>
  </tr>
  <tr>
    <td>  <strong>In MotionBlock</strong>  </td>
  </tr>
  <tr>
    <th> World is currently static </th><td> AddKeyframe(M) </td><td> AddKeyframe(M) </td><td> AddKeyframe(Static); MultiplyKeyframe(M) </td>
  </tr>
  <tr>
    <th> ” </th><td> SetHandednessKeyframe(WtoC); FlipIfDetKeyframe(M) </td><td> SetHandednessKeyframe(WtoC); FlipIfDetKeyframe(M) </td><td> SetHandedness(Static); FlipIfDetKeyframe(M)</td>
  </tr>
  <tr>
    <th> World is currently moving, no keyframe at current time </th><td> AddKeyframe(M) </td><td> AddKeyframe(M) </td><td> AddKeyframe(Static); MultiplyKeyframe(M)</td>
  </tr>
  <tr>
    <th> ” </th><td> SetHandednessKeyframe(false); FlipIfDetKeyframe(M) </td><td> SetHandednessKeyframe(false); FlipIfDetKeyframe(M)</td><td>SetHandednessKeyframe(Static); FlipIfDetKeyframe(M)</td>
  </tr>
  <tr>
    <th> World is currently moving, existing keyframe at current time </th><td> AddKeyframe(M) </td><td> AddKeyframe(M) </td><td> MultiplyKeyframe(M) </td>
  </tr>
  <tr>
    <th> ” </th><td> SetHandednessKeyframe(false); FlipIfDetKeyframe(M) </td><td> SetHandednessKeyframe(false); FlipIfDetKeyframe(M) </td><td> FlipIfDetKeyframe(M)</td>
  </tr>
  <tr>
    <td class="centeralign" colspan="4">  <strong>Not In MotionBlock</strong>  </td>
  </tr>
  <tr>
    <th> World is currently static </th><td> SetStatic(M) </td><td> SetStatic(M) </td><td> MultiplyStatic(M)</td>
  </tr>
  <tr>
    <th> ” </th><td> SetHandednessStatic(false); FlipIfDetStatic(M) </td><td> SetHandednessStatic(false); FlipIfDetStatic(M) </td><td> FlipIfDetStatic(M)</td>
  </tr>
  <tr class="row11">
    <th> World is currently moving </th><td> GetMatrix0; SetKeyframe0(M); CalculateOffset(0→N); SetKeyframeN(Offset); MultiplyKeyframeN(M)</td><td>SetKeyframeN(M) </td><td> MultiplyKeyframeN(M) </td>
  </tr>
  <tr>
    <th> ” </th><td> SetHandednessKeyframe0(WtoC); FlipIfDetKeyframe0(M); SetHandednessKeyframeN(HandednessKeyframe0); FlipIfDetKeyframeN(M)</td><td>SetHandednessKeyframeN(false); FlipIfDetKeyframeN(M)</td><td>FlipIfDetKeyframeN(M)</td>
  </tr>
</table>

Where…

* `AddKeyframe` adds a keyframe with the specified transformation at the appropriate time.
* `MultiplyKeyframe` multiplies the transformation at the appropriate time with the specified matrix.
* `SetKeyframe0` sets the transformation at keyframe 0 to the specified matrix.
* `SetKeyframeN` sets the keyframe at all other times (1→number of keyframes-1) to the specified matrix.
* `MultiplyKeyframeN` multiplies the keyframe at all other times (1→number of keyframes-1) by the specified matrix.
* `SetStatic` sets the static transformation to the specified matrix.
* `MultiplyStatic` multiplies the static transformation by the specified matrix.
* `GetMatrix0` stores the initial value of the matrix at keyframe 0 into a temporary variable.
* `CalculateOffset` calculates the difference between two matrices.
* `SetHandednessStatic` set the handedness flag of the static transformation to the handedness of the transformation passed.
* `SetHandednessKeyframe` set the handedness flag of the appropriate keyframe to the handedness of the transformation passed.
* `SetHandednessKeyframe0` set the handedness flag of keyframe 0 to the handedness of the transformation passed.
* `SetHandednessKeyframeN` set the handedness flag of all other keyframes (1→number of keyframes-1) to the handedness of the transformation passed.
* `FlipIfDetStatic` flip the handedness of the static transformation if the determinant of the passed matrix is < 0.
* `FlipIfDetKeyframe` flip the handedness of the appropriate keyframe if the determinant of the passed matrix is < 0.
* `FlipIfDetKeyframe0` flip the handedness of keyframe 0 if the determinant of the passed matrix is < 0.
* `FlipIfDetKeyframeN` flip the handedness of all other keyframes (1→number of keyframes-1) if the determinant of the passed matrix is < 0.

and…

* **static** refers to the static transformation.

## Graphics State

At any one time during the processing of a Renderman&trade; scene, there is only one graphics state active. There may be many nested levels pushed onto a stack.

These states are introduced during RI requests such as `RiAttributeBegin` and closed using RI requests such as `RiAttributeEnd`. Associated with these states are attributes, options and transformations. Between these three data storage classes all important information about the rendering state is maintained.

When a new state is introduced the current attributes and transformation data is stored so that any changes are local to that block, i.e. when the state is closed, the attributes and transformation return to their previous settings. This process is handled as a stack, allowing arbitrarily deep nesting, each time a new state is introduced, a new state object is created and setup as the current state, it maintains a reference to the previous state so that when it is closed, the previous state can be restored.

The current state is stored on the current render context as a pointer to a `CqModeBlock` derived class, there are derivations of this base class for each state type. One of the tasks of these objects is to control behaviour of the attribute and transformation objects when there is a switch to another state. This is handled through the functions `Begin?ModeBlock()`. In each derivation, the implementation of these functions either pushes the state and takes a new reference to it itself, meaning that any attempt to alter it would invoke the 'copy on write' behaviour explained below, or does nothing. If the state in question stores attributes or transformations, when asked for the current object representing this data, it either passes back it's local stored pointer, or defers the request to the previous state.

When a state is closed, using one of the `End?ModeBlock()` functions, the attribute and transformation objects are released by the state object. If during the lifetime of the graphics state, a new object was instantiated that retained a reference to the current attributes or transformation object, for instance, if a surface was created, the appropriate objects will remain until those references are released.

### Attributes

As part of the Renderman&trade; state a set of options and attributes are stored. At certain mode switches the state of the attributes are pushed onto a stack, so that when the mode is exited, the previous state of the attributes can be restored. This is done using a 'copy on write' strategy. The attributes are stored in an instance of the class `CqAttributes`. On this class is a set of pointers to the current shaders for surface, atmosphere, interior, exterior, arealightsource and displacement. It stores an array of lightsource pointers which are visible in the current context, this is updated using the Ri call `RiIlluminate`. It stores a `CqTrimLoopArray` object which details the trim curves to be applied to surfaces in this context. All other attributes, including default system ones, are stored in a hash table of Named Parameter Lists. The options are stored as pointers in the hash table on `CqAttributes` and when an attributes state is pushed onto the stack and a new one created, the individual attributes are not duplicated, instead the hash table on the new attibutes state is initialised to point to the same `CqNamedParameterList` class, and the reference count on that instance is incremented. Only when a RI call changes the value of one of the `CqNamedParameterList` values, is the class cloned, and the pointer in the current attribute state is changed to point to the new instance. The reference count on the old one is decremented. This way, if an attribute is initialised once early on in the RIB file, and never altered, it does not take up any more memory as the depth of the state stack increases. To read attribute values, the function `pattrCurrent()` on `CqModeBlock` is used, and the functions `Get?Attribute()` on the `CqAttributes` class are used to access individual attribute values on the state, passing an attribute name, and a value name. To write attributes, the function `pattrWriteCurrent()` on `CqModeBlock` is used, this takes care of duplicating if necesary. It is deemed necessary to duplicate an attribute state on write if there are surfaces holding a reference to it. When a surface is created it adds a reference to the current attribute state, this indicates that something is now reliant on the information on the attribute state not changing, so when something tries to change it, it must be duplicated. Once a 'writable' `CqAttributes` pointer is available, the functions `Get?AttributeWrite()` can be used to get write access to the individual attribute data. This call cannot be executed on a non writable CqAttributes pointer, so attempting to change a value on an attribute state retrieved using `pattrCurrent()` instead of `pattrCurrentWrite()` is not possible, it will fail with a compile time error. Internally these functions call through to `pAttributeWrite()` which takes care of copying the `CqNamedParameterList` class if there is more than one reference to it.

### Options

Options work in a very similar way to attributes. They store pointers to `CqNamedParamterList` classes, although not in a hash, as the lookup will not be as often, or over as many. Note: this is a possible area of optimisation, could be good to use the same hashing method on Options as Attributes. The `CqOptions` class stores a pointer the the imager shader. It stores a pointer to the filter function set by the `RiPixelFilter` call, a pointer to the error handler function, and some flags indicating which camera setup RI requests have been issued. These are used when setting up the camera projection as it is possible to specify various camera parameters in more than one way, so it is important to know which way was used. It uses a 'copy on write' strategy in the same way as `CqAttributes` except that as the option state is not pushed and popped during scene traversal, there is no need to control this at the top level, only the individual `CqNamedParamterList` instances are controlled in this way using the Get?Option() and Get?OptionWrite() functions, which in turn use `pOption()` and `pOptionWrite()` which take care of copying the `CqNamedParameterList` class if the reference count indicates a reliance on the value not changing.
>_Note: Need to investigate if this is necessary, if we don't push and pop Options, do we need to copy on write?_

## Surfaces

## Buckets

### Regions and Caching

Each bucket is formed of three regions that describe the areas of the bucket used for the three main uses of the bucket.

1. The **Data Region** describes the overall area of the pixels and samples in the bucket itself. The region is in screen coordinates, and may have negative values for the minimum. The data region is often bigger than the specified bucket size, as it is expanded to include the necessary extra samples required for filtering.
2. The **Display Region** describes the area of the bucket that will be sent to the display after processing. It is generally the same as the specified bucket size, except in the case of buckets on the right/bottom edge, or the bottom right corner, which may be smaller.
3. The **Sample Region** describes the area of the bucket that will be used for sampling during processing. This area often smaller than the specified bucket size due to the inclusion of [cache segments](Pipeline#cache-segments). The sample region is also affected by any crop window specified in the RIB.

### Cache Segments

If a pixel filter of greater than 1 pixel is used, the bucket data region has to be expanded to include some extra samples used during filtering. This results in overlaps between the buckets which would under normal circumstances result in many extra samples being taken. To avoid this Aqsis uses caching to share results between neighbouring buckets. The first bucket is sampled at full size including filter expansion, then the areas that overlap with the neighbours to the right and below, including expansion of those buckets for filtering, are stored in a cache on the buckets themselves, awaiting processing. When the rendering process reaches those buckets, the sample information in the caches are copied into the bucket data proper, and the sample region reduced to avoid unnecessary resampling in those areas.

![Bucket Cache Segments](http://lab.aqsis.co/_media/dev/bucket_cache_segments1.png)

The above diagram shows the cache segments taken from bucket 1. The red segment to the right of bucket 1 is cached into bucket 2 as the left segment, the green top-right into bucket 2 as the top-left. The red segment to the bottom of bucket 1 is cached into bucket to as the top segment, the green bottom-left into bucket 2 as top-left. The green bottom-right segment gets cached into both buckets 2 and 3, as bottom-right in 2 and top-left in 3.

#### Pixel Reuse and Caches

The method of reusing pixels via caches works because pixels (represented by the class `CqImagePixel` in the code) is managed by a [Boost](http://www.boost.org/) smart pointer. When pixels are copied into the cache segments, all that happens is a pointer to the pixel is stored in the cache and the reference count to the pixel is increased. Then, so that the pixels don't get modified, they are replaced in the bucket data, and their reference count decreased. To avoid excessive reallocation of pixel objects, a pool mechanism is employed. When pixels are no longer needed in a bucket or in a cache segment, they are returned to the pool and can be reused. The same process applies when a cache segment is applied to a bucket, the pixel pointers in the bucket are set to point to the cached pixels, and the cache relinquishes it's references.

This introduces a potential problem with cache reuse. The example illustrated above shows that the shared corner to the bottom-right of bucket 1 will be used in two future buckets, 2 and 3. When the pixels are reused from the cache in bucket 2, the cache retains it's references because it is still referenced itself by bucket 3. This means that the pixels are potentially in use in two places. At the moment this isn't a problem, as one place is in a bucket, the other a cache. However, when you consider the case where there is only one bucket processor, the multiple references shows an issue. When the pixels are restored to the bucket data for bucket 2, they exist in the bottom-left of the bucket, they won't be sampled into because they came from a cache. However, when the rendering process reaches bucket 3, they will still be in that position in the bucket data, which is now subject to sampling. Furthermore, bucket 3 will apply the pixels from the shared cache into the top-right area of the bucket data. So now, the pixels are actually referenced from two places in the bucket data, bottom-left and top-right, one of which is subject to sampling. So the result is corrupted data. To avoid this problem, whenever a bucket is complete, any areas that came from a cache, are replaced with new pixels from the pool before processing continues. This ensures that even if some pixels are in another cache segment on a bucket awaiting processing, the pixels won't be corrupted by samples into a live bucket processor.

### Sampling

The sample positions for the pixels are defined using an n-rooks style shuffling algorithm in the `InitialiseSamples` method. Each pixel is made up of n x m samples, as defined by the `PixelSamples` setting. The each sample is further split into m x n subsamples, swapping m and n, gives us a subsample matrix that is has the same size in both dimensions, and hence a good spread of sample positions. These are populated in a canonical order by inititialising the samples as `sample(x,y) = subsamplepos(y,x)` which gives us a distribution where there is only ever one sample in any row or column. Then the samples are 'shuffled' first in y, then in x by looping over each row/column, choosing a random row/column between the current, and the end, and swapping them. This maintains the quality of only ever having one sample position in each row/column, while randomising the samples.

![The pixel being sampled](http://lab.aqsis.co/_media/dev/pixel.png)
Figure 4.1. The pixel being sampled

![The samples](http://lab.aqsis.co/_media/dev/samples.png)
Figure 4.2. The samples (4×2)

![The subsamples](http://lab.aqsis.co/_media/dev/subsamples.png)
Figure 4.3. The subsamples (2×4 within each sample)

![The basic sample positions](http://lab.aqsis.co/_media/dev/canonical.png)
Figure 4.4. The basic sample positions

![Jittered in X](http://lab.aqsis.co/_media/dev/jittered_x.png)
Figure 4.5. Jittered in X…

![Jittered in Y](http://lab.aqsis.co/_media/dev/jittered_y.png)
Figure 4.6. …and in Y

Finally these sample indexes into the subsample grid are turned into actual pixel offsets by adding in the sample offset, the center of the subsample, and the pixel position. This way the sample positions can be read out directly and contain absolute postions in raster space. The indexes (x and y) into the subsample grid are also stored locally in the pixel data to be used during Filtering. This way, a single filter value table can be generated for each possible subsample location in a grid, and looked up using the indexes at filter time, instead of recalculating the filter values each time the bucket sample positions are regenerated.

The sampling process is described in more detail [here](wiki/Sampling)

### Combining

Once all the surfaces in a bucket have been processed, each sample data structure contains a depth sorted list of sample colors. These are compacted into a single color taking into account transparency using -

```
color = (color * 1 - sampleopacity) + samplecolor
```

and the overall opacity is compacted using -

```
opacity = ((1 * sampleopacity ) + opacity
```

Depth values for the samples are stored depending on the depth filter selected.

* **min** (default) - The minimum depth value is recorded.
* **max** - The maximum depth values is recorded.
* **average** - An average of the depths of all samples is stored, it is important that occlusion culling is not enabled for this mode otherwise some depth samples will not be included.
* **midpoint** - The midpoint between the minimum sample depth and the next is recorded. This is used to avoid self shadowing artifacts, using this depth filter removes the need to specify a shadow bias during the main render. Again occlusion culling will affect this filter mode.

_TODO_ Occlusion culling should be modified to handle this as having ALL depth values stored just so we can use the top two is wasteful

### Filtering

Buckets are filtered by storing a precomputed array of sample weights for each subsample (see [#Sampling]). Along with the positino of the sample within the pixel, each sample stores an index into this array used during sampling. This means that we only need to calculate the sample weights once irrespective of the positioning of the samples (which will change with each bucket). The weights are obtained by calling the appropriate RiFilter function with the sample position. The range of values in the table is determined by the filter width, with extra sample weights stored for sample positions outside of the pixel being processed. Thus the process of sampling is simply to traverse accross all samples within the filter range, using the filter indes for that sample, get the weight of the sample, and combine that samples color into the accumulated color using the weight.

## Display

Aqsis 1.0 uses the standard display interface as it is defined by PRMan et al.

The previous sockets-based system is described here: [Old display device system](wiki/old-display-device-system)