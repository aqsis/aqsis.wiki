# Standalone GUI

There are times when simply using one of the RenderMan plugins for a major 3D modelling and animation package doesn't fit the bill. One usage example is putting a scene together with assets from various sources, some geometry in .obj format, some in RIB, others generated from scripts using a RenderMan binding. The taking this scene and applying shaders and other control assets.

This proposal is to create such a tool, that can visualise the stream of data that Aqsis understands, modify it, inject changes, tweak existing data, and finally record these edits to be reapplied to the stream again later, perhaps for different frames of the same animation sequence.

There are two main elements to the tool, a material/look editing interface, for putting together custom materials using combinations of shaders, layers, textures and other assets, and a stream editor for viewing and modifying the data stream that will be sent to Aqsis for rendering.

## Stream Editor View

This component will be responsible for displaying the stream of data that will be sent to Aqsis for rendering. Unlike a standard 3D editing interface, the data is not represented as a scene graph, because RenderMan is not scene graph oriented. The intention is to represent the data stream as closely as possible to the actual RI stream, while still presenting an interface that is friendly and usable.

Below is an early mockup of how the stream view might work. You can see various considerations here, colour coding for the node types, encapsulation for attribute and transform blocks (again colour coded). There is a glimpse of a possible inlined editing interface, although this is as yet undecided, it may be more productive to keep the stream view lightweight and instead provide a separate properties editing panel.

![Steam editor mockup](http://lab.aqsis.co/_media/dev/stream-editor-mockup-1.png)