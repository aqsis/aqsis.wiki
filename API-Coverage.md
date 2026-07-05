| Key ||
| --- | --- |
| x   | Supported |
| -   | Not Supported, will cause a RIB processing error |
| i   | Supported but not implemented, will be quietly ignored |
| w   | Supported but not implemented, will issue a warning |

RI Call | Status | Notes
------- | ------ | -----
RiArchiveRecord | i | 
RiAreaLightSource | w |
RiAtmosphere | x | 
RiAttribute | x | 
RiAttributeBegin  | x | 
RiAttributeEnd  | x | 
RiBasis  | x | 
RiBegin  | x | 
RiBesselFilter  | x | 		
RiBlobby | x | 
RiBound  | i | 	
RiBoxFilter  | x | 		
RiCatmullRomFilter  | x | 		
RiClipping  | x | 
RiClippingPlane  | i | 
RiColor  | x | 
RiColorSamples | w | Aqsis is not likely to support spectral color, so this is never likely to be fully implemented. 
RiConcatTransform | x | 
RiCone | x | 
RiConnectShaderLayers  | x | Aqsis specific
RiContext 	 | i | 
RiCoordSysTransform  | x | 
RiCoordinateSystem  | x | 
RiCropWindow 		 | x | 
RiCurves 		 | x | 
RiCylinder 		 | x | 
RiDeclare 		 | x | 
RiDeformation | w | Deformation shaders are deprecated as of the 3.2.1 specification.
RiDepthOfField 		 | x | 
RiDetail 		 | x | 
RiDetailRange 		 | x | 
RiDisk 		 | x | 
RiDiskFilter 		 | x | 
RiDisplacement 		 | x | 
RiDisplay | x | Prepending the name parameter with a + will result in the display being appended to a list of displays, for multi-frame AOV support.
RiElse 		 | x | 
RiElseIf 		 | x | 
RiEnd 		 | x | 
RiErrorAbort 		 | x | 
RiErrorHandler 		 | x | 
RiErrorIgnore 		 | x | 
RiErrorPrint 		 | x | 
RiExposure 		 | x | 
RiExterior 		 | w | 
RiFormat 		 | x | 
RiFrameAspectRatio 		 | x | 
RiFrameBegin 		 | x | 
RiFrameEnd 		 | x | 
RiGaussianFilter 		 | x | 
RiGeneralPolygon 		 | x | 
RiGeometricApproximation 		 | w | 
RiGeometry 		 | x | 
RiGetContext 		 | i | 
RiHider | x | Aqsis only currently supports _hidden_.
RiHyperboloid 		 | x | 
RiIdentity 		 | x | 
RiIfBegin 		 | x | 
RiIfEnd 		 | x | 
RiIlluminate 		 | x | 
RiImager 		 | x | 
RiInterior 		 | w | 
RiLightSource 		 | x | 
RiMakeBump | w | `MakeBump` and `bump()` are deprecated in the 3.2.1 spec.
RiMakeCubeFaceEnvironment 		 | x | 
RiMakeLatLongEnvironment 		 | x | 
RiMakeOcclusion | x | Aqsis specific.
RiMakeShadow 		 | x | 
RiMakeTexture 		 | x | 
RiMatte 		 | x | 
RiMitchellFilter 		 | x | 
RiMotionBegin 		 | x | 
RiMotionEnd 		 | x | 
RiNuPatch 		 | x | 
RiObjectBegin | x | Aqsis extends Object support to include all appropriate RI calls.
RiObjectEnd 		 | x | 
RiObjectInstance 		 | x | 
RiOpacity 		 | x | 
RiOption | x | Aqsis will accept and record internally arbitrary options, not restricted to a predefined set.
RiOrientation 	 | x | 	
RiParaboloid 		 | x | 
RiPatch 		 | x | 
RiPatchMesh 		 | x | 
RiPerspective 		 | x | 
RiPixelFilter 		 | x | 
RiPixelSamples 		 | x | 
RiPixelVariance | x | No effect, recorded internally into the option dictionary, but not acted upon.
RiPoints 		 | x | 
RiPointsGeneralPolygons 	 | x | 	
RiPointsPolygons 		 | x | 
RiPolygon 		 | x | 
RiProcDelayedReadArchive 	 | x | 	
RiProcDynamicLoad 		 | x | 
RiProcFree | x | Used inside pro cedurals only.
RiProcRunProgram 		 | x | 
RiProcedural 		 | x | 
RiProjection 		 | x | 
RiQuantize 		 | x | 
RiReadArchive 		 | x | 
RiRelativeDetail 		 | x | 
RiReverseOrientation 		 | x | 
RiRotate 		 | x | 
RiScale 		 | x | 
RiScreenWindow 		 | x | 
RiShaderLayer | x | Aqsis specific.
RiShadingInterpolation | x | No effect, recorded internally into the attribute dictionary, but not acted upon.
RiShadingRate 		 | x | 
RiShutter 		 | x | 
RiSides 		 | x | 
RiSincFilter 		 | x | 
RiSkew 		 | x | 
RiSolidBegin 		 | x | 
RiSolidEnd 		 | x | 
RiSphere 		 | x | 
RiSubdivisionMesh 		 | x | 
RiSurface 		 | x | 
RiTextureCoordinates 		 | x | 
RiTorus 		 | x | 
RiTransform 		 | x | 
RiTransformBegin 		 | x | 
RiTransformEnd 		 | x | 
RiTransformPoints | x | C API only.
RiTranslate 		 | x | 
RiTriangleFilter 		 | x | 
RiTrimCurve | x | NURBS primitives only.
RiWorldBegin 		 | x | 
RiWorldEnd 		 | x | 