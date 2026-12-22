---
layout: default
title: The player engine's source
---

# The player engine's source

Boxset plays films, shows and music with **AetherEngine**, Copyright (C) 2026 Vincent Herbst. AetherEngine is licensed under the GNU Lesser General Public License, version 3, with an App Store and DRM exception. The licence is in the app: Settings > **Acknowledgements** > AetherEngine.

## Which version

Boxset is built with AetherEngine **7.62.1**. Its complete source is at [github.com/superuser404notfound/AetherEngine, tag 7.62.1](https://github.com/superuser404notfound/AetherEngine/tree/7.62.1).

Builds 75 and later of Boxset (made since 19 December 2026) carry one change to it, so that the engine builds for Apple TV with Xcode 27.3: in two files, the three checks `#available(tvOS 27.1, *)` now read `#available(tvOS 27.2, *)`. It is the engine's own later fix ([its commit 466af91a](https://github.com/superuser404notfound/AetherEngine/commit/466af91a0e41c1d584cd21ea637b9aed9243689f)), applied to version 7.62.1. Nothing else was changed. The changed files are under the same licence as the engine.

## The change, as a patch to tag 7.62.1

```diff
--- a/Sources/AetherEngine/AetherEngine+Upscale.swift
+++ b/Sources/AetherEngine/AetherEngine+Upscale.swift
@@ -40,7 +40,7 @@
             osSupportsStage = true
             // The stage is not built for the simulator, which therefore counts as a device without it.
             #if !targetEnvironment(simulator)
-            if #available(tvOS 27.1, *) {
+            if #available(tvOS 27.2, *) {
                 metalFXSupported = MTLCreateSystemDefaultDevice().map { MTLFXSpatialScalerDescriptor.supportsDevice($0) }
                     ?? false
             }
--- a/Sources/AetherEngine/Video/FrameUpscaler.swift
+++ b/Sources/AetherEngine/Video/FrameUpscaler.swift
@@ -633,7 +633,7 @@
             scaler = nil; rgba = nil; scaled = nil
             return
         }
-        guard #available(tvOS 27.1, *), MTLFXSpatialScalerDescriptor.supportsDevice(gpu.device) else {
+        guard #available(tvOS 27.2, *), MTLFXSpatialScalerDescriptor.supportsDevice(gpu.device) else {
             throw UpscaleError("MetalFX spatial scaling unsupported")
         }
         let d = MTLFXSpatialScalerDescriptor()
@@ -721,7 +721,7 @@
         let mlOut = try ml?.process(input, frameIndex: frameIndex, timeout: mlTimeout, submit: submit, times: &times)
         let output: CVPixelBuffer
 
-        if #available(tvOS 27.1, *), let scaler = scaler as? any MTLFXSpatialScaler, let rgba, let scaled {
+        if #available(tvOS 27.2, *), let scaler = scaler as? any MTLFXSpatialScaler, let rgba, let scaled {
             let t0 = DispatchTime.now().uptimeNanoseconds
             output = try makeOutput(format: format, width: plan.targetWidth, height: plan.targetHeight)
             let source = mlOut ?? input
```

To have the same source: check out tag 7.62.1 of the engine and apply this patch with `git apply`, or make the three replacements by hand.

[Support](support) · [Privacy](privacy)
