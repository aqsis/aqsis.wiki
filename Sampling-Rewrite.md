# Sampling Rewrite

## Overview

The sampling of micropolygons has been identified as one of the causes of performance problems with Aqsis. The current system is too costly to implement properly, and is very difficult to performance tune. A new system, based on the previous method is in progress on the _sampling_ branch. This page serves to record the design of the rewrite, consider and discuss improvements, and compare with the _current_ approach.

Firstly, as the history of the two approaches is intertwined, using _old_ and _new_ to describe them is confusing, so we'll define proper names for the two approaches.

* The system implemented in the trunk as of October 2007, implemented in terms of a tree of samples will be called the _tree_ method.
* The rewrite implemented in the _sampling_ branch, will be called the _scan_ method (for reasons which will be explained later).

## Quick Review of the Tree Method

The _tree_ method is implemented in terms of a binary tree of samples. The tree stores the samples in the bucket in nodes. At the root of the tree, the top level node contains all samples. This node is split into n child nodes, each of which contains some subset of the samples at the parent node. This continues at each node until the leaf nodes are reached, a leaf node is a node that contains only a single sample. Each node also records the extents of the data stored on the sample points contained within the node, including the **X** & **Y** position, the motion time, and the depth of field index.

When a micropolygon (MP) needs to be _hit tested_ in the current bucket, it is tested at each node of the tree, starting at the root. If the bound of the MP is within the extents of the node, processing continues onto the children of that node. This continues, depth first, until a leaf node is reached. Then, if the MP is contained within the extents of the node, the sample point is tested for containment within the points of the MP, using a _point in polygon_ test. If the point is contained, the MP data is stored as a valid hit on the sample point for later processing.

## The Scan Method Rewrite

The scan method is based on the MP sampling code that we used to have, with some changes that have come along since the changeover to the tree method. The basic premise of the approach is to scan convert the bound of the MP (hence the name), and check each sample point within the scan converted bound for containment with the MP itself.

Sample points (in both approaches) are primarily recorded within **`CqImagePixel`** objects. The [sampling](Sampling) page shows how the sample points are derived, specifically, figure 4.2 shows how the pixel is split into nxm sample areas. Each of these sample areas contains a single sample, by nature of the **n-rooks** constraint. This provides a convenient mechanism for scan converting to the sample level.

First, the range of pixels in **X** & **Y** are calculated for the bound of the MP, then for each pixel, we determine if a bound edge intersects that pixel. If so, we calculate the range of sample areas that the MP includes within the pixel, and check those samples only. For each sample point within the pixel, we check first to see if the actual sample point is contained within the MP bound, and if so, we do a point in polygon check against the MP points proper. As before, if the test passes, the MP data is stored as a valid hit on the sample point for later processing.

[Figure 1.](#fig1) Shows an example of this process, the MP is shown overlaid onto a 2×2 pixel area of the current bucket. The pixels are divided into 2×2 samples, and each sample region is further divided into 2×2 subsample regions (see [sampling](Sampling) for more information on this). The scan approach would identify the 2×2 pixels as potentially containing the MP, as the MP bound touches all 4. The pixels would be processed in the order A, B, C, D. Pixel A would show that the MP might contribute to all 4 sample regions, pixel B, just the two left-most sample regions, pixel C just the two top-most regions, and pixel D just the top left region. The hit testing would identify 7 actual sample hits for this MP.

<a name="fig1"></a>![MP sampling rewrite](http://lab.aqsis.co/_media/dev/mp_sampling_rewrite1.png)
Figure 1

## Lifetime of a Micropolygon

> [To be Defined]
